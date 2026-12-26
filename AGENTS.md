# Agent notes

- **Before you change anything, read the [framework goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md) and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).** If a change works against them, stop and raise it. The [rules for every library](https://github.com/jtrefry/rattle-framework/blob/main/AGENTS.md) are there too.
- Develop on the Linux VM. Build and run there.
- Work on a branch. Commit and push only when asked.
- One change at a time.
- Follow the `http` and `hyper` crates as the design guide.
- Keep this library minimal. Leave names and layout ready to grow.
- Use the Rust dialect and Bazel. Start each file with `SPDX-License-Identifier: MIT`. Put no copyright notice of our own on anything, and keep every notice of an outside project.
- Return `Result` from parse and IO.
- Bound header and body reads.
- Write unit tests and IO tests. A change is done when `bazel test` passes.
- Point the README at [rattle-tiny-api](https://github.com/jtrefry/rattle-tiny-api).
- Local Bazel builds use sibling clones under the parent folder. Publish with a git tag.
