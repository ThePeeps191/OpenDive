# Decision log

Each entry: the decision, why, what else was considered, and what would make us revisit it. After the first commit, add a new entry when a decision changes and leave the old one in place, marked superseded.

| ID | Decision | Status |
|---|---|---|
| D1 | Rust core | Proposed |
| D2 | Native overlay. A web view only for the settings window | Proposed. Changed in review |
| D3 | One app process holds permissions. CLI, MCP and the browser bridge forward to it | Proposed |
| D4 | ODL: a plain-text, line-based action language | Proposed |
| D5 | Hybrid perception, index-first | Proposed |
| D6 | Four tiers, with decision models as tier 1 | Proposed |
| D7 | Chunks whose targets wait, as the main throughput mechanism | Proposed. Changed in review |
| D8 | Local voice cascade and hold-to-talk as defaults | Proposed |
| D9 | Subscriptions only through official surfaces. Claude Code route experimental and off | Proposed. Changed in review |
| D10 | Models as data: registry, profiles, presets, auto-tune | Proposed |
| D11 | macOS for 1.0, Windows as 1.1, Linux best effort | Proposed. Changed in review |
| D12 | One gate, at dispatch, for every producer. Rules first. Models can only add holds | Proposed. Changed in review |
| D13 | Bundle a runtime, never weights | Proposed |
| D14 | Measure first: week-1 spikes, then a benchmark with a same-model baseline | Proposed |
| D15 | Public interfaces only | Proposed |
| D16 | Captions by default, speech off | Proposed |
| D17 | The real pointer does not animate | Proposed |
| D18 | Keep Apache-2.0. Permissive dependencies only | Proposed |
| D19 | Build new, not a fork | Proposed |
| D20 | Assist is the default until a model passes the red-team suite | Proposed |
| D21 | Two record stores: an encrypted audit log and a content-free timing trace | Proposed |
| D22 | Capture only the windows of the app being operated, by default | Proposed |
| D23 | The first release is at M1, with thin voice | Proposed |

"Proposed" means decided in this spec and not yet confirmed by the owner or by a spike. "Changed in review" means the first draft said something else and the review pass overturned it. The entry says what and why.

---

## D1: Rust core

