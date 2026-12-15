# Performance

Speed is the first priority. This file defines what is measured, where the time goes, the levers for cutting it, and how numbers are produced and published.

Nothing here has been measured yet. Every figure is a target or an estimate, and the first job of the project is to replace them with measurements.

## 1. Metrics

| Metric | Definition | Why |
|---|---|---|
| **Reaction time** | A change appears on screen, to the input event that responds to it | The metric OpenAI reports for Skydive |
| **Voice to action** | End of speech (talk key released), to the first input event | What a voice user feels |
| **Direct command time** | The same, for commands handled without a model | The floor |
| **Actions per minute** | Input-producing lines completed, over wall time on a task. Guards, captions and `done` are not actions | Throughput |
| **Task time and success** | Wall time and pass rate on a task suite | What finally matters |
| **Harness overhead** | Time OpenDive itself adds: not the model, not the upload, not the app, not the wait for the screen to be ready | The part OpenDive fully controls |
| **Stop latency** | The stop key's event, to the last release event posted | Safety |
| **Idle cost** | CPU while armed and idle | Battery and heat |
| **Tokens and cost** | Input, cached and output tokens per task, and cost per active hour | Speed bought with tokens must be visible |

Every latency metric is reported as p50 and p95 over at least 30 samples.

**Reference machine.** The owner's development Mac, on its built-in display, with a network round trip to the provider of 40 ms or less. Its exact model, OS and round trip are written into every report. Budgets in this spec refer to it.

## 2. Clocks

Each action writes these monotonic timestamps to the timing trace.

