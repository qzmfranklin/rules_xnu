# rules_xnu artifacts

Hermetic XNU sysroot/toolchain artifacts for the rules_xnu Bazel module
(the rules_artifact pin host; plan modules/rules_xnu 0001-12).

The pins live in the module tree (vendor/artifacts.bzl); the bytes are
published by the module publish target and fetched sha256-pinned at
build time. Licenses: the Swift runtime dylibs ship under the Swift
license (Apache-2.0 + runtime-library exception); the compiler-rt
oracle under Apache-2.0 WITH the LLVM exception.