**Why.** The latency path needs no garbage-collector pauses, zero-copy frames, real thread priorities, one permission-holding binary and three operating systems. The type system can also enforce that only gated lines reach the executor. See [../spec/15-tech-stack.md](../spec/15-tech-stack.md#2-why-rust-for-the-core).

**Alternatives.** Swift (macOS only, and the fastest route to a macOS-only product). TypeScript on Electron (fast start, heavy, native add-ons needed anyway). Python (packaging and latency). C++ (works, more hazards).

**Cost.** Slower first weeks than a scripting-language prototype. The macOS crate is mostly calls into Objective-C frameworks through bindings, which is slower to write than Swift.

**Revisit if.** The owner is not comfortable maintaining Rust even with coding agents, or wants macOS only for the foreseeable future. Then: a Swift app with the same module boundaries, keeping ODL, the gate design and these documents. Decide before M0, because this is the most expensive decision to change later.

## D2: Native overlay

**Decision.** The overlay, the control strip and the command bar are native panels per platform. Tauri provides the bundle, tray, updater and the settings window.

**First draft said.** A transparent web view per display for the overlay.

**Why it changed.** A full-screen transparent web view costs compositing time on every frame, cannot be made click-through per region reliably, and behaves differently over full-screen apps. Confirmations need to accept clicks while the rest of the overlay ignores the mouse, which is simple with separate native panels and awkward in one web view. A web engine beside every action highlight is also the wrong thing to have in the stop path's neighbourhood.

**Cost.** One overlay implementation per platform, and less convenient rich text.

**Revisit if.** Spike S5 shows a native panel cannot float above full-screen apps on a platform.

## D3: One app process holds permissions

**Why.** The OS ties capture and control permissions to a signed app. A helper started from a terminal is attributed to the terminal. One process also removes a hop from the latency path.

**Addition from review.** A guardian helper in the same bundle watches the core and releases all inputs if it dies. Children are started without the app's permissions.

**Alternatives.** A separate privileged daemon with a UI client. More isolation, more latency, harder permissions.

**Revisit if.** Crash isolation becomes a real problem. Then move the settings window to its own process and keep core plus permissions together.

## D4: ODL

**Why.** Output tokens are latency. A line is executable the moment it ends. Any model can write text. Verbs make policy checks cheap. Waiting targets and guards belong in the language. See [../spec/04-action-language.md](../spec/04-action-language.md#1-why-a-custom-language).

**Alternatives.** Each provider's native computer-use tool (kept as an adapter path, translated to ODL). JSON function calls (verbose, awkward to stream). Generated scripts in a general language (powerful, slow to produce, hard to gate).

**Risk.** Models are trained on their native tools and may be less accurate in a custom format.

**Revisit if.** Spike S2 shows plain ODL costs accuracy for a model. The registry allows `native_tool` per model, so the answer can differ by model.

## D5: Hybrid perception, index-first

**Why.** The accessibility tree gives exact targets as cheap text. Pixels cover what it misses. Text-first cuts input tokens and upload, and it is the only way local models get fast.

**Alternatives.** Pixels only (simple, universal, more tokens, pointing errors). Tree only (fails on canvases, games and poorly labelled apps).

**Risk.** Tree reads are slow on some apps. References add state, and stale references are a safety problem, which is why identity is checked at dispatch.

**Revisit if.** Spike S4 shows refreshes cannot be kept within budget on common apps. Then pixels become the default for those apps, and the browser bridge moves earlier.

## D6: Four tiers

**Why.** No public model matches Skydive's single streaming model. Splitting the work lets most moments skip the slow parts. See [../spec/05-agent-loop.md](../spec/05-agent-loop.md#1-four-tiers).

**Alternatives.** One model for everything (simple, pays full latency every time). Planner plus a pointing model only (no fast paths).

**Risk.** More moving parts, more thresholds to tune, more ways to route wrongly. Decision models are new, and their calibration is unpublished.

**Revisit if.** A provider ships a streaming action model. Then tiers 1 to 3 can collapse for that provider while tier 0 stays.

## D7: Chunks whose targets wait

**Decision.** One model response drives many actions. A line that names an element waits for that element to be usable, so a response can cross screen changes.

**First draft said.** Chunks with explicit `expect` guards between steps, and a fixed quiet period after each action.

**Why it changed.** Review showed the fixed quiet period put a floor of about a quarter of a second under every action, and that models write vacuous guards. Waiting on the next line's own target is faster, needs nothing from the model, and is how browser automation tools already work.

**Risk.** Models may not write far enough ahead.

**Revisit if.** Spike S3 shows chunk failure rates that erase the gain. Then cap chunks at two or three lines and lean on tiers 0 and 1.

## D8: Local voice cascade, hold-to-talk

**Why.** Works with every model, keeps audio local, and gives a zero-delay end-of-turn signal. Hold-to-talk also removes most audio attack surface. See [../spec/07-voice.md](../spec/07-voice.md#2-two-paths).

**Alternatives.** Live sessions as the default (conversational, audio leaves the machine, ties voice to two providers). Open microphone as the default (hands-free, bystander and playback risks).

**Revisit if.** The benchmark shows a live session clearly faster and users prefer it.

## D9: Subscriptions only through official surfaces

**Decision.** The ChatGPT plan route uses OpenAI's official sign-in for apps, in preview, with no background spend before consent. The Claude Code route is specified as experimental and off by default.

**First draft said.** Both routes as ordinary profiles, with "use your Claude plan" offered in onboarding.

**Why it changed.** The fact-check found that Anthropic's published terms bar third-party products from routing requests through plan credentials, while allowing a user to sign in to the unmodified binary themselves, and that the question of an app launching the user's own Claude Code is unanswered in writing. Offering it as a headline feature would put users' accounts at risk on an unclear reading. See [../research/04-subscriptions-and-terms.md](../research/04-subscriptions-and-terms.md#4-claude-plans).

**Alternatives.** Reusing an official client's credentials against private endpoints. Rejected outright.

**Revisit if.** Anthropic answers in writing. A yes promotes the route. A no removes it.

## D10: Models as data

**Why.** Model names in these documents will be stale within months. A registry, profiles, presets and auto-tune keep the code stable and the defaults honest.

**Alternatives.** Hard-coded model lists (simpler, wrong quickly). A live catalogue fetched from a server (needs a server, raises privacy questions).

## D11: Platform order

**Decision.** 1.0 ships on macOS. Windows is 1.1. Linux is best effort after that.

**First draft said.** Windows inside the 1.0 milestone.

**Why it changed.** The buildability review judged a second platform crate, overlay, installer and test matrix too much for one maintainer before 1.0, and a strong single-platform release more valuable than a thin two-platform one.

**Revisit if.** The owner develops on Windows, or contributors arrive who will own that crate.

## D12: One gate, at dispatch

**Decision.** Every line from every producer goes through one `submit` call. The gate classifies the line against live state at the moment of dispatch. Deterministic rules decide first. A model-based decider can add a hold and can never remove one. The executor accepts only a type the gate constructs.

**First draft said.** A synchronous gate with rules first, checked when a line is parsed, with direct commands and shortcut replay going to the executor on their own paths.

**Why it changed.** The safety review found three ways around it: producers that bypassed the gate, verdicts computed before the screen had changed, and Enter in a chat box being treated as a harmless key. See [../spec/09-safety-privacy.md](../spec/09-safety-privacy.md#4-one-door-to-the-executor).

**Alternatives.** Model review of every action (slow). Asynchronous review (can act before the verdict).

## D13: Bundle a runtime, never weights

**Why.** Model licences vary and files are large. A bundled runtime still allows a one-click local profile.

## D14: Measure first

**Why.** Speed is the first priority, and unmeasured speed work is guesswork. Week-1 spikes test the assumptions the targets rest on before any product code. The benchmark's baseline suite gives a fair same-model comparison.

## D15: Public interfaces only

**Why.** Building on another product's private protocol would be fragile and a terms risk. Third-party notes on Skydive's internals are background reading only.

## D16: Captions by default

**Why.** Speech output slows the loop and needs echo handling. Skydive itself answers mostly on screen.

**Revisit if.** Accessibility testing shows spoken replies should be on by default for some users. They are offered as a first-run choice.

## D17: The real pointer does not animate

**Why.** Animating the real pointer delays every click. Animating the overlay cursor afterwards keeps the action legible at no cost.

**Detail from review.** A click still posts one pointer-move event to the target first, because some apps ignore a press that arrives with no preceding move. Hover-dependent controls get a short dwell.

## D18: Licence

**Why.** The repository is already Apache-2.0, which is permissive and includes a patent grant. Keeping shipped dependencies permissive keeps the project easy to adopt.

## D19: Build new

**Why.** At least ten open-source alternatives already exist, most built quickly. None reports a single gate for all actions, waiting targets, or a reproducible benchmark, and those are what OpenDive is for. Retrofitting them into another project's architecture is harder than building around them. Good ideas from those projects are credited and reused as ideas. See [../research/03-open-source-landscape.md](../research/03-open-source-landscape.md#5-build-new-or-fork).

**Alternatives.** Fork the most complete clone for a faster demo. Contribute to one instead of starting another.

**Revisit if.** One of them adopts a comparable gate and benchmark. Then contributing there may serve users better than competing.

## D20: Assist until proven

**Why.** A gate tested only against a scripted adversary has not met a real hijacked model. Until the real-model red-team suite has passed for the model in use, model-written chunks are previewed and approved. Direct commands are unaffected, so the product still feels instant for everyday basics.

**Cost.** The first releases demo less impressively than a clone that runs unsupervised.

**Revisit if.** The owner prefers Drive by default from 0.1. That is one setting. It is also the decision most likely to produce the project's first incident.

## D21: Two record stores

**Why.** The user needs a full account of what the agent did, including what it typed. A bug report needs timings with no content. One store cannot be both. The audit log is encrypted, local and never exported. The timing trace has no content and is safe to share.

## D22: Capture the operated app only

**Why.** Sending the whole display sends every other open window to a provider. Scoping capture to the app being operated is the largest privacy gain available, and it also means smaller images.

**Cost.** Tasks that span apps need the scope to follow the task, and a drag between apps needs a whole-display view with an indicator.

## D23: First release at M1

**Why.** In a crowded field, a first release that is late and polished loses to several that are early. M1 is the first point where the product does something real and safely. Thin voice through the platform recognizer keeps the product's identity without waiting for the full voice work.

**Revisit if.** M1's measured numbers are poor enough that publishing them would hurt more than help. Then hold the release until the M3 speed pass.
