# Tech stack

One choice per layer, with the reason and the fallback if the choice does not hold up. Crate and library names are candidates from current knowledge. Check maintenance status and licences when each is first added. The decisions behind the big choices are recorded in [../plan/02-decisions.md](../plan/02-decisions.md).

## 1. Summary

| Layer | Choice |
|---|---|
| Core language | **Rust**, stable toolchain, pinned |
| Async runtime | Tokio, for network I/O only. Hot paths have dedicated threads |
| App shell | **Tauri 2**: bundle, tray, updater, and the settings window |
| Settings and onboarding UI | TypeScript and Svelte in the system web view, loaded only when open |
| Overlay, control strip, command bar | **Native**, per platform. Core Animation panels on macOS |
| Platform access | `objc2` family on macOS, the `windows` crate on Windows, portals plus PipeWire plus AT-SPI on Linux |
| Model access | HTTP/2 streaming and WebSockets to provider APIs. Child processes for agent CLIs |
| Local small models | ONNX Runtime, in-process |
| Local large models | The user's own OpenAI-compatible server, or a bundled `llama-server` sidecar |
| Storage | TOML config, SQLite for state, JSONL records, OS keychain for secrets |
| Protocols | ODL (text), JSON-RPC (IPC), MCP, native messaging (browser bridge), ACP later |
| Browser extension | TypeScript, the current extension manifest version |
| Distribution | Signed installers with signed updates, built in CI |

## 2. Why Rust for the core

The latency path is: capture callback, tile hashing, encode, stream parse, policy check, input event. It needs:

- no garbage-collector pauses,
- zero-copy handling of frame buffers,
- real threads with priorities next to async I/O,
- one binary that holds the OS permissions,
- the same code on three operating systems,
- a type system that can enforce "only gated lines reach the executor".

| Alternative | Why not for the core |
|---|---|
| Swift | Excellent on macOS, and the fastest way to a macOS-only product. It would mean a second core for Windows and Linux |
| TypeScript on Electron | Quickest to start, and what several clones use. The hot path would need native add-ons anyway, and a large runtime would sit in the process that holds the permissions |
| Python | Quick to prototype. Packaging, start-up time and the interpreter lock all work against a low-latency desktop agent |
| Go | A garbage collector, and weaker bindings for the platform APIs needed |
| C++ | Would work. Rust gives the same performance with fewer memory hazards and better tooling for a small team |

