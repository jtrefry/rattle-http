# rattle-http

HTTP/1.1 types, request parse, response write, and bounded reads for [Rattle](https://github.com/anthropics/rattle).

This library is part of [Rattle Tiny API](https://github.com/jtrefry/rattle-tiny-api). That app is the guide for goals, architecture, and coding patterns.

The public names follow the Rust [`http`](https://docs.rs/http) and [`hyper`](https://docs.rs/hyper) crates. This first slice covers method, URI path and query, headers, status, request, response, buffered body, HTTP/1.1 parse and write, keep-alive, and Content-Length.

## Clone

Develop on x86-64 Linux. Sibling clones under one parent folder are the local Bazel layout:

```
git clone https://github.com/anthropics/rattle.git
git clone https://github.com/jtrefry/rattle-http.git
git clone https://github.com/jtrefry/rattle-tiny-api.git
```

On the VM those folders live under `/home/j`. `MODULE.bazel` points `rattle` at `../rattle/rattle`.

## Build and test

```
bazel test //:http_test
```

A faster unproved build of the library:

```
bazel build //:http_unproved
```

## Use from another Bazel module

```
bazel_dep(name = "rattle_http")
local_path_override(
    module_name = "rattle_http",
    path = "../rattle-http",
)
```

Then depend on `@rattle_http//:http`.

## Publishing

Rattle has no official crate registry. Publish this library by tagging a GitHub release, such as `v0.1.0`. Consumers depend on that git revision with Bazel. Local builds use the sibling clone.

## License

MIT License. See [LICENSE](LICENSE).