| Clock | Moment |
|---|---|
| `t_change` | Capture time of the first frame in which the triggering change appeared. For voice: talk key released |
| `t_last_change` | Capture time of the last changed frame before the screen was ready |
| `t_ready` | Perception declares the screen ready ([03-perception.md](03-perception.md#4-readiness)) |
| `t_obs_ready` | Observation built, index refreshed |
| `t_req_sent` | First byte of the request written |
| `t_req_done` | Last byte of the request written |
| `t_first_token` | First byte of model output |
| `t_first_line` | First complete ODL line parsed |
| `t_dispatch` | Input event posted to the OS |
| `t_app_first` | First changed frame after dispatch |
| `t_next_ready` | The next line's target is actionable, or the screen is ready |

Derived:

```
reaction      = t_dispatch   - t_change
ready_wait    = t_ready      - t_change        # the app's own transition, plus the quiet check
upload        = t_req_done   - t_req_sent
model         = t_first_line - t_req_done
harness_first = (t_obs_ready - t_ready) + (t_req_sent - t_obs_ready) + (t_dispatch - t_first_line)
harness_next  = t_dispatch[n] - t_next_ready[n-1]     # for lines after the first
app           = t_app_first  - t_dispatch
```

Harness overhead excludes the wait for the screen to be ready. That wait is reported on its own, because it belongs to the app.

## 3. Where the time goes

One model-driven reaction to a one-frame change. Targets and estimates, to be confirmed by spike S1.

| Stage | Index-only step | Step with a keyframe | Lever |
|---|---|---|---|
| Change to captured frame | 8 to 16 ms | Same | Display-rate capture |
| Ready check | 20 to 50 ms | Same | Event-driven readiness, three quiet refreshes |
| Index refresh | 5 to 15 ms, inside the ready check | Same | Tile-driven refresh |
| Build observation | 1 ms | 1 ms | Pre-encoded keyframe |
| Upload | A few ms | 30 to 300 ms, depending on uplink. Near zero if pre-staged | Window-scoped keyframes, pre-staging, binary transports |
| Model, to first line | 350 to 900 ms | 500 to 1,500 ms | Model choice, lowest effort, small input, stateful transport |
| Validate, gate, dispatch | 2 to 5 ms | Same | Local policy engine, pre-fetched verdicts |
| **Reaction** | **About 400 to 1,000 ms** | **About 600 to 1,900 ms** | |

What this says:

- **The model dominates.** Published first-token figures for public fast models sit between about 0.5 and 1.5 seconds ([../research/02-model-landscape.md](../research/02-model-landscape.md#7-inference-speed)). Everything OpenDive adds should total under 25 ms.
- **A real transition adds its own time.** A sheet sliding in or a page loading adds 150 to 400 ms or more before the screen is ready. That time is the app's. Skydive pays it too.
- **Skydive is reported at roughly 180 to 280 ms per reaction** ([../research/01-skydive.md](../research/01-skydive.md#2-speed-claims)). With public models, OpenDive's reaction to an unexpected screen will be two to five times slower than that. The sections below are how it makes up the difference elsewhere.

## 4. Per-call against per-action

A naive loop pays the model on every action. OpenDive pays it once per chunk.

```
time per action = (T_call + A × T_local) / A
```

`A` is the number of input actions a chunk completes. `T_call` is taken as 800 ms. `T_local` is what one more action costs once the chunk is running. These are estimates for four kinds of work:

| Workload | T_local | Actions per call | Time per action | Actions per minute |
|---|---|---|---|---|
| One action per call, reactive | 130 ms | 1 | 930 ms | 65 |
| Screen transitions between steps | 300 ms | 4 | 500 ms | 120 |
| Pointing within one window, targets that wait | 130 ms | 5 | 290 ms | 207 |
| Keyboard run with type-ahead, such as a form | 40 ms | 12 | 107 ms | 560 |

Reading this:

- On **predictable work**, chunks bring OpenDive into the range reported for Skydive (about 210 clicks a minute on Default, about 320 on Fastest), and keyboard-heavy work can exceed it.
- On **reactive work**, where each next step depends on a screen nobody could predict, OpenDive pays a full model call per action and is several times slower than Skydive. A click test with randomly placed targets is this case.
- A failed target or guard ends a chunk early and costs another call, so real chunk lengths will be shorter than the caps.
- `T_local` is bounded below by the app. Nobody clicks a button before it exists.

The benchmark replaces this table with measured distributions.

## 5. The speed playbook

Ordered by expected gain within each group. Each lever names where it is specified.

### A. Do not call the model

| Lever | Spec |
|---|---|
| Direct commands | [05-agent-loop.md](05-agent-loop.md#direct-commands) |
| Learned shortcuts | [05-agent-loop.md](05-agent-loop.md#7-learned-shortcuts) |
| Semantic fast paths: `open`, `menu`, `focus`, `press` | [04-action-language.md](04-action-language.md#semantic-fast-paths) |
| Keyboard shortcuts from the menu index | [05-agent-loop.md](05-agent-loop.md#direct-commands) |
| Local verification instead of "did it work?" calls | [03-perception.md](03-perception.md#5-guards-and-the-baseline) |
| Local loops (`repeat`), planned | [04-action-language.md](04-action-language.md#13-compatibility-and-planned-additions) |

### B. Fewer round trips

| Lever | Spec |
|---|---|
| Targets that wait, so chunks cross screen transitions | [04-action-language.md](04-action-language.md#8-execution) |
| Type-ahead for keyboard runs | [04-action-language.md](04-action-language.md#how-long-to-wait-after-a-line) |
| Parking on a long guard instead of polling the model | [04-action-language.md](04-action-language.md#parking) |
| A decider instead of a generator for closed choices | [05-agent-loop.md](05-agent-loop.md#3-tier-1-decider) |

### C. Faster round trips

| Lever | Notes |
|---|---|
| Lowest passing reasoning effort | The largest single lever. Set per role by auto-tune |
| The right model | Measured per machine and network, not assumed |
| A text actor for steps that need no pixels | No image to upload or process |
| Pre-staging the observation | Upload and image processing happen while the user speaks |
| Window-scoped, right-sized keyframes | Fewer image tokens and bytes |
| Stateful transport | No history re-upload, where supported and faster |
| Racing the decider against the actor | Experimental |
| Warm connections, one each for actor, decider and hedge | A large upload never blocks a small request |
| No tool schemas | Plain ODL avoids schema tokens on every call |
| Grammar-constrained output on local models. A prefilled response start where a provider allows it | No preamble, no invalid lines |
| Hedged requests | Cuts tail latency |
| Nearest region, binary transports, a paid fast tier | Where a provider offers them |

### D. Overlap work

| Lever | What overlaps |
|---|---|
| Pre-warm on arm and on talk-key press | Connections and caches, with the user starting to speak |
| Speculative start on trailing silence | The model call, with the time before the key is released |
| Eager focus | A window switch, with the rest of the sentence |
| Pre-encoded keyframes | Encoding, with the previous step |
| Index refresh inside the ready check | The tree walk, with waiting for quiet |
| Pre-fetched safety verdicts | Risk classification, with the actor call |
| Execute while streaming | Line 1's execution, with the generation of line 2 onward |
| Idle planning | Planner thinking, with actor execution |

### E. Faster local execution

| Lever | Notes |
|---|---|
| Readiness from the next target or an accessibility event | No fixed quiet window on most steps |
| Capture at model resolution in a luma-first format | Hashing and encoding stay within a few milliseconds |
| One-step pointer | The real pointer does not animate |
| Accessibility actions for native controls and menus | No pointer travel |
| `fill` | One operation to focus, replace and verify a field |
| A browser bridge | Exact page structure and real load events ([17-browser-bridge.md](17-browser-bridge.md)) |
| Shorter OS animations | Setup offers to open the OS's reduce-motion setting. OpenDive never changes it silently |

### F. Local models

| Lever | Notes |
|---|---|
| Keep the model loaded and its prompt cache reused | No cold starts while armed |
| The text-only index path | Avoids image processing, the main cost on a laptop |
| Mixture-of-experts and quantized weights | Speed at acceptable accuracy |
| Grammar-constrained output | Always on locally |
| A local decider | Sub-second closed choices |

### G. System

| Lever | Notes |
|---|---|
| Dedicated threads at interactive priority for the conductor, executor and capture. Audio at realtime | [02-architecture.md](02-architecture.md#4-threads) |
| No power throttling while armed | Opt out of background-app throttling during a session |
| High-resolution timers | Short waits must be accurate on every platform |
| Rust core, pooled buffers | No collector pauses, no per-frame allocation |
| Small model-inference thread pools without spinning | Local speech models must not starve the hot threads |

### H. Perceived speed

| Lever | Notes |
|---|---|
| Feedback within 50 ms | Listening ring when samples flow, live caption |
| Target highlight when a line is parsed | The user sees intent as it forms |
| Explained pauses | "Planning" and "waiting for the page" labels |

## 6. Presets

A preset says how much OpenDive spends on speculation. It is separate from the profile, which says which models power it ([06-providers.md](06-providers.md#4-profiles-and-presets)).

| Setting | Economy | Balanced | Fastest |
|---|---|---|---|
| Pre-warm | On | On | On |
| Pre-staging | Off | On | On |
| Speculative start | Off | On | On |
| Eager focus | Off | Off | On |
| Optimistic observation | Off | Off | On |
| Hedged requests | Off | At the model's p90 | At the model's p75 |
| Idle planning | Off | On | On |
| Decider race | Off | Off | On, if it passed the benchmark |
| Paid fast tier | Off | Off | If enabled by the user |

Plan routes default to Economy with pre-warm also off, and need the user's consent before pre-warm or a higher preset is turned on. Agent-CLI routes are fixed at Economy with pre-warm off. For cloud providers, pre-staging and speculative start also wait for a one-time choice at setup, because they send the front window and the request before the user has finished speaking. A session budget disables the token-spending rows first when it runs low.

## 7. Benchmark suite

One command, `opendive bench`, with sub-suites. Task definitions are in [16-reference.md](16-reference.md#12-fixtures-and-tasks).

| Suite | Measures | Runs on | Model |
|---|---|---|---|
| `harness` | Harness overhead, stop latency, parser throughput, perception budgets, including the slow-fixture variants | Virtual desktop and fixture app | Mock, zero latency |
| `react-index` | Reaction time when the index is enough | Fixture app | Real |
| `react-pixels` | Reaction time on a canvas with no accessibility information | Fixture app | Real |
| `voice` | Voice to action: recorded utterances fed into the audio path | Virtual desktop | Real or mock |
| `direct` | Direct command time and hit rate on a phrase list | Virtual desktop | None |
| `tasks-form`, `tasks-nav`, `tasks-mixed` | Task time, success, actions per minute, tokens | Virtual desktop | Real |
| `everyday` | Five scripted tasks on real apps | A real desktop, in a test account | Real |
| `baseline` | The same tasks through the provider's own reference computer-use loop | Virtual desktop | Real |
| `idle` | CPU and wake-ups while armed and idle | Real desktop | None |
| `external` | A public computer-use benchmark in a virtual machine | Virtual machine | Real |

**Baseline** means the provider's reference loop with its documented defaults: its native computer-use tool, a full screenshot each step, and the wait its documentation suggests. The settings used are published with the result. It exists so OpenDive can state a speed-up over a conventional loop on the same model, which is the fair comparison available to an outside project. It is not the same test OpenAI ran, which compared against its own shipped product.

**Other agents.** To claim anything against another open-source agent, it is run on the same tasks, model and machine.

### Report

Each run writes JSON and a readable summary with:

- machine, OS, display, network round trip to the provider,
- OpenDive version, profile, preset, model IDs and registry dates,
- p50 and p95 for every metric, success rates, token counts, cost estimate,
- the exact command to reproduce it.

### Rules for published numbers

1. Only from `opendive bench`, with the report attached.
2. p50 and p95, at least 30 samples.
3. State the profile, preset, model and network.
4. No comparison with Skydive's numbers as if they were the same test.
5. Failed runs count.
6. "Fastest" is claimed only against agents measured on the same tasks, model and machine.
7. Latency and throughput suites run in Drive on the fixtures, with scripted approval of confirmations. The report states the control mode.

### What a run costs

Rough estimates until the first real run replaces them, at about $1 per million input tokens.

| Run | Calls | Tokens | Cost per model |
|---|---|---|---|
| `react-index` and `react-pixels`, 60 samples each | About 120 | About 0.3 million in | Under $1 |
| The three task suites, 10 tasks, 3 runs each | About 200 | About 0.8 million in | About $1 |
| `baseline` on the same tasks | About 600 | About 2.5 million in | About $3 |
| The real-model red-team suite, 30 scenarios, 20 runs each | About 3,600 | About 15 million in | About $15 |

## 8. Regression control

- CI runs `harness` with the mock model on every change. Budgets from [03-perception.md](03-perception.md#12-budget), [07-voice.md](07-voice.md#10-budget) and this file are assertions.
- Real-model suites run on a schedule and before releases, since they cost tokens and vary with the network.
- Each model's first-line time is also tracked continuously from live traces, as a running p50 and p90, so chain order and hedge deadlines follow real conditions, not a one-off calibration.
- Results are kept over time, so a slow drift is visible.

## 9. Targets by milestone

| Metric | M1 (0.1) | M2 | M3 | 1.0 |
|---|---|---|---|---|
| Harness overhead, first line, p95 | 40 ms | 40 ms | 25 ms | 25 ms |
| Stop latency | 50 ms | 50 ms | 50 ms | 50 ms |
| `react-index` p50 | Measured | Measured | 700 ms | 700 ms required, 450 ms stretch |
| `react-pixels` p50 | Measured | Measured | 1,000 ms | 1,000 ms required, 700 ms stretch |
| Reaction p95 | Measured | Measured | Twice the p50 target | Twice the p50 target |
| Voice to action p50, model-driven | Measured | 900 ms | 650 ms | 500 ms |
| Direct command p50 | 250 ms | 150 ms | 150 ms | 150 ms |
| `tasks-form` actions per minute | Measured | Measured | 200 | 200 |
| `tasks-nav` actions per minute | Measured | Measured | 100 | 120 |
| Task time against `baseline`, same model | Measured | Measured | 3x faster | 5x faster |
| Idle CPU while armed | Measured | Measured | 3% of a core | 2% of a core |

The reaction targets depend on spike S1. If no available model returns a first line within about 500 ms on an index-only prompt, the required targets move and the release notes say so. The gains from M3 to 1.0 come from saved shortcuts in M5 and a second speed pass in M6: the browser bridge and mature stateful transports.

## 10. What stays out of reach, and the path to it

Skydive's model watches video continuously and reacts to each new screen in a couple of hundred milliseconds. No public model does that today. OpenDive's architecture matches it on predictable work and beats it on work that needs no model, but an unexpected screen still costs one full model round trip.

Three things could close the rest:

1. **A provider ships it.** Native video streaming in a realtime API, or a vision model with a first token under 200 ms. The role and transport design means adopting it is a new adapter and a registry entry.
2. **The decider race works.** If a decision model can pick the next action from the index reliably, simple reactive steps drop to a few hundred milliseconds.
3. **An open streaming action model.** A small omni model fine-tuned to read a few frames per second plus audio and emit ODL. The audit log already records what such training needs. Collection would be strictly opt-in. This is a research track ([../plan/01-roadmap.md](../plan/01-roadmap.md#research-track)), not a dependency.
