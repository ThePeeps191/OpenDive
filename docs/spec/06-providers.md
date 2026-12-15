# Providers and models

OpenDive does not have "a model". It has **roles**, and each role is filled by whichever model the user's profile assigns. This file defines the roles, the adapters, the registry that describes models, and the profiles and presets that make the choice simple.

Facts about specific models are in [../research/02-model-landscape.md](../research/02-model-landscape.md). Rules for subscriptions are in [../research/04-subscriptions-and-terms.md](../research/04-subscriptions-and-terms.md).

## 1. Roles

| Role | Input | Output | Used by |
|---|---|---|---|
| `actor_text` | Request, history, index. No image | A stream of ODL text | Tier 2, steps where the index is enough |
| `actor_vision` | The same, plus a keyframe or crops | A stream of ODL text | Tier 2, steps that need pixels |
| `planner` | Request, summary of state | Subgoals and hints as text | Tier 3 |
| `decider` | Context plus typed questions | Answers with probabilities | Tier 1, and safety |
| `live` | Duplex audio, frames, tool results | Tool calls, text, optional audio | Live sessions |
| `agent_cli` | A prompt, and OpenDive's tools through MCP | Tool calls into OpenDive | Routes that run the user's own agent CLI |
| `stt` | An audio stream | Partial and final transcripts | Voice |
| `tts` | A text stream | An audio stream | Optional spoken replies |

