# rattle-http

HTTP/1.1 types, request parse, response write, bounded reads, connection upgrades, WebSocket frames, and a small client for [Rattle](https://github.com/anthropics/rattle).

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
- `Response::streaming` with a `BodyStream`, and `write_streaming_response` with a `Framing`
- `Response::upgrade` with an `OnUpgrade` handler, which gets the connection as an `Upgraded` after the `101` head
- `ws::read_frame`, `ws::write_frame`, `ws::Frame`, `ws::OpCode`, `ws::websocket_accept`, and `ws::is_websocket_key` for RFC 6455 WebSockets

HTTP/1.1 only. Keep-alive and Content-Length are in this slice. `Request::set_header` and `Response::set_header` replace a header by name. The client speaks HTTP. `https://` URLs are rejected.

### Streamed responses

`Response::streaming(status, stream)` builds a response whose body is pulled from a `BodyStream` as it is written. A closure that returns `Option<io::Result<Vec<u8>>>` is a stream: `Some(Ok(chunk))` for each chunk, `None` at the end.

```rust
let mut parts = vec![shell, slow_section].into_iter();
let response = Response::streaming(StatusCode::OK, move || parts.next().map(Ok));
write_streaming_response(&mut socket, response, Framing::Chunked)?;
```

- `Framing::Chunked` sends `Transfer-Encoding: chunked` and flushes after each chunk, for HTTP/1.1 peers.
- `Framing::UntilClose` sends raw bytes and needs the connection closed after, for HTTP/1.0 peers.
- Caller `Content-Length` and `Transfer-Encoding` headers are dropped from a streamed response, so the framing cannot be contradicted.
- If the stream returns an error, the body is left unfinished so the peer cannot mistake it for a whole response. Close the connection.
- `write_response` refuses a streamed response. `write_response_head` states chunked framing for one, as the matching GET would.

A stream is read once, so `Response` and `ResponseHead` are not `Clone` or `PartialEq`. Requests and responses that arrive with `Transfer-Encoding` are still refused, which keeps request smuggling out. The client cannot read a chunked response yet.

### Upgrades and WebSocket frames

`Response::upgrade(handler)` builds a `101 Switching Protocols` response. A server writes its head with no `Content-Length`, then calls the handler with an `Upgraded`: a buffered reader that keeps any bytes sent after the request head, a writer, and a closer that shuts the connection down. The caller adds the `Upgrade` and `Connection` headers.

The `ws` module is the WebSocket wire layer only: one frame in, one frame out. `read_frame(reader, max_payload, require_mask)` checks the length against the cap before it allocates, and refuses reserved bits, unknown opcodes, unmasked client frames when asked, and control frames that are split or over 125 bytes. `write_frame` writes one frame in one write. The SHA-1 that the handshake key needs is private to this module. Message assembly, pings, and the close handshake are in [`rattle-axum`](https://github.com/jtrefry/rattle-axum)'s `ws` module.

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
