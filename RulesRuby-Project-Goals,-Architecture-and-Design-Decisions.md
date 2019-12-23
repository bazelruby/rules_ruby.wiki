Here we document the various ways that we bridge Bazel and RulesRuby together.

## Design Decisions and RulesRuby Under the Hood

### Repository

In your `WORKSPACE` file bring Ruby Toolchain with:

```bazel
load(
    "@bazelruby_ruby_rules//ruby:deps.bzl",
    "ruby_register_toolchains",
    "ruby_rules_dependencies",
)

ruby_rules_dependencies()

# version here can ONLY be one of: "host", "2.6.5" and "2.6.3"
ruby_register_toolchains(version = "2.6.5")
```

This is where you declare your Ruby version which is very important.
### Build-file

When you run `ruby_library`, or `ruby_binary` or `ruby_test` Bazel rules the following is roughly happening:

 * The toolchain checks for .ruby-version file, attempts to find the first `ruby` in PATH and compares the two versions.
 * If they are the same (same enough — eg. 2.6.5p3454 is the same as 2.6.5), the toolchain switches to "host" mode, using     pre-installed Ruby.
 * If they are not the same, or if there is no Ruby installed, the toolchain downloads and compiles Ruby Interpreter and uses that moving forward, with a couple of caveats: 
   1. When you wipe Bazel's Cache you most likely will have to rebuild the interpreter.
   2. Currently only two versions of Ruby are supported: **2.6.3** and **2.6.5**.
   


## Open Questions