The cost of Rust is real: the macOS platform crate is mostly foreign-function calls into Objective-C frameworks, which is slower to write than Swift. The decision record weighs this ([../plan/02-decisions.md](../plan/02-decisions.md#d1-rust-core)). A thin Swift layer inside the macOS crate remains an option if a framework proves too awkward through bindings.

## 3. App shell and UI

| Item | Choice | Why | Fallback |
|---|---|---|---|
| Shell | Tauri 2 | Small binaries, a Rust back end in the same process as the core, tray, bundlers and an updater for all three platforms | A native shell per platform. The core does not change |
| Settings UI | TypeScript, Svelte 5, Vite | Small runtime. Only forms and lists | Any framework. It is a thin layer over core state |
| Core to settings | Tauri commands and events, in process | No extra sockets | |
| Overlay | Native layers per platform behind the `Overlay` trait | A full-screen transparent web view costs compositing time each frame, cannot be reliably click-through per region, and would put a web engine beside every action highlight | None needed. This is the fallback already |
| Styling | Plain CSS with design tokens for settings. Shared colour and type tokens for the native overlay | One look across surfaces | |

The settings window has no ability to approve confirmations or change safety settings without hardware input, and the web view's privileges are limited to the settings commands ([09-safety-privacy.md](09-safety-privacy.md#9-opendive-protects-itself)).

## 4. Platform crates

| Platform | Candidates |
|---|---|
| macOS | `objc2` with its framework crates for AppKit, Core Graphics, Core Animation, Application Services (accessibility), ScreenCaptureKit, Vision, Speech, AVFoundation |
| Windows | The `windows` crate: Graphics.Capture, Direct3D 11, DirectComposition, UI Automation, input, WASAPI |
| Linux | `ashpd` (portals), `pipewire`, `reis` (emulated input), `atspi`, `x11rb` |
| Shared | `cpal` for audio where the platform's voice processing is not needed |

Each OS call sits behind a trait in `od-platform` ([11-platforms.md](11-platforms.md#1-platform-traits)), so a crate can be swapped without touching the core.

## 5. Networking and providers

| Need | Candidate | Notes |
|---|---|---|
| HTTP/2 client with streaming | `reqwest` on `hyper`, with `rustls` | Pooling and keep-alive pings configured explicitly. Three connections per host |
| Server-sent events | A small parser over the byte stream | |
| WebSocket | `tokio-tungstenite` | Stateful transports, and realtime sessions later |
| JSON | `serde`, `serde_json` | Streaming deserialization for tool-argument fragments |
| MCP | The official Rust SDK | Server and client |
| App-server and ACP | JSON-RPC over child-process stdio | Hand-written on `serde` |
| OAuth for Sign in with ChatGPT | A standard OAuth 2 crate with PKCE and a loopback redirect | Confirm the required redirect method in OpenAI's documentation |
| WebRTC | `str0m` or `webrtc` | Only if a provider path needs it. Not before 1.0 |

## 6. Perception and action

| Need | Candidate | Notes |
|---|---|---|
| Scaling and colour conversion | Done by the OS capture API on the GPU | The core receives frames already at model resolution |
| Tile hashing | `xxhash-rust` over the luma plane | |
| JPEG encode | libjpeg-turbo bindings, fed the luma and chroma planes directly | No colour conversion on the CPU |
| Lossless crops | `png` at a fast setting, or WebP where a provider accepts it | For small text |
| OCR | Platform APIs behind the `Ocr` trait | |
| ODL parser | A hand-written lexer and parser in `od-odl` | The grammar is small. No parser-generator dependency |
| Policy engine | Hand-written in `od-safety`, compiled-in rules | No dynamic rule language to get wrong |
| Buffers | A fixed pool of frame buffers | |
| Ring buffers | `rtrb` for audio | Lock-free, one producer and one consumer |

## 7. Voice

| Need | Candidate | Licence note |
|---|---|---|
| Platform recognition (0.1) | Behind the `Speech` trait | |
| Streaming recognition (0.2) | A small streaming model through ONNX Runtime or sherpa-onnx. Chosen by spike S6 | Check each model's weights licence |
| Voice activity detection | Silero VAD through ONNX Runtime | MIT |
| Turn detection, for tap-to-talk | Smart Turn through ONNX Runtime | BSD 2-clause |
| Stop-word spotter | A small keyword model through ONNX Runtime | To choose |
| Resampling | `rubato` | |
| Speech output | The platform voice first. Kokoro through ONNX Runtime later | Apache-2.0 |
| ONNX Runtime bindings | `ort` | Small thread pools, no spinning, so inference does not starve hot threads |

## 8. Local language models

| Path | When |
|---|---|
| The user's own server | If one is running. No new install |
| A bundled `llama-server` sidecar from llama.cpp | For a zero-setup local profile. Supports grammar-constrained output and prompt-cache reuse |
| A local decision model | For the local decider. Open weights where the licence allows |

OpenDive bundles a runtime, never weights. The sidecar listens on a user-only socket, or a random loopback port with a token, and has no network access of its own.

## 9. Storage and configuration

| Data | Choice |
|---|---|
| Settings, registry, profiles | TOML, read with `serde`, each with a schema version and migrations |
| Paths | The `directories` crate for platform-correct locations |
| State: shortcuts, skills index, memory, per-app tuning | SQLite through `rusqlite` with the bundled library |
| Audit log | JSONL, encrypted with an authenticated cipher from a maintained crate, key in the keychain |
| Timing trace | JSONL, compressed on rotation |
| Secrets | The `keyring` crate over each OS keychain |

## 10. Observability

| Need | Choice |
|---|---|
| Structured logs | `tracing`, with content fields forbidden by a lint |
| Latency clocks | A dedicated recorder in `od-records` on the monotonic clock. Not derived from logs |
| Timeline view | Export a session's timing trace to a standard trace-viewer format |
| Crash reports | Local files. Sending is opt-in and carries no content |

## 11. Build, test and release

| Need | Choice |
|---|---|
| Workspace | A Cargo workspace with one lockfile. `rust-toolchain.toml` pins the compiler |
| Task runner | `cargo xtask` for dev, fixture, bench and signing tasks |
| Allocator | `mimalloc`, if benchmarks show a gain |
| Release profile | Link-time optimization, one codegen unit, symbols split out |
| Tests | `cargo nextest`. `proptest` for properties. `cargo-fuzz` for the parser and the policy engine. `insta` for snapshots |
| Microbenchmarks | `criterion` or `divan` |
| HTTP mocks | `wiremock`, plus recorded-stream replay |
| Lint and format | `rustfmt`, `clippy` with warnings denied in CI. One formatter and linter for TypeScript |
| Dependency hygiene | `cargo-deny` for licences and advisories. `cargo-vet` or an equivalent review record for hot-path and safety crates |
| CI | GitHub Actions on macOS, Windows and Linux runners. Actions pinned by commit |
| Bundling | Tauri's bundler |
| Updates | Tauri's updater, with the signing key kept offline ([09-safety-privacy.md](09-safety-privacy.md#15-supply-chain)) |
| Signing | A developer ID with notarization on macOS. Authenticode on Windows |
| Release artefacts | A software bill of materials, checksums, and build provenance per release |

## 12. Fixtures

- **Fixture app:** a small native program built with an immediate-mode Rust GUI toolkit that integrates AccessKit, so it exposes a real accessibility tree on every platform.
- **Virtual desktop:** a headless simulation behind `od-platform-virtual`, driven by scene files ([16-reference.md](16-reference.md#12-fixtures-and-tasks)). The onboarding demo renders the same scenes in the settings window.
- **Mock model:** a scripted producer with configurable first-line delay and token rate, including an adversarial mode for safety tests.

## 13. Dependency rules

1. Every third-party dependency on the hot path sits behind an OpenDive trait.
2. Permissive licences only in the shipped binary. Model licences are separate and shown to the user.
3. No dependency that contacts the network on its own.
4. Prefer fewer, well-maintained crates. A small amount of copied, understood code beats a large unknown dependency on the latency path.
5. Anything using private or undocumented OS interfaces is isolated in an optional backend, never the default path.
6. `od-odl` and `od-safety` depend on nothing with OS or network access.

## 14. What a contributor needs

- The pinned Rust toolchain, and Node for the settings UI.
- The platform SDK for their OS.
- `cargo xtask dev` runs the core against the virtual desktop with the mock model: no permissions, no keys, any OS.
- `cargo xtask fixture` runs the native fixture app for platform work.
- On macOS, `cargo xtask sign-dev` signs builds with one stable local identity so permissions persist between builds.
- `CONTRIBUTING.md`, `SECURITY.md` and a code of conduct exist from the first public release.
