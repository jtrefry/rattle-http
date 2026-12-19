# rattle-http

HTTP/1.1 types, request parse, response write, bounded reads, and a small client for [Rattle](https://github.com/anthropics/rattle).

This library is part of [Rattle Tiny API](https://github.com/jtrefry/rattle-tiny-api). Goals, architecture, and coding patterns live in that repository:

- [Architecture](https://github.com/jtrefry/rattle-tiny-api/blob/main/docs/architecture/README.md)
- [Coding patterns](https://github.com/jtrefry/rattle-tiny-api/blob/main/docs/architecture/patterns.md)
- [Library plan](https://github.com/jtrefry/rattle-tiny-api/blob/main/docs/plans/libraries.md)

The public names follow the Rust [`http`](https://docs.rs/http) and [`hyper`](https://docs.rs/hyper) crates.

## Public API

This slice covers:

- `Method`, `Uri`, `HeaderMap`, `StatusCode`, and `Version`
- `Request` and `Response` with buffered bodies
- `parse_request`, `parse_request_head`, `parse_response`, and `parse_response_head`
- `read_request` and `read_response` with `Limits` (`Limits::new` defaults to 8 KiB headers and 1 MiB body; `Limits::with_caps` sets both)
- `write_request` and `write_response`
- `Url` for absolute `http://` addresses
- `Client::get`, `Client::post`, and `Client::send` for outbound HTTP calls
- `Error`, with an HTTP status for each failure, including `408` when a socket read times out

HTTP/1.1 only. Keep-alive and Content-Length are in this slice. `Request::set_header` and `Response::set_header` replace a header by name. The client speaks HTTP. `https://` URLs are rejected.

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