Each role is a trait in `od-providers` ([16-reference.md](16-reference.md#14-trait-sketches)). An adapter implements one or more roles for one API family. The loop depends only on roles.

## 2. Adapters

| Adapter | Roles | Covers | First needed |
|---|---|---|---|
| `openai-compatible` | Actors, planner | Any chat-completions endpoint: local servers, routers, fast-inference hosts, model vendors' own APIs | M1 |
| One first-party adapter, chosen by spike S1 | Actors, planner | The cloud model that wins the first-line measurement | M1 |
| `stt-platform` | `stt` | The operating system's on-device recognizer | M1 |
| `stt-onnx` | `stt` | Small streaming recognizers through ONNX Runtime | M2 |
| `openai-responses` | Actors, planner | The Responses API with an API key or a Sign in with ChatGPT token. HTTP streaming and WebSocket mode | M1 or M4 |
| `anthropic-messages` | Actors, planner | Claude models with plain ODL, or the native computer toolset translated to ODL | M1 or M4 |
| `gemini` | Actors, planner | Gemini models with plain ODL or the native computer-use tool | M4 |
| `openai-decisions`, `jev` | `decider` | Hosted decision models | M3 |
| `decider-local` | `decider` | Open-weight decision models, and constrained scoring on a local model | M4 |
| `codex` | `agent_cli` | The user's Codex through its app-server protocol | M4 |
| `claude-code` | `agent_cli` | The user's own Claude Code. Experimental, off by default | M4 |
| `acp` | `agent_cli` | Any Agent Client Protocol agent | After 1.0 |
| `openai-realtime`, `gemini-live` | `live` | Realtime sessions | After 1.0 |
| `tts-platform` | `tts` | Spoken replies with the operating system's voice | M2 |
| `tts-kokoro` | `tts` | A better local voice | After 1.0 |

Every adapter does three things besides calling its API:

- **Normalizes coordinates.** The registry says which space a model answers in. The adapter converts to the keyframe's pixels before the parser sees a line ([03-perception.md](03-perception.md#9-coordinate-spaces)).
- **Translates native tools.** If a model does better with its own computer-use tool, the adapter turns streamed tool arguments into ODL lines as they arrive ([04-action-language.md](04-action-language.md#12-translating-provider-native-tools)).
- **Reports honestly.** Token counts including cached tokens, the transport used, and whether a call was a hedge.

## 3. Model registry

Model facts change monthly, so they live in data, shipped with each release and overridable by the user. Nothing in the code names a model. The schema is in [16-reference.md](16-reference.md#registry-providers-and-models).

| Field | Why it matters |
|---|---|
| `coord_space` | Models report coordinates differently. A wrong value means every click misses |
| `image_long_edge` | Larger images cost tokens and time. Smaller ones lose small text |
| `odl_mode` | Whether plain ODL or a native tool measures better for this model |
| `effort` | Reasoning effort is the largest latency lever |
| `supports.*` | Stateful transport, pre-warm method, prefill, grammar, sampling parameters, thinking off, log-probabilities. Each is `true`, `false` or `"unknown"`, except `prewarm`, which names the method |
| `min_cacheable_tokens` | The static prompt block must exceed it or nothing is cached |
| `license` | Shown before any download. Some weights are non-commercial |
| `verified_on` | Entries older than 90 days are flagged by `doctor` |

Rules:

- An `"unknown"` capability is tested by the conformance check before it is relied on.
- A parameter a model or route rejects is never sent. Some current models reject sampling parameters and response prefill, and the ChatGPT plan route rejects an output cap ([../research/02-model-landscape.md](../research/02-model-landscape.md#api-behaviours-that-shape-the-design) and [../research/04-subscriptions-and-terms.md](../research/04-subscriptions-and-terms.md#what-this-means-for-opendive)).
- The registry is not fetched from the network unless the user asks. `opendive registry update` pulls a signed, versioned copy. An update cannot change safety policy, and cannot add an endpoint outside the compiled-in host list without the user approving it.

## 4. Profiles and presets

Two separate choices:

- A **profile** says *who* does the work: which provider or route fills each role.
- A **preset** says *how hard OpenDive pushes*: how much it spends on speculation ([10-performance.md](10-performance.md#6-presets)).

### Profiles

| Profile | Actors | Planner | Decider | Speech | For |
|---|---|---|---|---|---|
| `api` | The fastest passing cloud models for this machine, chosen by auto-tune | The strongest model the user's keys allow | A hosted decision model if the same company offers one, else local | Local | People with an API key. **Recommended** |
| `chatgpt-plan` | A fast OpenAI model through Sign in with ChatGPT | A strong OpenAI model, same route | Local | Local | ChatGPT subscribers. Preview |
| `claude-code` | The user's own Claude Code as a batch actor | The same | Local | Local | Experimental, off by default. Shown as "Claude Code (your own install)" |
| `local` | Local models, index path first | The largest local model that fits | Local | Local | Nothing leaves the machine |
| `hybrid` | Local actors | A cloud model or an agent CLI | Local | Local | Fast local hands, a stronger remote planner |
| `live` | A realtime session | Delegated to an `api` planner | As `api` | In the session | Experimental, after 1.0 |

Starting candidates for each cell are in [../research/02-model-landscape.md](../research/02-model-landscape.md#8-choosing-models-by-role). The shipped defaults are whatever wins the benchmark at release time.

### Chains

Each role's assignment is an ordered chain. If the first entry fails or is too slow, the next is used for the rest of the task.

**One company by default.** A chain, its fallbacks and its hedged requests stay with a single company, so the user's screen goes to one recipient. Adding a second company is an explicit choice per company. A fallback that would cross to another company mid-task pauses and asks.

### Presets by route

| Route | Default preset | Why |
|---|---|---|
| API key | Balanced | The user pays per token and can see the cost |
| ChatGPT plan | Economy, with pre-warm also off | Background requests need the user's express consent under the sign-in terms. Turning on pre-warm or raising the preset shows that consent |
| Claude Code, other agent CLIs | Economy with pre-warm off, fixed | Speculation is never used on these routes |
| Local | Fastest | Tokens are free |

## 5. Detect and tune

### Detect

At setup and on demand, OpenDive looks for what is already available, without sending anything anywhere:

- API key environment variables for known providers.
- Installed agent CLIs, and whether they report being signed in.
- Local model servers on their default ports, the process that owns each port, and which models they hold.
- Hardware: memory, GPU, neural accelerators.

It then proposes a profile ([14-setup-onboarding.md](14-setup-onboarding.md)).

### Tune

`opendive tune` runs a short calibration against each candidate model, on the fixture app.

| Measured | Sets |
|---|---|
| Time to first line, for text-only and image prompts | Order of each actor chain, hedge deadlines, whether text and vision use different models |
| Pointing accuracy at three image sizes | `image_long_edge` |
| Success and speed with plain ODL against the native tool | `odl_mode` |
| Success at each effort level | `effort` |
| Stateless against stateful transport | Transport |
| Chunk length before lines start failing | Chunk cap |
| Uplink speed | Keyframe quality |

Results are stored per machine and network, and re-run when either changes or a registry entry updates. This is what makes the `api` profile use the fastest models for this user. It spends tokens, so on plan routes it runs only with consent, and it shows an estimate before starting.

## 6. Request shaping

Applied by every adapter where the API allows.

| Lever | Rule |
|---|---|
| Reasoning effort | The lowest level that passes the benchmark for that role. Pinned for the session |
| Output length | A small cap sized for one chunk. Where a route rejects a cap, the stream is cancelled at the chunk cap |
| Context layout | The append-only layout in [05-agent-loop.md](05-agent-loop.md#8-context), with one cache breakpoint after the static block |
| Output form | Plain-text ODL by default. No tool schemas, which would add input tokens to every call |
| Constrained output | A grammar on local models. A prefilled response start only where the registry says it is accepted |
| Sampling | Left at provider defaults unless the registry says parameters are accepted and the benchmark shows a gain |
| Service tier | A faster paid tier if the provider has one and the user turns it on |
| Transport | Stateful when the registry says it is supported and tuning says it is faster |

## 7. Connections

- While a session is armed, each provider host has **three** warm connections: one for the actor, one for the decider and one spare for hedged requests. A large image upload on one never delays a small request on another.
- DNS and TLS sessions are reused. The first request of a session never pays for a handshake.
- Connections are kept alive with protocol pings. While armed and idle, pings are the only traffic.
- Stateful sockets are opened on arm, renewed before the provider's connection limit, and backed by the stateless path.
- The nearest regional endpoint is preferred when a provider offers a choice.
- Sessions billed by the minute are closed on disarm.

## 8. Agent CLIs

These routes run the user's own installed agent as a child process and give it OpenDive's tools through MCP. They are planners and batch actors. A coding-agent harness adds a large prompt and its own loop, so a turn takes one to several seconds.

### Launch contract

Every agent CLI is started the same way, and a CLI that cannot meet the contract is not offered.

| Rule | Reason |
|---|---|
| The user's own installed binary, unmodified | Vendor terms, and trust |
| OpenDive's MCP tools only. Shell, file and web tools off | A hijacked agent must have no route around the safety gate |
| No user settings, project settings, extensions or other MCP servers loaded | The same |
| An empty, temporary working directory | Nothing for the agent to read or change |
| A fresh session for every task | No instructions carried over from an earlier, possibly poisoned, task |
| A standby process is pre-spawned | So a fresh session does not cost start-up time |
| Session persistence off where the CLI allows it | Screenshots are not left in the CLI's history. Where it cannot be turned off, the data statement says where they are stored |
| An allow-listed environment | Provider keys for other services are not leaked to it |
| No inherited capture or control permissions | [09-safety-privacy.md](09-safety-privacy.md#14-child-processes) |
| OpenDive never reads, stores or forwards the CLI's credentials, and never changes how it authenticates | Vendor terms |
| After start, the adapter reads the tool list the CLI reports. Anything other than OpenDive's tools ends the route | Flags can be ignored or renamed between versions. The outcome is what is checked |
| Every approval or permission request the CLI raises is denied | The CLI has nothing to ask for |

The agent calls `observe` and `act`. `act` takes ODL lines, which pass through the same gate as everything else. Planner text it returns is observed content.

### Codex

Through the app-server protocol over stdio: initialize, start a thread, then one turn per task with streamed events. A turn counts as successful only when its final status says completed. For ChatGPT subscribers the direct route in section 9 is faster. This one is for users who want the Codex harness.

### Claude Code

- **Experimental and off by default.** Anthropic's published terms let a user sign in to the unmodified binary with their own subscription, and also bar third-party products from routing requests through plan credentials. Whether an app that launches the user's own Claude Code falls on the permitted side is not answered in writing ([../research/04-subscriptions-and-terms.md](../research/04-subscriptions-and-terms.md#4-claude-plans)).
- Turning it on shows that statement in plain words, including that Anthropic may restrict accounts.
- It is labelled "Claude Code (your own install)". OpenDive offers no Claude sign-in of its own.
- If an API key is present in the environment, Claude Code bills the API instead of the plan. OpenDive tells the user, and does not remove the variable, because that would alter how the binary authenticates.
- Turns per minute are capped. Speculation, hedging, idle planning and tuning are never used.
- It runs through Claude Code's non-interactive streaming mode. Flags are confirmed against the installed version at launch, and the adapter refuses to start if the contract above cannot be met.
- **For Claude models, the API-key route is the recommended one.**

### ACP

One adapter can start any Agent Client Protocol agent by command. Capabilities come from the protocol's handshake. Each vendor's terms apply, and each route is experimental until those terms are checked.

## 9. Sign in with ChatGPT

OpenAI's official route for using a ChatGPT plan from an open-source or local app. In preview.

1. On first use, OpenDive opens the browser for sign-in and consent to plan usage, using a loopback redirect with PKCE.
2. It exchanges the code for tokens and checks that the plan-usage permission was granted.
3. Tokens go in the OS keychain.
4. Requests go to the public Responses API, streaming, with storage off and the needed history in each request.
5. The UI shows that requests are billed to the plan, and links to the per-app limit in ChatGPT's settings.

What the route's terms require of OpenDive ([../research/04-subscriptions-and-terms.md](../research/04-subscriptions-and-terms.md#what-this-means-for-opendive)):

- **No background spend without express consent.** Pre-warm, pre-staging, speculative start, hedging, idle planning and tuning are off until the user agrees to a plain statement of what they are.
- The app is presented under its own name, with its own privacy notice.
- No audio and no hosted tools on this route, so speech stays local and OpenDive sends images and receives ODL text.
- No output cap and no log-probabilities. The stream is cancelled at the chunk cap, and the decider must be another model.

It sits behind a feature flag, and every unsupported-feature error maps to a clear message. Who registers the sign-in client, and what forks should do, is an open question for the owner ([../plan/03-open-questions.md](../plan/03-open-questions.md)).

## 10. Secrets

- API keys and OAuth tokens are stored in the OS keychain.
- Keys found in the environment are used in place and never copied to disk.
- Secrets never appear in the audit log, the timing trace, crash reports or the IPC interface.
- Child processes get only the variables they need.

## 11. Usage and cost

- Every call records input, cached and output tokens by role, and whether it was speculative or a hedge.
- Cost is estimated from registry prices and shown per session. Speculation's share is shown separately, so its price is visible.
- Plan routes show whatever usage information the provider returns.
- A session budget can be set. Reaching 80% of it turns speculation off. Reaching it pauses and asks.

## 12. Adding a model

1. Add a registry entry that uses an existing adapter.
2. Run `opendive tune --model <id>`.
3. Run the conformance check: ODL validity rate, pointing calibration, cached tokens reported from the second step, and the fixture tasks.
4. Run `opendive redteam --model <id>`. Until it passes, the model is labelled unverified and is limited to Assist.
5. Add it to a profile chain.

A new API family needs a new adapter: implement the role traits, add recorded-stream tests, and pass the same checks.
