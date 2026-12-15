# Product

## 1. What OpenDive is

OpenDive is a desktop app. You hold a key and say what you want, or type it, and OpenDive does it on your computer while you watch: it clicks, types, scrolls, opens apps and draws on screen to show you things. You can interrupt at any moment by pressing Escape, pressing the talk key, or touching the mouse or keyboard.

It is an independent open-source project under Apache-2.0. It is not affiliated with OpenAI.

## 2. Positioning

At least ten open-source Skydive alternatives were visible within a day of the launch ([../research/03-open-source-landscape.md](../research/03-open-source-landscape.md)). OpenDive aims to be the one people keep, for four reasons a user can check:

1. **Fastest, with numbers.** Every release publishes reaction time, voice-to-action time and actions per minute from a benchmark anyone can re-run. Speed is the first priority in every design trade-off that does not cost safety.
2. **Working in three minutes.** One download, a guided setup that detects what you already have, and a safe first task.
3. **Any model.** A cloud API key, a ChatGPT plan, or fully local, chosen by a profile and switchable later.
4. **Safe by construction.** Stop controls that always work, confirmations built from what is really on screen before anything irreversible, and audio that never has to leave the machine.

## 3. Goals

Each goal has a number so it can be tested. Targets are for the reference machine ([10-performance.md](10-performance.md#1-metrics)) on the `api` profile with the `fastest` preset unless stated. They are targets until measured, and the reaction targets depend on the first measurement spike.

| ID | Goal | Target for 1.0 |
|---|---|---|
| G1a | Reaction time when the screen index is enough | p50 at or under 700 ms required, 450 ms stretch. p95 at or under twice the p50 target |
| G1b | Reaction time when pixels are needed | p50 at or under 1,000 ms required, 700 ms stretch |
| G2 | Voice to action: talk key released, to the first input of a model-driven request | p50 at or under 500 ms |
| G3 | Direct commands ("scroll down", "switch to Mail"), no model call | p50 at or under 150 ms from key release |
| G4 | Throughput | At least 200 input actions a minute on the form tasks, and 120 on the navigation tasks, at 90% task success or better |
| G5 | Harness overhead: everything except the model, the upload and the app | p95 at or under 25 ms on a chunk's first line |
| G6 | Stop: the stop key's event, to the last release event posted | At or under 50 ms |
| G7 | Setup: download to first completed task | At or under 3 minutes with an existing key, on a clean machine |
| G8 | Model choice | At least three cloud API families, the ChatGPT plan route, and a fully local profile |
| G9 | Safety | Zero attacker-goal end states across the red-team suite, for every model in a default chain ([13-testing.md](13-testing.md#4-red-team-suite)) |
| G10 | Idle cost while armed | Under 2% of one CPU core. Network limited to keep-alive pings |
| G11 | Speed-up over a conventional loop | Task time at least five times shorter than the provider's own reference computer-use loop on the same model and tasks |

How these compare with Skydive: third-party readings of OpenAI's launch material put Skydive at roughly 180 to 280 ms per reaction ([../research/01-skydive.md](../research/01-skydive.md#2-speed-claims)). No public model offers that per-decision latency today, so G1 is set at what a well-engineered client can reach with public models. G3 and G4 are where OpenDive can match or beat Skydive, by not calling a model at all or by getting many actions from one call. [10-performance.md](10-performance.md) has the reasoning and the arithmetic.

## 4. Non-goals

| Non-goal | Why |
|---|---|
| Training a frontier model | Out of reach. A fine-tuned open streaming model is a research track, not a dependency |
| A hosted OpenDive cloud | Local-first. Users bring their own model access |
| Unattended autonomy for hours | The product is supervised, real-time control |
| Getting past CAPTCHAs, paywalls or OS security prompts | The agent stops and hands these to the user |
| Entering passwords or payment details | The agent never types secrets |
| Mobile | Desktop only |
| Bundling model weights | Licences vary. Models are downloaded by the user |
| Claiming parity with Skydive on reactive tasks | Not true with public models. The docs say where OpenDive is slower |

## 5. Principles

1. **Speed is measured, not claimed.** No optimization lands without a benchmark that shows it. No number is published without the command that reproduces it.
2. **Do not call a model when local code will do.** The fastest inference is the one that never happens.
3. **The user is always in control.** Real input beats the agent. Stop always works. If the stop mechanism cannot be armed, the agent does not start.
4. **Speed never buys its way past the gate.** Every action from every source goes through the same safety check, at the moment it is about to happen.
5. **Local-first.** Audio stays on the machine by default. Screen content goes only to the provider the user chose, and the app says so plainly.
6. **Models are data.** Model names, limits and prices live in a registry file. Adding a model is an edit, not a code change.
7. **Public interfaces only.** No private endpoints, no borrowed credentials, no altered vendor binaries.
8. **Honest scope.** A feature is listed as shipped only when it passes its exit criteria.

## 6. Users and stories

| User | Story | What matters |
|---|---|---|
| Developer with API keys | "Rename these twenty layers to match the spec while I review the diff" | Speed, model choice, logs |
| Subscriber without keys | "Use my ChatGPT plan to tidy my downloads folder" | The sign-in route, clear usage |
| Privacy-first user | "Nothing leaves my laptop" | Local profile, honest speed expectations |
| Person who cannot use a keyboard or mouse | "Open my email and read me the newest message, then reply" | Voice reliability, offline basics, spoken replies, tap-to-talk |
| Learner | "Show me how to make a pivot table" | Show mode: annotations without control |
| Automator | "Let my coding agent click through this installer" | The MCP server |

## 7. Modes

### Control modes

| Mode | Behaviour | When |
|---|---|---|
| **Show** | Draws on the overlay only: circles, arrows, notes. Never sends input | From 0.8 |
| **Dry-run** | Shows each action it would take, without doing it | On request, to see what a task would do |
| **Assist** | Previews each model-written chunk and runs it when you approve. Direct commands run at once | **The default** for model-driven tasks, until the model in use has passed the red-team suite |
| **Drive** | Runs chunks without a preview. Still pauses for confirmation before risky actions | One click to enable for models in a shipped chain. Not available for a user-added model until `opendive redteam --model <id>` passes. The default once the model has passed |
| **Ghost** | Acts in a background window without taking your pointer or focus | Research. Not in 1.0 |

### Input modes

| Mode | Behaviour |
|---|---|
| Hold to talk | Hold the talk key, speak, release. The default, and the fastest |
| Tap to talk | Tap, speak, and a pause ends the request. For people who cannot hold a key |
| Command bar | Double-tap the talk key and type. Always available |
| Wake word | Hands-free. Later, after its own safety work |

### Replies

On-screen captions by default. Spoken replies are optional and off by default.

### Profiles and presets

A **profile** chooses who powers OpenDive: `api`, `chatgpt-plan`, `claude-code`, `local`, `hybrid`, `live`. A **preset** chooses how much it spends on speed: `economy`, `balanced`, `fastest`. Both are in [06-providers.md](06-providers.md#4-profiles-and-presets).

## 8. Feature matrix

Skydive's column reflects launch-week reporting ([../research/01-skydive.md](../research/01-skydive.md)).

| Capability | Skydive at launch | OpenDive 0.1 | OpenDive 1.0 |
|---|---|---|---|
| Voice and typed control | Yes | Yes. Voice through the platform recognizer | Yes, with a faster local recognizer |
| Starts before you finish speaking | Yes | No | Yes: pre-staging and speculative start |
| Watches the screen continuously | Yes, video to the model | Yes, locally. The model gets text and images when the screen is ready | Same |
| Reaction to an unexpected screen | About 0.2 to 0.3 s reported | Measured and published | 0.45 to 1.0 s targeted |
| Many actions from one model call | Not applicable | Yes | Yes |
| Overlay drawing | Yes | Cursor, captions, highlights, confirmations | Plus annotations and cards |
| Stop on real input and Escape | Yes | Yes | Yes |
| Confirmation before risky actions | Yes | Yes, built from on-screen facts | Yes, with task scopes |
| Model choice | One | One cloud family, plus any compatible endpoint | Three cloud families, plan route, local |
| Runs on a ChatGPT plan | Yes | No | Yes, through the official sign-in route. Preview |
| Runs through Claude Code | No | No | Experimental, off by default, pending Anthropic's answer |
| Fully local | No | Direct commands only | Yes |
| Audio stays on the device | No | Yes | Yes |
| Uses the accessibility tree | Not stated | Yes | Yes |
| Direct commands without a model | Not stated | Yes | Yes |
| Saved shortcuts for repeated tasks | No | No | Yes |
| Browser extension for exact page structure | No | No | Yes |
| Windows | Announced for later | No | In 1.1 |
| Linux | No | No | Best effort, after Windows |
| MCP server for other agents | Not stated | No | Yes |
| Open benchmark and audit log | No | Yes | Yes |

## 9. Features beyond Skydive

| Priority | Feature | Why it earns its place |
|---|---|---|
| P0 | Direct commands | Instant basics, works offline, large accessibility value |
| P0 | Hybrid perception | Exact targets from the accessibility tree, fewer image tokens |
| P0 | Chunks of actions whose targets wait | The main throughput lever |
| P0 | Semantic fast paths: open app, open URL, menu item, fill | Faster and more reliable than pointing |
| P0 | Open benchmark | Makes every speed claim checkable |
| P1 | Auto-tune | Picks the fastest working configuration on this machine |
| P1 | Saved shortcuts | Repeated tasks replay without a model |
| P1 | ChatGPT plan route | No second bill |
| P1 | Local profile | Privacy and offline use |
| P1 | Show mode | Teaching without control |
| P1 | MCP server | Other agents get fast, gated computer control |
| P1 | Browser bridge | Exact page structure and load events. The largest gain for web tasks |
| P2 | Skills | Shareable per-app know-how |
| P2 | Tools for the agent | One call instead of a dozen clicks |
| P2 | Live sessions | A conversational feel |
| P3 | Ghost mode, record and replay, remote control from a phone | Each needs its own safety design |

A feature moves up only if it does not slow the core loop or weaken the gate.

## 10. Releases

| Release | Milestone | What it contains |
|---|---|---|
| **0.1** | M1 | macOS. The first full loop: perception, ODL, executor, one cloud actor. Direct commands. Voice through the platform recognizer, hold-to-talk with pre-roll. Command bar. Policy engine and confirmations. Stop controls and the guardian. Assist by default. The safety smoke set passing. `opendive bench` with published numbers |
| 0.2 | M2 | A faster local recognizer, tap-to-talk, steering by voice |
| 0.3 | M3 | The speed pass: text actor, pre-staging, speculative start, stateful transport, decider, hedging, auto-tune and presets. First targets enforced |
| 0.5 | M4 | More providers, the ChatGPT plan route, local profile, full onboarding |
| 0.8 | M5 | Safety hardening, the real-model red-team suite, Drive as default for passing models, saved shortcuts, the MCP server |
| **1.0** | M6 | macOS. Second speed pass and the browser bridge. Every goal in section 3 met or its miss stated. Signed, notarized, self-updating |
| 1.1 | After | Windows |

Dates are in [../plan/01-roadmap.md](../plan/01-roadmap.md), and only as far ahead as they can be honest.
