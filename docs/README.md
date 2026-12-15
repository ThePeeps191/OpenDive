# OpenDive documentation

Research snapshot and design spec for OpenDive, an open-source real-time computer-use agent: you talk or type, it operates your computer while you watch.

**Status:** design phase. No code yet. Everything here is a plan to be tested, and each performance number is a target until `opendive bench` measures it.

**Research snapshot date:** 2026-12-15, one day after Skydive launched. Model names, prices and terms in `research/` go stale quickly. Re-check them before relying on them.

**How this was produced:** a research pass, a first draft, then four independent reviews (facts, safety, architecture and speed, product and buildability) and a full revision. The decision log marks what the reviews overturned.

## Reading order

| If you want | Read |
|---|---|
| The whole plan in five minutes | [00-summary.md](00-summary.md) |
| What the product is and its goals | [spec/01-product.md](spec/01-product.md) |
| What Skydive is and how it works | [research/01-skydive.md](research/01-skydive.md) |
| Which models and APIs exist today | [research/02-model-landscape.md](research/02-model-landscape.md) |
| What other open-source projects do | [research/03-open-source-landscape.md](research/03-open-source-landscape.md) |
| Whether ChatGPT or Claude subscriptions can be used | [research/04-subscriptions-and-terms.md](research/04-subscriptions-and-terms.md) |
| How it gets fast, and how that is measured | [spec/05-agent-loop.md](spec/05-agent-loop.md), then [spec/10-performance.md](spec/10-performance.md) |
| How it stays safe | [spec/09-safety-privacy.md](spec/09-safety-privacy.md) |
| The architecture and the tech stack | [spec/02-architecture.md](spec/02-architecture.md), [spec/15-tech-stack.md](spec/15-tech-stack.md) |
| Exact formats: prompt, grammar, files, IPC | [spec/04-action-language.md](spec/04-action-language.md), [spec/16-reference.md](spec/16-reference.md) |
| What to build first | [plan/01-roadmap.md](plan/01-roadmap.md) |
| What you still have to decide | [plan/03-open-questions.md](plan/03-open-questions.md) |

## Contents

### Research
- [research/01-skydive.md](research/01-skydive.md): Skydive's product, speed claims, architecture, safety stack and limits, with an evidence level on every claim.
- [research/02-model-landscape.md](research/02-model-landscape.md): realtime APIs, computer-use models, open weights, decision models, speech, inference speed.
- [research/03-open-source-landscape.md](research/03-open-source-landscape.md): Skydive clones, reusable building blocks, and build-or-fork.
- [research/04-subscriptions-and-terms.md](research/04-subscriptions-and-terms.md): what the vendors' terms allow for running on a ChatGPT or Claude plan.
- [research/sources.md](research/sources.md): every source, with a reliability note.

### Spec
- [spec/01-product.md](spec/01-product.md): goals, non-goals, principles, modes, feature matrix, releases.
- [spec/02-architecture.md](spec/02-architecture.md): processes, crates, threads, states, data flow, storage, failure handling.
- [spec/03-perception.md](spec/03-perception.md): capture, change detection, readiness, the accessibility index, what the model is sent.
- [spec/04-action-language.md](spec/04-action-language.md): ODL, its grammar, and how the executor runs it.
- [spec/05-agent-loop.md](spec/05-agent-loop.md): the four tiers, chunks, speculation, context, steering, recovery.
- [spec/06-providers.md](spec/06-providers.md): roles, adapters, the model registry, profiles and presets, agent CLIs, plan sign-in.
- [spec/07-voice.md](spec/07-voice.md): input modes, the local speech path, live sessions.
- [spec/08-overlay-ux.md](spec/08-overlay-ux.md): overlay, confirmations, Assist and Show modes, controls, settings.
- [spec/09-safety-privacy.md](spec/09-safety-privacy.md): threat model, the gate, policy, confirmations, stopping, local interfaces, privacy, and what remains unprotected.
- [spec/10-performance.md](spec/10-performance.md): metrics, clocks, the latency budget, the speed playbook, presets, the benchmark, targets.
- [spec/11-platforms.md](spec/11-platforms.md): macOS, Windows and Linux APIs, permissions, packaging.
- [spec/12-extensibility.md](spec/12-extensibility.md): CLI, MCP server, tools, skills, hooks.
- [spec/13-testing.md](spec/13-testing.md): fixtures, what each area must prove, the red-team suite, conformance.
- [spec/14-setup-onboarding.md](spec/14-setup-onboarding.md): install, first run, permissions, defaults, failure handling.
- [spec/15-tech-stack.md](spec/15-tech-stack.md): the choice for each layer, with reasons and fallbacks.
- [spec/16-reference.md](spec/16-reference.md): normative formats: prompt, observation, roles and keys, readiness algorithm, direct grammar, config and policy files, records, fixture tasks, IPC, trait sketches.
- [spec/17-browser-bridge.md](spec/17-browser-bridge.md): the optional browser extension.

