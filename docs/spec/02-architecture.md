# Architecture

## 1. Shape of the system

OpenDive is one native app. A Rust core owns everything on the latency path. Native panels draw the overlay. A web view is used only for the settings and onboarding window.

```mermaid
flowchart TB
    subgraph APP["OpenDive app (one signed bundle)"]
      direction TB
      subgraph CORE["Core process (Rust)"]
        CAP[Capture] --> PER[Perception]
        AX[Accessibility workers] --> PER
        AUD[Audio in] --> VOICE[Voice]
        MON[Input monitor and stop thread] --> CON
        PER --> CON[Conductor]
        VOICE --> CON
        CON --> LOOP[Agent loop: reflex, decider, actor, planner]
        LOOP --> SUB[submit]
        SUB --> GATE[Safety gate]
        GATE --> EXE[Executor]
        LOOP --> PROV[Provider adapters]
        CON --> REC[Audit log and timing trace]
        CON --> OVL[Overlay and control strip, native]
        CON <--> WIN[Settings window, web view]
        CON <--> IPC[Local IPC server]
      end
      GUARD[Guardian helper]
      CORE <-->|heartbeat| GUARD
    end
    EXE --> OS[OS input and accessibility actions]
    GUARD -.->|release all, if the core dies| OS
    PROV --> NET[Model APIs]
    PROV --> CLIS[Agent CLIs, child processes]
    PROV --> LOCAL[Local model servers]
    CLI[opendive CLI] --> IPC
    MCP[MCP shim] --> IPC
    EXT[Browser extension] -->|native messaging| BH[Bridge host] --> IPC
```

The only route to the executor is `submit`, through the gate.

## 2. Processes

