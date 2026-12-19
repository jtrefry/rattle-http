# Agent notes

- Develop on the Linux VM. Build and run there.
- Work on a branch. Commit and push only when asked.
- One change at a time.
- Follow the `http` and `hyper` crates as the design guide.
- Keep this library minimal. Leave names and layout ready to grow.
- Use the Rust dialect, Bazel, and MIT headers: copyright 2026 James Trefry.
- Return `Result` from parse and IO.
- Bound header and body reads.
- Write unit tests and IO tests. A change is done when `bazel test` passes.
- Point the README at [rattle-tiny-api](https://github.com/jtrefry/rattle-tiny-api).
- Local Bazel builds use sibling clones under the parent folder. Publish with a git tag.