### Plan
- [plan/01-roadmap.md](plan/01-roadmap.md): week-1 spikes and milestones M0 to M6, with exit criteria.
- [plan/02-decisions.md](plan/02-decisions.md): the decision log, with alternatives and what review changed.
- [plan/03-open-questions.md](plan/03-open-questions.md): owner decisions, technical unknowns, the risk register.

## Evidence levels

Research claims carry one of these tags.

| Tag | Meaning |
|---|---|
| **[OpenAI]** | Stated by OpenAI in its own launch post or system card |
| **[Vendor]** | Stated by another vendor about its own product, or by OpenAI about a product other than Skydive |
| **[Paper]** | From a research paper or its benchmark leaderboard |
| **[Press]** | Reported by press or newsletters, usually from vendor briefings |
| **[3P]** | Third-party analysis, measurement or project description, not independently verified |
| **[Inferred]** | Our own inference from the evidence. Treat as a hypothesis |

## Glossary

| Term | Meaning |
|---|---|
| Actor | The fast model that turns the screen and the request into ODL. The **text actor** sees only the index. The **vision actor** also sees an image |
| Armed | OpenDive is on: capturing the operated app, listening for the talk key, connections warm. Disarmed means none of that |
| Assist, Drive | Control modes. Assist previews a model-written chunk before running it. Drive runs it without a preview. Both still stop for confirmations |
| Audit log | The user's local, encrypted record of what the agent did |
| Baseline | A guard's reference point: the screen as it was just before the action |
| Chunk | The lines of one model response, executed in order |
| Commit input | Enter and similar keys, judged by where focus is. In a chat box it is a send |
| Coverage | How much of a window the accessibility tree describes |
| Decider | A decision model that answers typed questions with probabilities |
| Direct command | A request handled by local rules with no model call |
| Epoch | A counter bumped on stop. Work tagged with an old value is discarded |
| Gate | The single safety check every line passes at dispatch |
| Guard | A local check, an `expect` line, that must pass before a chunk continues |
| Index | The compact list of interactive elements in the focused window |
| Keyframe | An image of the operated window sent to the model |
| Live session | A duplex audio connection to a realtime model |
| Observation | What a model is shown at one step: index or diff, and sometimes an image |
| ODL | OpenDive Lines, the one-command-per-line action language |
| Origin | Where a request came from: the user, an external client, or content read from the screen |
| Planner | A slower reasoning model that decomposes and repairs tasks |
| Preset | How much OpenDive spends on speculation: economy, balanced or fastest |
| Profile | Who powers OpenDive: which provider fills each role |
| Reaction time | Time from a change appearing on screen to the input event that responds to it |
| Readiness | The moment the screen can be acted on again after an action |
| Reference machine | The machine benchmark budgets refer to. Named in every report |
| Reflex | Local logic that acts with no model call |
| Scope | A time-limited permission the user grants for one kind of action to named destinations |
| Session | From arming to disarming |
| Sink | An action that sends, destroys, spends, executes or changes access |
| Task | One request and everything done to fulfil it |
| Timing trace | The content-free record of clocks, safe to share |