| Process | What it is | Why separate |
|---|---|---|
| **OpenDive app** | The core, the overlay panels and the settings window. Holds the OS permissions | The OS ties screen-capture and input permissions to one signed app. A helper started from a terminal would be attributed to the terminal |
| **Guardian** | A tiny helper in the same signed bundle, connected to the core by a pipe. It can post only key-up, button-up and one Escape, and takes no commands | If the core crashes or hangs while a key or button is held, something else must release it ([09-safety-privacy.md](09-safety-privacy.md#what-makes-the-budgets-real)) |
| `opendive` CLI | A thin client of the app's local socket | Scripting, benchmarks, `doctor` |
| MCP shim | `opendive mcp` over stdio, forwarding to the app | Lets an MCP client use OpenDive's tools under the app's permissions and consent |
| Bridge host | The native-messaging endpoint for the browser extension | Browsers start it themselves ([17-browser-bridge.md](17-browser-bridge.md)) |
| Agent CLIs | The user's own agent binary, started on demand under the launch contract | Separate products with their own sign-in |
| Local model server | The user's own server, or a bundled sidecar | Isolation, and reuse of what the user already runs |

Child processes do not inherit the app's capture or control permissions ([09-safety-privacy.md](09-safety-privacy.md#14-child-processes)).

A headless build (`opendive daemon`) runs the core against the virtual desktop for CI and benchmarks. It can arm itself only on the virtual platform, or when started by the user with an explicit flag.

## 3. Workspace layout

```
opendive/
  crates/
    od-core/        conductor, state machine, identifiers, session
    od-perception/  frame bus, change detection, readiness, index, observation builder
    od-odl/         ODL lexer, streaming parser, types            (no OS, no network)
    od-safety/      policy engine, gate, GatedLine, confirmations (no OS, no network)
    od-exec/        executor, target resolution, guards, backends
    od-loop/        tiers, chunk queues, context builder, shortcuts
    od-providers/   roles, adapters, registry, profiles, auth
    od-voice/       audio capture, VAD, recognition, stop-word spotter, speech output
    od-platform/    traits: Capture, Input, InputMonitor, A11y, Apps, Overlay, Hotkeys, AudioIn, AudioOut, Ocr, Speech, Permissions, Power, Spawn
    od-platform-macos/  od-platform-windows/  od-platform-linux/  od-platform-virtual/
    od-records/     clocks, audit log, timing trace, replay reader
    od-ipc/         local JSON-RPC server and client
    od-mcp/         MCP server and client
    od-bridge/      browser bridge host
    od-bench/       suite drivers, mock model, reports
    od-cli/         the opendive binary
    od-guardian/    the guardian helper
  app/              the bundle: Tauri shell (src-tauri) and settings UI (TypeScript)
  extension/        the browser extension
  fixtures/         fixture app, virtual desktop scenes, adversarial scenarios
  registry/         models, providers, profiles, policy source, app categories
  docs/
```

Rules:

- `od-odl` and `od-safety` have no OS or network dependencies, so they are quick to test and fuzz.
- `od-exec` accepts only `GatedLine`, a type that only `od-safety` can construct. A build check fails if anything else depends on the executor's internals.
- Nothing above `od-platform` calls an OS API directly.
- `od-platform-virtual` implements every platform trait against the virtual desktop, so the whole core runs in CI with no OS permissions.
- Provider adapters depend on roles, never on each other.

## 4. Threads

A general async runtime handles network I/O. Anything that must never wait for it gets its own thread.

| Unit | Kind | Priority | Job |
|---|---|---|---|
| **Stop thread** | Dedicated, owns the input monitor's event source | Highest | Sees stop gestures and real input. On stop it **posts release-all itself**, then tells the conductor. It takes no lock that any other thread holds |
| **Executor** | Dedicated | Interactive | Resolves targets, posts input in bounded bursts, evaluates guards |
| **Conductor** | Dedicated, single-threaded event loop | Interactive | Owns all session state. The only writer |
| Capture | OS callback | Interactive | Receives frames, publishes the newest |
| Perception | Small worker pool | Normal | Tile hashing, keyframe encoding, observation building |
| Accessibility workers | One per target app, replaceable | Normal | Every accessibility call. A call that exceeds its timeout is abandoned with its thread, and a new worker is started |
| Audio in | Realtime audio callback | Realtime | Copies samples into a lock-free ring buffer |
| Voice | Dedicated | Interactive | Voice activity, recognition, stop-word spotting |
| Network | Async runtime | Normal | One task per in-flight model call, each cancellable |
| Records | Async task | Low | Writes to disk. Never blocks anything |
| UI bridge | Main thread | Normal | Pushes state to the overlay panels and the settings window |

Hot-path rules:

1. The conductor never blocks and never does heavy work. It receives events, updates state and sends commands.
2. The stop path shares nothing with the action path that could stall it. It does not go through the conductor to release inputs.
3. An accessibility call never runs on the conductor, executor or stop thread.
4. No lock is held across an await point.
5. Frames use pooled buffers. No per-frame heap allocation after warm-up.
6. Frame delivery is **latest wins**. A slow consumer skips frames and never queues stale ones.
7. Every channel is bounded. A full channel is reported, not buffered.
8. While a session is armed, the app opts out of OS power throttling and its hot threads ask for interactive scheduling.

## 5. Core types

| Type | Meaning |
|---|---|
| `Frame` | One captured image with capture time, display ID, scale and changed tiles |
| `ScreenIndex` | The compact list of interactive elements in the focused window, with references such as `@e17` |
| `Observation` | What a model is shown: app and window, index or diff, optional keyframe or crops, events. Each has a sequence number |
| `Line` | One parsed ODL command, with its chunk, line number and the observation it was written against |
| `Chunk` | The lines of one producer response, executed in order from one queue |
| `Origin` | Where a request came from: the user, an external client, or observed content |
| `Verdict` | The gate's answer for a line: allow, hold for confirmation, or block, with the rule that decided |
| `GatedLine` | A line that passed the gate. The only thing the executor accepts |
| `Epoch` | A counter bumped on stop. Anything tagged with an old epoch is discarded |
| `Record` | An entry in the audit log or the timing trace |

## 6. Session states

```mermaid
stateDiagram-v2
    [*] --> Disarmed
    Disarmed --> Idle: user arms
    Idle --> Disarmed: user disarms, lock, sleep
    Idle --> Listening: talk key down
    Idle --> Thinking: typed request
    Idle --> Acting: typed direct command
    Thinking --> Idle: done or failed
    Listening --> Acting: direct command
    Listening --> Thinking: request for the model
    Listening --> Idle: nothing said
    Thinking --> Acting: first line dispatched
    Thinking --> Previewing: Assist mode, chunk ready
    Previewing --> Acting: approved
    Previewing --> Idle: discarded
    Acting --> Thinking: chunk ended, more to do
    Acting --> Confirming: gate holds a line
    Confirming --> Acting: approved
    Confirming --> Thinking: declined
    Acting --> Paused: real input, talk key, first Escape
    Thinking --> Paused: real input, talk key, first Escape
    Paused --> Listening: talk key held
    Paused --> Acting: continue, screen unchanged
    Paused --> Thinking: continue, screen changed
    Paused --> Idle: second Escape within a second, or stop
    Acting --> Idle: done or failed
    Acting --> Blocked: a step is the user's to do
    Blocked --> Thinking: user did it
    Blocked --> Idle: user cancels
```

- **Stop** from any state goes to Idle: the epoch is bumped, every in-flight call is cancelled, every queue is dropped, and every held key and button is released.
- **Pause** freezes the chunk queue and keeps it.
- Real input does not pause while Confirming or Previewing, because the user is expected to use the keyboard there.
- Sleep, screen lock, fast user switching and a revoked permission all force Disarmed.

## 7. Life of one voice request

```mermaid
sequenceDiagram
    participant U as User
    participant V as Voice
    participant C as Conductor
    participant P as Perception
    participant A as Actor model
    participant G as Gate
    participant X as Executor
    U->>V: talk key down
    C->>A: pre-stage current observation
    U->>V: speaks
    V->>C: partial words (live caption)
    V->>C: silence onset
    C->>A: speculative request (lines buffered)
    U->>V: talk key up
    V->>C: final transcript, unchanged
    A-->>C: first ODL line
    C->>G: submit line 1
    G-->>X: gated line
    X->>P: wait for target, dispatch, watch for readiness
    A-->>C: more lines
    C->>G: submit as each earlier line completes
    P-->>C: ready, guard passed
    C->>A: next observation, only if more is needed
```

What carries the speed:

- The observation is uploaded **before** the request exists.
- The model is called **before** the key is released.
- Lines execute **as they arrive**.
- Each line waits for its own target, so one response can cross several screen changes.
- Results are checked **locally**, so the model is called again only when needed.

## 8. Identifiers and cancellation

Every line, call and guard carries three identifiers ([05-agent-loop.md](05-agent-loop.md#10-interruptions)):

| Identifier | Bumped by | A mismatch means |
|---|---|---|
| Session epoch | Stop | Discard |
| Chunk | Correction, decline, failed target or guard | Drop the rest of that chunk |
| Observation sequence | Each new observation | Coordinates are stale. Speculative buffers must be re-checked |

- A result is applied only if its epoch and chunk still match what the conductor expects. An older observation only invalidates coordinates and speculative buffers.
- The executor checks for cancellation between bursts and inside every wait.
- One input action always completes with its release, so nothing is left held.

## 9. Local IPC

JSON-RPC 2.0 over a user-only Unix socket, or a named pipe on Windows. Methods, the handshake and error codes are in [16-reference.md](16-reference.md#13-local-ipc).

- The CLI, the MCP shim and the bridge host all use it.
- The server checks the code identity of whoever connects. Only OpenDive's own signed CLI, MCP shim and bridge host may connect. They are transports: the principal is whatever process started them, and it needs the user's consent and a grant.
- Requests through it have external origin. No method can arm a session, answer a confirmation, grant a scope or change safety settings.

## 10. Configuration and storage

| Data | Where | Form |
|---|---|---|
| Settings | Platform config directory, `config.toml` | TOML, with a schema version |
| Registry, profiles | Shipped defaults plus user overrides | TOML |
| Safety policy | Compiled in. A user file can only add stricter rules | TOML source |
| Secrets | OS keychain | Never on disk in plain form |
| Audit log | Platform data directory | JSONL, encrypted with a keychain key, kept for `audit_days` |
| Timing trace | Platform data directory | JSONL, no content, rolling |
| Shortcuts, skills index, memory | Platform data directory | SQLite. Shortcut rows are authenticated |
| Model files | Platform cache directory, or the model server's own store | As downloaded, verified by digest |

Precedence: command-line flag, then environment, then user config, then profile, then shipped default. A flag or variable cannot loosen a safety setting.

Schema changes ship with a migration and keep the previous file as a backup.

## 11. Failure handling

| Failure | Behaviour |
|---|---|
| Provider error or timeout | Retry once on a warm connection, then use the next entry in the chain if it is with the same company. Tell the user in a caption |
| Slow first token | A hedged request, if the preset allows it |
| Rate limit or plan cap | Name the limit. Do not retry in a loop |
| A target never becomes usable, or a guard fails | End the chunk, observe again, tell the actor what failed |
| The same line repeats with no screen change | Loop: planner, then ask the user |
| A permission is revoked mid-session | Disarm, explain, link to the setting |
| Capture stalls | Perception is marked stale. Nothing executes on a stale screen |
| An app stops answering accessibility calls | The call is abandoned at its timeout. The task is told, and the user is offered wait or stop |
| The stop listener fails its liveness check | Acting pauses until it recovers |
| An agent CLI exits | Start the standby. On a second failure, disable that route for the session |
| The core crashes or hangs | The guardian releases all inputs. On next launch, release-all runs again and the user is shown what was in progress |
| Disk full | Records stop being written, the user is told, and acting continues only for direct commands |

The app degrades in a fixed order: lose the planner before the actor, lose voice before typed input, lose speed before safety.
