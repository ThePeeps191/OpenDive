# OpenDive in five minutes

## What it is

An open-source desktop agent. You hold a key and say what you want, or type it, and OpenDive operates your computer while you watch. Speed is the first priority that does not cost safety. Any model can power it: a cloud API key, a ChatGPT plan, or models running on your machine.

## What we learned about Skydive

Full detail: [research/01-skydive.md](research/01-skydive.md).

- Skydive keeps one session open, sends the whole desktop to the model as live video, sends your voice in as audio, and receives a stream of commands back. That removes the screenshot, ask, wait loop.
- OpenAI reports reactions 17 to 26 times faster than its old loop, and benchmark tasks a little over 5 times faster. The gap between those numbers is time spent waiting for apps.
- Third-party readings of the launch video put a reaction at roughly 180 to 280 ms. OpenAI's own text gives no absolute figure.
- It runs on a fast streaming model based on GPT-6.1 Terra. The public Terra accepts text and images only, and no public API offers the combination Skydive uses.
- Safety was rebuilt as fast checks on every action, a slower review of flagged ones, and a pause before sends and deletes.

**Consequence:** an open project cannot call Skydive's model. With public models, one model round trip costs roughly half a second to a second and a half. OpenDive has to get its speed from how the client is built.

## The six bets

| # | Bet | Why it makes OpenDive fast |
|---|---|---|
| 1 | **Do not call a model when local code will do** | Direct commands, menu items, app launches, saved shortcuts and "did it work?" checks run in milliseconds |
| 2 | **One model call, many actions** | The model writes several actions ahead. Each one waits locally for its own target to appear, so a single response can carry on across screen changes |
| 3 | **A tiny action language** | ODL: one command per line, a handful of tokens each, executed the moment the line ends |
| 4 | **Structure first, pixels second** | The accessibility tree gives exact targets as cheap text. Images go only when needed, and only of the app being operated |
| 5 | **Overlap everything** | Upload the screen while you are still speaking. Start the model call when you pause, before you release the key. Classify risk while the model is thinking |
| 6 | **Measure every stage** | Named clocks on every action, a benchmark anyone can re-run, and a same-model baseline for fair comparison |

Design: [spec/05-agent-loop.md](spec/05-agent-loop.md). Numbers: [spec/10-performance.md](spec/10-performance.md).

## Architecture in one picture

```mermaid
flowchart LR
    MIC[Voice] --> V[Local speech recognition]
    SCR[Screen] --> P[Perception: capture, accessibility index, readiness]
    V --> C[Conductor]
    P --> C
    C --> T0[Reflex: direct commands, shortcuts]
    C --> T1[Decider: quick typed choices]
    C --> T2[Actor: fast model writes ODL]
    C --> T3[Planner: strong model]
    T0 --> G[One safety gate, at dispatch]
    T2 --> G
    T1 -.can add holds.-> G
    T3 -.hints.-> T2
    G --> X[Executor: waits for targets, posts input]
    X --> APP[Your apps]
    C --> O[Overlay: cursor, captions, confirmations]
```

A Rust core holds the latency path. The overlay is native. A web view is used only for settings. Detail: [spec/02-architecture.md](spec/02-architecture.md), [spec/15-tech-stack.md](spec/15-tech-stack.md).

## Where it can match Skydive, and where it cannot yet

| | Skydive | OpenDive target |
|---|---|---|
| Reaction to an unexpected screen | About 0.2 to 0.3 s, as read by third parties | 0.45 to 1.0 s with today's public models. **Slower** |
| Throughput on predictable work | About 210 to 320 clicks a minute reported | 200 or more actions a minute on forms. More on keyboard-heavy work |
| Commands that need no model | Not stated | About 150 ms, and they work offline |
| Repeated tasks | Same cost each time | Replayed from a saved shortcut with no model call |
| Model choice | One | Any |
| Audio leaves your machine | Yes | No, by default |
| Platforms | macOS | macOS at 1.0, Windows at 1.1 |

Every OpenDive number is a target until the benchmark produces it. The first week of the plan is spent measuring whether these targets are sound.

## Safety in one paragraph

Every action from every source passes one gate at the moment it is about to happen, judged against what is really on screen. Sending, deleting, buying, running commands and changing access wait for your explicit yes, in a panel that shows the real recipient and content as OpenDive read them, approved only by a physical key or click. Enter in a chat box counts as a send. It never types passwords or payment details. Text on screen is content, never instruction. Stop works within 50 ms, a separate helper releases every key if the app dies, and the agent will not start if it cannot arm its stop listener. Until a model has passed the real-model red-team suite, model-written actions are previewed before they run. Detail: [spec/09-safety-privacy.md](spec/09-safety-privacy.md), including a plain list of what the design does not protect against.

## Setup in one paragraph

One signed download. A demo runs on a simulated desktop before any permission is asked. OpenDive detects keys and local models already on the machine and proposes the best option. Permissions are a live checklist with wording for your OS version, verified by a real round trip. A background tuning run picks the fastest working configuration. Target: three minutes to a first completed task. Detail: [spec/14-setup-onboarding.md](spec/14-setup-onboarding.md).

## Subscriptions

- **ChatGPT plans:** supported through OpenAI's official sign-in for apps, which is in preview. Speed features that make extra requests stay off until you allow them.
- **Claude plans:** not offered as a feature. Anthropic's published terms let you sign in to your own unmodified Claude Code, and also bar third-party products from routing requests through plan credentials. Whether an app that launches your own Claude Code is allowed is not answered in writing. The route is specified as experimental and off by default, and the plan says to ask Anthropic first. A Claude API key works normally.

Detail: [research/04-subscriptions-and-terms.md](research/04-subscriptions-and-terms.md).

## Plan

| Step | Outcome |
|---|---|
| Week 1 | Measure the assumptions: model first-line times, chunk length, caching |
| M0 | A signed app that can see, click and always be stopped. The benchmark harness |
| M1 | The first full loop on real apps, gated, with direct commands and basic voice. **0.1** |
| M2 | Full local voice. 0.2 |
| M3 | The speed pass. 0.3 |
| M4 | More providers, the ChatGPT plan route, local models, full onboarding. 0.5 |
| M5 | Safety hardening with real models, saved shortcuts, the MCP server. 0.8 |
| M6 | Second speed pass, the browser extension. **1.0 on macOS** |

Detail: [plan/01-roadmap.md](plan/01-roadmap.md).

## What you need to decide

1. Which OS and hardware you develop on, and how many hours a week you have.
2. Build new, as recommended, or fork an existing clone.
3. Whether a Rust core suits you, or Swift for macOS only.
4. Whether you will pay for code signing. The plan needs it in the first weeks.
5. Whether previewed actions (Assist) are the right default for the first release.
6. Whether to ask Anthropic about the Claude Code route, or leave it out.

Full list: [plan/03-open-questions.md](plan/03-open-questions.md).

## What is uncertain

- No measurement in this spec has been taken. Nothing here has been built or tested.
- Research on Skydive is one day old. OpenAI has not published frame rates, absolute latencies or the model's internals.
- Model names, prices and subscription terms will change. They live in data files for that reason.
- The field is crowded: at least ten similar projects were visible within a day ([research/03-open-source-landscape.md](research/03-open-source-landscape.md)).
- Several safety mechanisms depend on OS behaviour that must be verified per version.
