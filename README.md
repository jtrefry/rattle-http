<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-http: HTTP/1.1 and WebSockets. Proved never to panic. The picture is of Stormcaller, a red and blue rattlesnake in a thunderstorm.">
</p>

<h1 align="center">rattle-http</h1>

<p align="center">
  <b>HTTP/1.1 and WebSockets for <a href="https://github.com/anthropics/rattle">Rattle</a>, proved never to panic on what a stranger sends.</b>
</p>

<p align="center">
  <a href="https://github.com/jtrefry/rattle-http/actions/workflows/test.yml"><img src="https://github.com/jtrefry/rattle-http/actions/workflows/test.yml/badge.svg?branch=main" alt="Tests"></a>
  <img src="https://img.shields.io/badge/never_panics-proved-12a071" alt="Never panics: proved">
  <img src="https://img.shields.io/badge/status-research_preview-orange" alt="Status: research preview">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#an-example">Example</a> · <a href="#what-a-stranger-can-send">Safety</a> · <a href="#reference">Reference</a> · <a href="#try-it">Try it</a>
</p>

The code that reads a request meets the internet first. Here, the compiler proves that nothing in it can panic, whatever arrives: `#![never_panics]` in `src/lib.rt` covers every function, and a change that could panic does not build.

**Building an app?** Start one level up, where more is done for you: [rattle-web](https://github.com/jtrefry/rattle-web) for websites and web apps, or [rattle-tiny-api](https://github.com/jtrefry/rattle-tiny-api) for JSON APIs. They are frameworks for building with AI, where the compiler checks the work, and this library is one of their parts. Use it directly for something of your own.

## An example

```rust
#![dialect(Rust)]
#![never_panics]

use std::net::TcpListener;
use std::process::ExitCode;
use std::time::Duration;

use http::{read_request, write_response, Buffered, Error, Limits, Request, Response, StatusCode, Wire};

fn answer(request: &Request) -> Response {
    match request.uri().path() {
        "/" => Response::new(StatusCode::OK, "hello\n"),
        _ => Response::new(StatusCode::NOT_FOUND, "no such page\n"),
    }
}

/// Each failure to read a request has its own status, such as 408 or 413.
fn refuse(error: &Error) -> Response {
    let status = StatusCode::from_u16(error.status_code()).unwrap_or(StatusCode::BAD_REQUEST);
    Response::new(status, format!("{error}\n"))
}

fn main() -> ExitCode {
    let Ok(listener) = TcpListener::bind("127.0.0.1:3000") else {
        http::log("port 3000 is taken");
        return ExitCode::FAILURE;
    };
    loop {
        let Ok((stream, _)) = listener.accept() else { continue };
        let mut reader = Buffered::new(Wire::new(stream));
        let Ok(mut writer) = reader.source().writer() else { continue };
        reader.source_mut().finish_within(Duration::from_secs(5));
        let mut response = match read_request(&mut reader, &Limits::new()) {
            Ok(request) => answer(&request),
            Err(error) => refuse(&error),
        };
        response.set_header("connection", "close");
        let _ = write_response(&mut writer, &response);
    }
}
```

CI builds this program on every change, and the compiler proves that it cannot panic. It answers one visitor at a time, to keep it short. For a real server, use [rattle-axum](https://github.com/jtrefry/rattle-axum), which adds routes, threads, a log, and a clean stop.

## What a stranger can send

| They send | What happens |
|---|---|
| A header or body with no end | Capped: 8 KiB of headers and 1 MiB of body, unless you choose other `Limits` |
| A request that trickles in | `408` once your time limit passes |
| `Transfer-Encoding` on a request | Refused, which keeps request smuggling out |
| A WebSocket message that claims to be huge | Its length is checked before any memory is set aside |
| WebSocket frames that break the rules | Refused: reserved bits, unknown kinds, and unmasked, split, or oversized frames where they are not allowed |

## Reference

The public names follow the Rust [`http`](https://docs.rs/http) and [`hyper`](https://docs.rs/hyper) crates.

| Take | To get |
|---|---|
| `Request`, `Response`, `Method`, `Uri`, `HeaderMap`, `StatusCode`, `Version` | The parts of HTTP, with whole bodies in memory |
| `read_request`, `read_response` | One message from a connection, within `Limits` |
| `write_request`, `write_response` | One message sent |
| `parse_request`, `parse_response`, and `parse_request_head`, `parse_response_head` | The same from bytes you already have |
| `Client` | Outbound calls: `get`, `post`, and `send`, to an `http://` `Url`. `send_over` makes the call on a connection that you opened, and only that can reach an `https://` one |
| `SetCookie`, `parse_cookies` | Cookies, safe unless you say otherwise |
| `ChunkWriter` | A body sent in parts |
| `ws::read_frame`, `ws::write_frame` | WebSocket frames (RFC 6455), and `ws::websocket_accept` for the handshake |
| `Wire`, `Buffered` | A connection, or memory in tests, and the reader over it |
| `Transport` | What to implement to read and write over another kind of connection, such as TLS |
| `Mutex`, `Watched`, `spawn`, `log`, `print`, `Moment`, `unix_time`, `pause` | What a server needs in place of the standard library's own, which may panic. They come from [rattle-base](https://github.com/jtrefry/rattle-base), under the same names |

`Transport` stands in for the standard `Read` and `Write`, whose methods make no promise about panics, so code that uses them cannot be proved. `set_header` replaces a header by name.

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

## See it in a live game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. Its servers read every request with this library. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Try it

Rattle builds on x86-64 Linux. You need `git`, `curl`, and [Bazelisk](https://github.com/bazelbuild/bazelisk) installed as `bazel`. The compiler and the libraries sit side by side in one folder:

```sh
mkdir rattle-dev && cd rattle-dev
git clone https://github.com/anthropics/rattle
git -C rattle checkout 3237c1496bb7566637d2bacf51c67d8c984d4e56
for name in base http; do git clone https://github.com/jtrefry/rattle-$name; done

# A prebuilt compiler, so you need not bootstrap it
mkdir -p rattle/rattle/build
curl -fsSL -o rattle/rattle/build/rattle https://github.com/jtrefry/rattle-tiny-api/releases/download/rattle-3237c14/rattle
echo "f33002fbf311d44a0c1d4df229dbcbed5bdb06e401a992fb12f615fdc35747e0  rattle/rattle/build/rattle" | sha256sum -c
chmod +x rattle/rattle/build/rattle
```

Then run the program above, and open <http://127.0.0.1:3000>:

```sh
cd rattle-http && bazel run //:hello
```

The first build also checks the proofs of the standard library, which takes 10 minutes or more. Later builds reuse them.

## Use it in your app

Add this to `MODULE.bazel`, and `@rattle_http//:http` to the `deps` in `BUILD.bazel`:

```
bazel_dep(name = "rattle_base")
local_path_override(
    module_name = "rattle_base",
    path = "../rattle-base",
)

bazel_dep(name = "rattle_http")
local_path_override(
    module_name = "rattle_http",
    path = "../rattle-http",
)
```

Rattle has no package registry, so an app names the folder of each library it uses. Bazel only honors overrides in the root module, so list `rattle_base` too.

## Read this before you ship

- **Rattle is a research preview.** Anthropic says it is not security audited and should not be used in production. The same goes for this library.
- **What is proved:** memory safety, and that no function here can panic, whatever it is given. The rest is tested, not proved. Rattle's [threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) says what its proofs rest on.
- **Running out of memory** still ends the process.
- **No TLS.** Put a proxy such as Caddy in front. The client refuses `https://` addresses, unless you give `send_over` a connection whose `is_secure` says that nobody on the way can read or change it.
- **HTTP/1.1 only.** The client cannot read a chunked response yet.

## The family

This library is one of many small ones, each with one job, so that an app carries only what it uses. [rattle-framework](https://github.com/jtrefry/rattle-framework) has the goals, [every library](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md) and how they fit together, and [what you can use today](https://github.com/jtrefry/rattle-framework/blob/main/docs/features.md). The showcase is [Rattle Trail](https://github.com/jtrefry/rattle-trail), a multiplayer 3D game: [play it now](https://rattletrail.com).

To work on this library, start with [AGENTS.md](AGENTS.md), and test with `bazel test //...`. The [architecture](https://github.com/jtrefry/rattle-tiny-api/blob/main/docs/architecture/README.md) and [coding patterns](https://github.com/jtrefry/rattle-tiny-api/blob/main/docs/architecture/patterns.md) are shared by the whole family.

The snake at the top is Stormcaller, one of the rare ones to be found in [Rattle Trail](https://github.com/jtrefry/rattle-trail).

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
