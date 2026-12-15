# Open questions and risks

Three lists: decisions only the owner can make, technical unknowns to settle by experiment, and the risk register.

## 1. Owner decisions

Each has a default the spec assumes. Changing one is cheap now and expensive later. The first six matter most.

| # | Question | Assumed default | What changes if not |
|---|---|---|---|
| O1 | Which OS and hardware do you develop on? | A recent Apple Silicon Mac | The first platform crate targets your OS instead, and "reference machine" means yours. The rest of the spec is unchanged |
| O2 | How many hours a week can you give this, and is there a date you want 0.1 by? | Full time, no fixed date | The estimates in the roadmap scale directly. At ten hours a week, 0.1 is most of a year away, and the cut list should be applied now |
| O3 | Build new, or fork one of the existing clones? | **Build new.** None of the existing projects has the gate, the chunk design or the benchmark, and those are the product ([../research/03-open-source-landscape.md](../research/03-open-source-landscape.md#5-build-new-or-fork)) | A fork gets a demo sooner and inherits another project's architecture |
| O4 | Are you comfortable owning a Rust codebase, with coding agents doing much of the writing? | Yes | Swift for a macOS-only product is the faster alternative ([02-decisions.md](02-decisions.md#d1-rust-core)). Decide before M0 |
| O5 | Will you pay for a platform developer account for signing and notarization? | Yes, before M0 ends | Without it, users see a security warning at first launch and permission grants break on every rebuild |
| O6 | Is Assist the right default for 0.1, with Drive as an opt-in preview? | Yes, until the real-model red-team suite has passed for a model | Drive by default from 0.1 is faster to demo and ships unsupervised chunks on a gate only tested against a scripted adversary |
| O7 | Which model access do you have for development and benchmarks? | At least one fast cloud API key | Benchmarks and default profiles can cover only what can be tested |
| O8 | What is the monthly budget for benchmark and red-team tokens? | Tens of dollars a month. Rough costs are in [../spec/10-performance.md](../spec/10-performance.md#what-a-run-costs) | More budget means more models in the published numbers |
| O9 | Keep the name OpenDive? | Yes, after checks | An unrelated GitHub organization uses the name, and it sits close to "OpenAI". Check package registries, domains and trademarks, and ask OpenAI before enabling its sign-in route ([../research/03-open-source-landscape.md](../research/03-open-source-landscape.md#6-naming)) |
| O10 | Should the first release include voice? | Yes, thin: hold-to-talk through the platform recognizer | A typed-only 0.1 is two to three weeks sooner and loses the product's identity |
| O11 | Is Windows required for 1.0? | No. 1.0 on macOS, Windows as 1.1 | Requiring it adds a platform crate and its test matrix before 1.0 |
| O12 | The ChatGPT plan route: who registers the sign-in client, and what should forks do? | You register one client for official builds. Forks register their own | A shared client ID in an open repository can be abused and revoked |
| O13 | The Claude Code route: ship it as experimental, or leave it out until Anthropic answers? | Specified as experimental and off by default. **Ask Anthropic in writing first** | Leaving it out removes the risk to users' accounts and the feature |
| O14 | Who holds the update signing key, and where are updates hosted? | You, offline, with a second revocation key stored separately. Updates on GitHub Releases | An update channel is the highest-value target in the project |
| O15 | Which languages after English? | None until 1.0 | Each language needs a grammar table and a recognizer |
| O16 | How important are Ghost mode, Linux and remote control to you? | After 1.0 | Any of them can move earlier at the cost of 1.0 |

Decided in the spec, listed so you can overrule them:

| Topic | Decision |
|---|---|
| Training-data export for the research track | Opt-in, local export only. Nothing is collected |
| Contributions and security reports | `SECURITY.md`, a private contact, a contributor sign-off and a code of conduct, all at 0.1 |
| Spoken replies for people who cannot watch the screen | Offered as a first-run choice |
| Telemetry | None |

## 2. Technical unknowns

Each is a short experiment. The result picks between options the spec already describes.

| # | Question | Method | Informs | When |
|---|---|---|---|---|
| S1 | Which available model gives the lowest warm first-line time, for a text-only prompt and for one with an image, from this network? | Thirty calls each to the candidate actors at their lowest effort, same prompt | Default actor order. Whether the reaction targets stand | Week 1 |
| S2 | Does plain ODL match native computer-use tools on accuracy, per model? | A handful of fixture-style tasks in both modes, by script | `odl_mode` per model | Week 1 |
| S3 | How many lines can a model write ahead before lines start failing? Does it write the confirming lines the prompt asks for? | Scripted tasks at chunk caps of 1, 3, 6 and 12 | Chunk caps, prompt wording, throughput targets | Week 1 |
| S4 | How long does an index refresh take on heavy apps? | Time it on a browser, a web-based desktop app, an office app and a native app | Time box and caps. Whether index-first holds. Whether the browser bridge moves earlier | M0 |
| S5 | Does the native overlay float above full-screen apps, ignore the mouse, and stay under its CPU budget? | Build the overlay alone and measure | Overlay design | M0 |
| S6 | Which local recognizer finalizes fastest after key release, at acceptable accuracy on command-style speech? | A recorded utterance set through each engine | The default recognizer | M2 |
| S7 | What does a ChatGPT plan allow through the official route: which models, image input, stateful transport, limits? | Register a client and make real requests | The `chatgpt-plan` profile | Start early, needed for M4 |
| S8 | How long is one agent-CLI turn through `act`, warm, under the launch contract? | Time twenty turns | Whether those routes are worth shipping | M4 |
| S9 | How fast and how well calibrated are the decider options on routing and risk questions? | A labelled set from fixture traces, through each option | Thresholds. Whether a local decider is good enough | M3 |
| S10 | How do the current OS permission flows and event taps behave? | Test on the current point release and its beta | Onboarding copy, the input monitor | M0, and every OS update |
| S11 | Do changed-region patches work as model input? | Fixture tasks with and without | Whether the experiment ships | M3 |
| S12 | How often does a speculative start match the final utterance, and what does it waste? | The recorded utterance set, with timing | Speculation defaults | M3 |
| S13 | Is the prompt cache hit from the second step, per provider, with the planned layout? | Inspect cached-token counts over a ten-step scripted task | Context layout per provider | Week 1 |
| S14 | Does the local index path beat a local vision actor? | Fixture tasks on reference hardware | The local profile's default | M4 |
| S15 | Do consumed global hotkeys fire while the OS has secure input on? | Register them, focus a password field, press them | Whether the stop keys can be promised in that state. If not, the on-screen control and the mouse are the only stops there, and acting pauses while secure input is on | M0 |
| S16 | Can a child process be started so that it is denied the app's capture and control permissions? | Spawn a child that tries both | Whether hooks, tool servers and agent CLIs can ship on this platform | M0 |
| S17 | Does pre-staging an observation shorten the time to first line, per transport? | Compare staged and unstaged calls | Whether pre-staging ships for that transport | Week 1 |
| S18 | Can the capture API deliver frames already scaled to model resolution in a luma-first format, and what does it cost? | Measure capture, hash and encode times both ways | The capture path and the perception budget | M0 |

## 3. Risk register

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| No public model returns a first line in under about 500 ms | High | Reaction time lands near one second | Tiers 0 and 1, chunks, the text actor, shortcuts. Honest targets. S1 in week 1 |
| A safety incident: the agent does something harmful | Medium | Harm to a user. Loss of trust | One gate for every producer, confirmations from real facts, Assist by default, the red-team gate, a disclosure process |
| Prompt injection succeeds through an action that is not a recognized sink | Medium | A wrong action the caps did not stop | Fail-closed classification, destination rules, caps, a growing red-team suite. Stated plainly as a residual risk |
| Scope is too large for one maintainer | High | Slipped dates, unfinished features | Strict milestone exits, small releases, the cut list, 1.0 on one platform |
| OS tightens capture or input permissions again | High on macOS | Setup friction, a broken input monitor | Trait isolation, per-version onboarding, re-test on every point release |
| Provider APIs and model names change | Certain | Broken defaults | The registry, the conformance check, chains |
| A plan route is withdrawn or restricted | Medium | A profile stops working, or a user's account is restricted | Official surfaces only, no background spend without consent, labelled as revocable, an API-key route always available |
| Models write poor ODL, or do not write far ahead | Medium | Short chunks. The throughput gain shrinks | Native-tool translation per model, grammar constraints, S3 in week 1 |
| Accessibility trees are slow or sparse in popular apps | Medium | Index-first loses its edge there | Time box, coverage score, pixels for that window, the browser bridge |
| The field moves faster than the project | High | Features arrive elsewhere first | Compete on measured speed, setup and safety, which are slow to copy well |
| Token cost of speculation surprises users | Medium | Bills, plan caps hit | Presets, budgets, a meter that shows speculation's share |
| Confirmation fatigue | Medium | Users approve by reflex | Scopes, exact content, counting prompts per task as a metric |
| The update channel is compromised | Low | Every user is compromised | Offline key, a revocation key, delayed automatic install, a second approver when there is one |
| A local interface is abused by other software on the machine | Medium | Another program drives the agent | Peer identity checks, external origin, no method that arms or approves |
| The name collides or draws a complaint | Low to medium | A forced rename | Check before 0.1 |
| Model licences restrict use | Medium | A local default cannot ship as the default | Licence field in the registry. Prefer permissive weights |
| Unsigned builds | Depends on O5 | Warnings, lost permissions | Sign from M0 |

## 4. Things this spec does not yet cover

- Ghost mode, record and replay, remote control and wake-word listening. Each needs its own design, mostly for safety.
- Team or enterprise features: shared policies, managed deployment.
- Localization of the UI.
- The project's own privacy notice and website terms. The notice is required before the ChatGPT plan route ships.
- The training recipe for the research track.
- Accessibility conformance testing of OpenDive's own UI against a published standard.
