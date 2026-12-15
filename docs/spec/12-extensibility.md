# Extensibility

Ways to script or extend OpenDive: the CLI, the MCP server, tools the agent can call, skills and hooks. Every one of them goes through the same safety gate, and none of them can loosen it. The security rules for these interfaces are in [09-safety-privacy.md](09-safety-privacy.md#13-local-interfaces). This file describes what they do.

## 1. CLI

`opendive` is a thin client for the running app ([02-architecture.md](02-architecture.md#9-local-ipc)).

| Command | Purpose |
|---|---|
| `opendive doctor` | Check permissions, devices, providers, model servers and platform capabilities. Each failure names its fix |
| `opendive status` | State, profile, armed or not |
| `opendive say "…"` | Submit a typed request. Needs an armed session, and the user's consent for the program that ran it |
| `opendive act < file.odl` | Submit ODL lines from a file or standard input. Needs an armed session and the same consent |
| `opendive observe` | Print the current observation |
| `opendive pause`, `opendive stop`, `opendive disarm` | Reduce what OpenDive is doing. Always allowed |
| `opendive bench [suite]` | Run benchmarks ([10-performance.md](10-performance.md#7-benchmark-suite)) |
| `opendive tune` | Calibrate models on this machine |
| `opendive redteam [--model <id>]` | Run the adversarial suite on the virtual desktop ([13-testing.md](13-testing.md#4-red-team-suite)) |
| `opendive replay <session>` | Show a session in timing-trace form: verbs and timings, no typed text. The full record is in the app's activity view |
| `opendive profile list\|use` | Manage profiles |
| `opendive registry update` | Fetch a signed registry update |
| `opendive mcp` | Serve MCP over stdio |
| `opendive daemon` | Run the core headless against the virtual desktop |

What the CLI cannot do: arm a session, answer a confirmation, grant a scope, switch control mode or change a safety setting. Those take a key press or a click in the app. A request sent through the CLI has **external origin**: it is treated more strictly than something the user said or typed into the command bar, because a script, not a person, may have written it.

Every command has `--json` output. Exit codes are stable, so scripts can depend on them.

## 2. OpenDive as an MCP server

Other agents, such as a coding agent or a chat client, can use OpenDive as their eyes and hands. This is also how the agent CLI routes work ([06-providers.md](06-providers.md#8-agent-clis)).

### Tools

| Tool | Input | Output | Notes |
|---|---|---|---|
| `observe` | Options: index, image, region | The observation: header, index text, optional image | Images need their own grant |
| `act` | `lines`: ODL text | Per-line results, then a fresh observation | Lines pass through the gate. Held lines wait for the user |
| `find` | A label or selector | Matching element references | Local match, no model |
| `wait_for` | A guard condition and a timeout | Pass or fail | Lets a client wait without polling |
| `annotate` | Overlay commands | Done | Show-mode drawing |
| `status` | None | Mode, armed state, front app | |

Design choices:

- **One `act` tool that takes ODL**, not one tool per action. A client sends a whole chunk in one call, which is the difference between one round trip and ten.
- `act` returns the new observation, so the client needs no separate `observe` call.
- The tool description carries the short ODL reference, so a client model needs nothing else.

### Consent

- A client's first connection shows a prompt in the app with the client's **verified signer and file path**, not a name it chose for itself, and the permission it asked for: observe, observe with images, or observe and act.
- A grant to act lasts for the current armed session, at most 60 minutes. While the client acts, the overlay shows "controlled by" and the client.
- A client's lines have no user request behind them, so anything above a benign action gets an explicit confirmation, and no scopes are offered.
- Exclusions, masking and URL trimming apply to everything a client receives.
- Stdio is the default transport. HTTP is off unless the user turns it on, and then it is loopback-only with a per-launch token.

## 3. Tools for the agent

OpenDive is also an MCP client. Tool servers the user adds become actions the planner can take instead of using the GUI.

Why it matters for speed: a calendar tool creates an event in one call. Doing the same through the calendar app takes a dozen actions.

Rules:

- Servers are added by the user, in settings, and listed with their tools.
- Every tool starts classified as **having side effects** and needs confirmation, until the user marks it read-only.
- A tool that can reach the network counts as external communication for any argument that did not come from the user's own words.
- Tool definitions are pinned by hash. A changed definition needs approval again.
- Tool descriptions and results are untrusted content, fenced like screen text.
- Tool definitions are loaded when needed, not placed in every prompt, to keep prompts short.
- Tool servers run as children without the app's permissions and without provider keys.

In ODL a tool call is a `tool` line, so that it passes through the gate like every other action. The word is reserved now and the line ships after 1.0 ([04-action-language.md](04-action-language.md#13-compatibility-and-planned-additions)):

Planned syntax, not valid ODL 1:

```text
tool calendar.create_event {"title":"Dentist","start":"2027-01-12T15:00"}
```

Until then, tool servers cannot be called at all. There is no path for a tool call that skips the gate.

## 4. Skills

A skill is a folder with a `SKILL.md`: a name, a one-line description, and instructions for a kind of task or an app. The format matches what other agent tools already use, so skills can be shared.

```
skills/
  spreadsheet-pivots/
    SKILL.md
  mail-triage/
    SKILL.md
```

How they are used:

- Only names and descriptions are listed for the model. Full text is loaded when a skill is selected for a task.
- A skill may include ODL snippets as worked examples.
- A saved shortcut can be exported as a skill.

Limits:

- A skill loads only after the user approves its content, shown raw with non-printing characters made visible. A changed file needs approval again.
- A third-party skill's text is observed content. It can advise the model. It cannot instruct OpenDive, change policy, grant scopes or turn off confirmations.
- A small bundled set covers common apps. Users add their own in the config directory.

## 5. Hooks

For local automation, commands can be set to run on events. They are added in the settings window and stored in the authenticated settings store, not in `config.toml`.

| Event | Example use |
|---|---|
| `task.start`, `task.done`, `task.failed` | Log to a file, send a notification |
| `confirm.shown` | Play a sound |
| `session.armed`, `session.disarmed` | Toggle a focus mode |

- Hooks receive a small JSON event on standard input. It never includes typed text, screen content or what a confirmation showed.
- They run outside the hot path and cannot block or alter actions.
- They are added only in the settings window, run without the app's permissions, and get a minimal environment with no provider keys.
- On a platform where a child cannot be denied the app's permissions, hooks and stdio tool servers are unavailable.

## 6. Embedding the core

`od-odl`, `od-safety`, `od-perception` and `od-exec` are libraries. Another Rust program can embed them without the UI. The public surface is the role traits, the platform traits and the conductor's events. It is kept small on purpose and versioned with the app. The executor still accepts only gated lines, so an embedder gets the gate whether it wants it or not.

## 7. Compatibility

| Surface | Promise |
|---|---|
| ODL 1 | Lines keep their meaning ([04-action-language.md](04-action-language.md#13-compatibility-and-planned-additions)) |
| CLI | Commands and `--json` fields are additive within a major version |
| MCP tools | Names and required fields are stable within a major version |
| IPC | Versioned in the handshake. The CLI refuses a mismatched app with a clear message |
| Records | Versioned. Old sessions stay readable |
| Config, registry and policy files | A schema version in the file, with migrations. Unknown fields are ignored with a warning in config and registry files. In a policy file they are an error, and the shipped policy is used |

Before 1.0, any of these may change between minor versions. The changelog says when.
