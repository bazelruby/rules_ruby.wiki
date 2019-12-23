Here we document the various ways that we bridge Bazel and RulesRuby together.

## Design Decisions and RulesRuby Under the Hood

### Repository-level Configuration

In your `WORKSPACE` file bring Ruby Toolchain with:

```bazel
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

### Using `bundle_install`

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

## Build-file

When you run `ruby_library`, or `ruby_binary` or `ruby_test` Bazel rules the following is roughly happening:

   


## Open Questions

