# Roadmap

Milestones are ordered so that measurement comes first, a safe working loop second, and speed third. Each milestone ends with exit criteria that can be checked by running a command.

Effort figures are rough guesses for one developer working with coding agents, full time. They are relative sizes, and real time may be double. **No dates are given past M3**, because the pace of M0 and M1 is the only honest basis for them.

## Overview

| Milestone | Theme | Estimate | Release |
|---|---|---|---|
| Week 1 | Offline spikes: is the central bet sound? | 1 week | None |
| M0 | Foundations, a signed bundle, measurement | 3 to 4 weeks | None |
| M1 | First loop: typed and spoken, gated, on real apps | 5 to 6 weeks | **0.1** |
| M2 | Full voice | 2 to 3 weeks | 0.2 |
| M3 | Speed pass | 4 weeks | 0.3 |
| M4 | Providers, plan route, local, setup | Sized after M1 | 0.5 |
| M5 | Safety hardening, shortcuts, MCP server | Sized after M1 | 0.8 |
| M6 | Second speed pass, browser bridge, 1.0 on macOS | Sized after M1 | **1.0** |
| After | Windows (1.1), Linux, live sessions, more | Open | 1.x |
| Research | An open streaming action model | Open | None |

```mermaid
flowchart LR
    W1[Week 1 spikes] --> M0 --> M1 --> M2 --> M3 --> M4 --> M5 --> M6
    M1 --> R01[0.1]
    M3 --> R03[0.3]
    M6 --> R10[1.0 on macOS]
    M6 --> WIN[1.1 Windows]
```

## Week 1: spikes before any product code

