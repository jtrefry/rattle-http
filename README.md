# rattle-http

HTTP/1.1 types, request parse, response write, bounded reads, WebSocket frames, and a small client for [Rattle](https://github.com/anthropics/rattle). The whole library is proved not to panic: `#![never_panics]` in `src/lib.rt` covers every function, and a change that could panic fails the build.

**Building an app?** This is one of the parts. Start with [Rattle Web](https://github.com/jtrefry/rattle-web) for websites and web apps, or [Rattle Tiny API](https://github.com/jtrefry/rattle-tiny-api) for JSON APIs: frameworks for building with AI, where the compiler checks the work.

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
- `ChunkWriter`, which sends a body in parts with a `Framing`
- `Wire`, one end of a connection: a `TcpStream`, or memory in tests. It is one type and not a trait, since the standard `Read` and `Write` have methods that make no promise about panics, so code that uses them cannot be proved.
- `Buffered`, the reader over a `Wire` that `read_request`, `read_response`, and `ws::read_frame` take
- `Mutex`, `Watched`, `spawn`, `log`, `print`, `Moment`, `unix_time`, and `pause`: what a server needs in place of the standard lock, threads, output, and clock, which may panic
- `ws::read_frame`, `ws::write_frame`, `ws::Frame`, `ws::OpCode`, `ws::websocket_accept`, and `ws::is_websocket_key` for RFC 6455 WebSockets

HTTP/1.1 only. Keep-alive and Content-Length are in this slice. `Request::set_header` and `Response::set_header` replace a header by name. The client speaks HTTP. `https://` URLs are rejected.

### Bodies sent in parts

`ChunkWriter::start(writer, head, framing)` writes the status line and headers. Then `send` writes one part at once, and `finish` ends the body.

```rust
let mut parts = ChunkWriter::start(wire, &head, Framing::Chunked)?;
parts.send(shell.as_bytes())?;
parts.send(slow_section().as_bytes())?;
parts.finish()?;
```

- `Framing::Chunked` sends `Transfer-Encoding: chunked`, for HTTP/1.1 peers.
- `Framing::UntilClose` sends raw bytes and needs the connection closed after, for HTTP/1.0 peers.
- `Content-Length` and `Transfer-Encoding` headers in `head` are dropped, so the framing cannot be contradicted.
- If a part fails, drop the writer and close the connection. The body is left unfinished, so the peer cannot mistake it for a whole one.

Requests and responses that arrive with `Transfer-Encoding` are refused, which keeps request smuggling out. The client cannot read a chunked response yet.

### WebSocket frames

A `101` response is written with no `Content-Length`. The server then keeps using the same `Buffered` reader, so no frame sent right after the handshake is lost.

The `ws` module is the WebSocket wire layer only: one frame in, one frame out. `read_frame(reader, max_payload, require_mask, compression)` checks the length against the cap before it allocates, and refuses reserved bits, unknown opcodes, unmasked client frames when asked, and control frames that are split or over 125 bytes. `write_frame` writes one frame in one write. The SHA-1 that the handshake key needs is private to this module. Message assembly, pings, and the close handshake are in [`rattle-axum`](https://github.com/jtrefry/rattle-axum)'s `ws` module. `compression` says whether the handshake agreed on `permessage-deflate`. Only then may a frame be marked `compressed`.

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
