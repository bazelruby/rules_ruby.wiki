Here we document the various ways that we bridge Bazel and RulesRuby together.

## Design Decisions and RulesRuby Under the Hood

### Repository Context

In your `WORKSPACE` file bring Ruby Toolchain with:

```bazel
# file: //WORKSPACE
workspace(name = "my_awesome_workspace")

# We need this to load ruby_rules
load(
    "@bazel_tools//tools/build_defs/repo:git.bzl",
    "git_repository",
)

git_repository(
    name = "bazelruby_ruby_rules",
    branch = "develop",  # for now is the primary branch
    remote = "https://github.com/bazelruby/rules_ruby.git",
)

load(
    "@bazelruby_ruby_rules//ruby:deps.bzl",
    "ruby_register_toolchains",
    "ruby_rules_dependencies",
)
```

### Registering Toolchain and Choosing Ruby SDK 

Next in the `WORKSPACE` file we must call the following two functions:

```bazel
# register dependencies
ruby_rules_dependencies()

# version here can ONLY be one of: "host", "2.6.5" and "2.6.3"
ruby_register_toolchains(version = "2.6.5")
```

Note that this is where you'd declare your Ruby version which is very important.

Please note also:

 * If you've selected a numeric version, AND your host Ruby interpreter matches that version (they have to be same enough: eg. 2.6.5p3454 is the same as 2.6.5), then the toolchain switches to "host" mode, using your pre-installed Ruby. This is a performance compromise, because this allows you to skip building Ruby interpreter which takes a long time.

 * If the versions are not a match, or if there is no Ruby installed, the toolchain downloads and compiles Ruby Interpreter (but only one of the two mentioned versions for now), and uses that SDK moving forward, with a couple of caveats: 

   1. When you wipe Bazel's Cache you will, most likely, have to wait for Bazel to rebuild Ruby Interpreter again.
|
   2. Currently only two versions of Ruby are supported: **2.6.3** and **2.6.5**.

### Using repository rule `bundle_install`

Since in Bazel, third party dependencies can only be loaded by a repository rule, thus exists `bundle_install` that is made to do just that.

The primary implication on a monorepo Ruby repository is that all ruby projects within it will have to share a single top-level `Gemfile` and a corresponding `Gemfile.lock`. 

Here is the rule that registers that:

```bazel
load("@bazelruby_ruby_rules//ruby:defs.bzl", "bundle_install")

bundle_install(
    name = "bundle",
    gemfile = "//:Gemfile",
    gemfile_lock = "//:Gemfile.lock",
    version = "2.0.2",
    visibility = ["//visibility:public"],
)
```

This will install Bundler version 2.0.2, and then install all of the gems in that bundle (*verify this is true, may just be creating folders at this time)*.

Your individual Ruby projects won't need every single dependency from this file, so you would register a dependency on an external gem in your BUILD file by referencing this top-level `bundle` label, and then selecting a subset of gems under it.

We'll look into it in the next section.

## Package Context

Bazel package is any directory with a BUILD file in it. A Ruby BUILD file may look something like this:

```bazel
# file: //foo/BUILD
package(default_visibility = ["//:__subpackages__"])

load(
    "@bazelruby_ruby_rules//ruby:defs.bzl",
    "ruby_binary",
    "ruby_library",
    "ruby_test",
)

ruby_library(
    name = "foo-lib",
    srcs = glob(["lib/**/*.rb", "bin/foo"]),
    includes = ["//foo/lib"],       # this is the directory added to $LOAD_PATH, but it must be
                                    # declared as absolute in relation to the top level workspace.
    deps = [
        "@bundle//:awesome_print",  # these gems must be present in the top level Gemfile
        "@bundle//:tty-ui",         # but then you can include them here like so.
        "@bundle//:foo-bar",
    ],
)

ruby_binary(
    name = "foo-bin",
    srcs = ["bin/foo"],
    main = "bin/foo",
    args = [
      "-f",
      "config.ru"
      "--logging=enabled"
    ],
    env = {
       "MALLOC_ARENA_MAX": 2        # set environment 
    },
    deps = [
        "//foo:foo-lib",            # we depend on the library created above
        "@bundle//:thor",           # and some gems, some of which may be different.
        "@bundle//:awesome_print",  
        "@bundle//:tty-ui",         
        "@bundle//:foo-bar",
    ],
)
```

So effectively each build target has to declare explicit dependencies on all sources, executables as well as the bundled gems one by one. 

This may get automated or auto-generated soon, but for now this mimics closely to how Bazel NPM rules function.

# What if things break?

Yes, today many things may break. You might encounter issues with:

 * gems requiring native extensions compilation
 * gems loading stuff from other gem's sources
 * Ruby programs that use `__dir__` instead of `__FILE__` for requiring source files.

More updates will be added here as they available. Thanks!
 
## What's Coming?

We are still ironing out the kinks on how to deal with the gems in general and in particular bundled gems. 

**There may be breaking changes in the future.**