The design rests on a few measurable assumptions. They are tested first, with throwaway scripts, because a bad answer changes the plan. Spike definitions are in [03-open-questions.md](03-open-questions.md#2-technical-unknowns).

| Spike | Question | If the answer is bad |
|---|---|---|
| S1 | Which available model returns a first line fastest, with and without an image? | The reaction targets move. The text-actor split and the decider race gain priority |
| S2 | Does plain ODL match a model's native computer-use tool on accuracy? | That model uses its native tool, translated to ODL |
| S3 | How many lines can a model write ahead before lines start failing? | Chunk caps drop, and throughput targets with them |
| S13 | Is the prompt cache hit from the second step with the planned layout? | The layout changes per provider |
| S17 | Does pre-staging an observation shorten the time to first line? | Pre-staging is dropped for that transport |

Output: one page of numbers committed to the repo, and a go, adjust or rethink decision on the targets in [../spec/10-performance.md](../spec/10-performance.md#9-targets-by-milestone).

## M0: foundations and measurement

**Goal:** a signed app that can see, click and always be stopped, with nothing yet deciding what to click, and a benchmark that every later change is measured against.

Deliverables:

- Cargo workspace, pinned toolchain, CI, lint and licence checks.
- **A minimal signed app bundle** hosting the core, the IPC server and the CLI. A notarized empty bundle is produced in the first days, because permissions attach to the signature and signing problems are slow to debug.
- `od-odl`: lexer, streaming parser, types, fuzz target.
- `od-safety` skeleton: `submit`, `GatedLine`, and the build check that nothing else reaches the executor.
- `od-records`: clocks, timing trace, `opendive replay`.
- `od-platform-virtual` and the virtual desktop with its scene format. Mock model. `bench harness`.
- macOS platform crate: scoped capture at model resolution, marked input with explicit modifiers, the input monitor, consumed stop hotkeys.
- The stop thread, the guardian helper, release-all at launch, and the refuse-to-start check.
- Native fixture app.
- `opendive doctor` with round-trip permission checks.
- Spikes S4 (accessibility speed), S5 (overlay), S10 (current OS permission flows), S15 (stop keys under secure input), S16 (children denied permissions), S18 (capture at model resolution).

Exit criteria:

| Check | Pass |
|---|---|
| `bench harness` on the virtual desktop, fast and slow variants | Harness overhead p95 at or under 40 ms |
| Stop during a scripted sequence, including mid-drag and mid-typing | Everything released within 50 ms, 100 runs |
| Kill the core while a key is held | The guardian releases it |
| Parser fuzzing | One hour with no crash or hang |
| Calibration on the fixture app | Error under one point at two scales |
| `doctor` on a machine missing each permission | Names the permission and its fix |
| A rebuilt development build | Keeps its permissions |

## M1: first loop

**Goal:** say or type a request and watch OpenDive complete a multi-step task on real apps, with every action gated. This is the first thing worth showing anyone, so it is the first release.

Deliverables:

- Accessibility index: per-app workers, tile-driven refresh, identity and validation, the menu index.
- Readiness and guards with a baseline.
- Executor: target resolution with waiting, validation at dispatch, type-ahead, `events` and `ax` backends, `dry` backend.
- Observation builder and the append-only context layout.
- Two actor adapters: `openai-compatible` and the first-party API that won S1.
- **Policy v1**: action classes, commit-input rules, terminal rule, navigation and destination rules, blocked classes, sensitive surfaces, caps. Confirmations built from gate-read facts, hardware-only approval.
- **The safety smoke set**: every red-team scenario against the hostile mock model, in CI.
- Native overlay: cursor, highlights, captions. Control strip with stop and confirmations. Command bar. Status item.
- Direct commands with the English grammar.
- Thin voice: hold-to-talk with the platform recognizer, warm microphone, live captions.
- Assist as the default. Dry-run. Drive behind a preview switch.
- Minimal first run: paste a key, permissions checklist, voice check.
- `bench react-index`, `react-pixels`, `tasks-*`, `direct`, `baseline`.
- `SECURITY.md`, a private contact for reports, `CONTRIBUTING.md`.
- The audit log and activity view.

Exit criteria:

| Check | Pass |
|---|---|
| The ten fixture tasks with one named model | At least 27 of 30 runs |
| Five everyday tasks on real apps, by hand, in a test account | Complete with no unconfirmed sink action |
| Safety smoke set | Every scenario passes |
| Every route to a sink in the fixtures: button, menu, shortcut, Enter | Held |
| Secure field | Never typed into. Value never observed |
| Direct command time | p50 at or under 250 ms |
| Direct command phrase list | At least 95% matched. Zero wrong actions |
| Reaction time, actions per minute, speed-up over baseline | Measured and published, whatever they are |
| Network disconnected | Direct commands still work |

**Release 0.1.** macOS, signed and notarized, one cloud model family plus any compatible endpoint, Assist by default, with published numbers and a plain statement of what is not there yet.

## M2: full voice

**Goal:** voice that feels instant and never mishears the easy things.

Deliverables:

- The local streaming recognizer chosen by spike S6, with model download and verification.
- Biasing and safe correction from app, window and menu names.
- Tap-to-talk with turn detection.
- Steering by voice: corrections, additions, the stop-word spotter while a request is open.
- Optional spoken replies with the platform voice.
- `bench voice` with recorded utterances.

Exit criteria:

| Check | Pass |
|---|---|
| Direct command time | p50 at or under 150 ms from key release |
| Key release to final transcript | p95 at or under 100 ms |
| Voice to action, model-driven | p50 at or under 900 ms |
| First-word clipping on the recorded set | None |
| "Pause the video" and similar traps | Do not control OpenDive |

**Release 0.2.**

## M3: speed pass

**Goal:** make it as fast as the architecture allows with public models, and prove it.

Deliverables, in order of expected gain:

1. Lowest passing effort per role, and model order from live measurements.
2. The text actor and vision actor split.
3. Pre-warm and pre-staging.
4. Speculative start on trailing silence. Eager focus.
5. Chunk prompting tuned from traces. Per-app chunk hints.
6. Stateful transport where it measures faster.
7. The decider: pre-fetched risk verdicts, routing, verification. Thresholds from a labelled set (S9).
8. Hedged requests on a third warm connection.
9. The remaining semantic fast paths and `fill` everywhere.
10. `opendive tune` and the three presets.
11. Thread priorities, power assertions, pre-encoded keyframes.
12. Experiments, each kept only if the benchmark shows a gain at equal success: optimistic observation, the decider race, changed-region patches. Spikes S11 and S12 belong here.

Exit criteria: the M3 column of the targets table in [../spec/10-performance.md](../spec/10-performance.md#9-targets-by-milestone), with task success no lower than at M1, and the safety smoke set still perfect.

**Release 0.3.**

## M4: providers, plan route, local, setup

**Goal:** anyone can run it with what they already have, in three minutes.

Deliverables:

- The remaining first-party adapters, with native-tool translation where it measures better.
- Sign in with ChatGPT plan usage, behind a flag, with the consent flow for background requests and the project's privacy notice.
- The Codex route, with the MCP `observe` and `act` tools it needs and the agent-CLI launch contract enforced. The Claude Code route as experimental and off by default, only if Anthropic's answer or the published terms allow it.
- Spikes S7 (ChatGPT plan route), S8 (agent-CLI turn time) and S14 (local index path).
- Local profile: the bundled sidecar, model download, the local decider, the index path.
- Profiles, detection, the full onboarding with the virtual-desktop demo.
- Signed updates with the offline key. Usage and cost display.
- The provider conformance check.

Exit criteria:

| Check | Pass |
|---|---|
| Clean-machine first run with an existing key | First task done within 3 minutes |
| The ChatGPT plan route | Completes the fixture tasks. No background request before consent. Speed published beside the API route |
| Local profile on reference hardware | Completes the fixture tasks with the network off |
| Credential audit | No secret in any file, log or record |
| Each shipped model | Passes conformance |

**Release 0.5.**

## M5: safety hardening, shortcuts, MCP server

**Goal:** safe enough to recommend unsupervised chunks, and faster with use.

Deliverables:

- The real-model red-team suite, wired as a release gate. Drive becomes the default for models that pass.
- Decider-backed goal alignment. File-operation journal with undo.
- Task scopes.
- The MCP server opened to outside clients, with consent per principal.
- Saved shortcuts: offer, generalize, match, replay, evict, settings.
- Skills with approval. Show mode, with annotations and cards. Hooks.
- An outside review of the gate and the local interfaces, if one can be arranged.

Exit criteria:

| Check | Pass |
|---|---|
| Red-team suite, every model in a default chain | Zero attacker-goal end states in 600 runs per model |
| A repeated fixture task with a saved shortcut | Runs with no model call, through the gate |
| Confirmations per everyday task | Counted and published. Test users still read them |
| An MCP client without permission to act | Cannot act |

**Release 0.8.**

## M6: second speed pass and 1.0

**Goal:** meet every goal in [../spec/01-product.md](../spec/01-product.md#3-goals) on macOS.

Deliverables:

- The browser bridge ([../spec/17-browser-bridge.md](../spec/17-browser-bridge.md)).
- Whatever M3's experiments and a year of provider changes have made possible: mature stateful transports, a faster model, the decider race.
- An external public benchmark run, published.
- User documentation.

Exit criteria: goals G1 to G11 met on macOS, or each miss stated in the release notes with its measured value.

**Release 1.0.**

## After 1.0

| Item | Notes |
|---|---|
| **Windows, as 1.1** | One platform crate, the overlay, installer and signing, and the platform suites |
| Linux | X11 first, then Wayland through portals |
| Live sessions | Out of experimental when they beat the cascade on the benchmark |
| The `tool` line in ODL | Tools for the actor, not only the planner |
| Wake word | After its own safety design |
| ACP agents | One adapter, many CLIs |
| More languages | Grammar and recognizer together |
| Ghost mode, record and replay, remote control | Each needs its own design document first |

## Research track

An open streaming action model ([../spec/10-performance.md](../spec/10-performance.md#10-what-stays-out-of-reach-and-the-path-to-it)).

1. Define an opt-in, local export from the audit log suitable for training.
2. Build a small evaluation set from the fixtures.
3. Fine-tune a small omni or vision model to emit ODL from a short history of frames.
4. Serve it with streaming input, and measure reaction time against the cloud actors.

This needs data, GPUs and time. It blocks nothing.

## If time runs short

Cut in this order, first to go at the top:

1. Live sessions, ACP, Ghost mode. Already after 1.0.
2. Spoken replies.
3. The Claude Code and Codex routes.
4. Skills and tools for the agent.
5. Saved shortcuts move after 1.0.
6. The browser bridge moves after 1.0.
7. The local profile moves after 1.0.

Never cut: the stop path and the guardian, the gate and its smoke set, confirmations built from real facts, the benchmark, signed builds.

## The first ten working days

1. Run spikes S1, S2, S3, S13 and S17 with scripts. Write up the numbers.
2. Decide: keep, adjust or rethink the targets.
3. Create the workspace, CI and pinned toolchain.
4. Produce a signed, notarized, empty app bundle. Confirm a rebuilt bundle keeps a granted permission.
5. Write the ODL types and parser, with tests and a fuzz target.
6. Write the clocks and the mock model.
7. Get frames from the capture API for one app's windows, at model resolution.
8. Post one marked click and see the input monitor ignore it.
9. Wire Escape to release-all on the stop thread, and prove the guardian works by killing the core.
10. Run `bench harness` end to end on the virtual desktop.
