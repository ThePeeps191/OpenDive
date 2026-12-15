# Running on subscriptions: what is supported

Snapshot: 2026-12-15. This is a reading of public vendor pages and reporting, not legal advice. Policies here changed several times in 2026 and will change again. Re-check before each release. Evidence tags are defined in [../README.md](../README.md#evidence-levels). This file was fact-checked once and corrected. The Claude section in particular is more cautious than the first draft.

## 1. Why this matters

Many people already pay for Claude or ChatGPT and do not want a second, metered bill. OpenDive should let them use what they have, but only through routes the vendor supports. A route that puts a user's account at risk is worse than no route.

## 2. Summary

| Route | Status | Speed for OpenDive | Role |
|---|---|---|---|
| ChatGPT plan through **Sign in with ChatGPT** and the public Responses API | An official programme for open-source and local apps, in preview, with its own terms. May be withdrawn | Fast: a direct streaming API call | Actor and planner |
| ChatGPT plan through the **Codex CLI or app-server** the user installed | Supported for local use. OpenAI recommends API keys for programmatic workflows | Medium: a full agent harness per turn | Planner, batch actor |
| Claude plan through the user's own **Claude Code** | **Conditional and not confirmed for this use.** Anthropic allows a user to sign in to the unmodified Claude Code with their own subscription. Whether another desktop app may run it for them is an open question to Anthropic. Account restriction is possible | Medium to slow | Planner, batch actor. Off by default |
| Any CLI that speaks **ACP** (Gemini CLI, Copilot, Cursor and others) | Depends on each vendor | Medium | Planner, batch actor |
| An **API key** from any provider | Always supported | Fast | Everything. The stable recommendation |
| Reading a vendor's token out of its app, or calling private endpoints | **Not allowed** | Not applicable | **Never** |

## 3. ChatGPT plans

### Sign in with ChatGPT, plan usage

Announced at OpenAI's developer day on 2026-09-29. **[Press]**

- A user can let a participating app run eligible requests against their ChatGPT plan instead of an API key. **[Vendor]**
- Plan usage is open to open-source projects and locally hosted apps on a self-serve basis. Paid or remotely hosted apps go through a separate request. **[Vendor]**, **[3P]**
- It is an OAuth flow. The plan-usage scope is separate from identity, and a valid ID token alone does not authorize plan usage. **[3P]**
- Requests go to the public Responses API at `api.openai.com/v1`. **[Vendor]** A third-party summary quotes OpenAI's documentation as saying not to point this flow at ChatGPT's own backend endpoints. **[3P]** OpenDive follows that as its own rule regardless.
- Usage counts against the plan's ChatGPT Work and Codex allowance. **[Vendor]**
- The user sets a weekly cap per app, as a share of their weekly usage. The cap is a limit, not reserved capacity. On Plus, a five-hour limit is shared across all apps using the plan. **[3P]**
- Eligible plans: the developer quickstart is reported to say Plus and Pro. OpenAI's consumer page lists Go, Plus, Pro and Business for supported apps. Confirm with a real request. **[3P]**, **[Vendor]**
- Access tokens last about an hour and refresh tokens about 30 days. **[3P]**

Preview limitations, from OpenAI's page: **[Vendor]**

| Area | Rule |
|---|---|
| Request shape | `store: false` and `stream: true`. Send the needed history in `input` |
| Instructions | Use `instructions` or developer messages. System-role items are rejected |
| Continuation | Over HTTP, no `previous_response_id`. Over WebSocket, continuation works within one authenticated connection |
| Inputs | Text, images and files, when the model accepts them |
| Not supported | Audio or video input, the Files upload API, the transcription API |
| Tools | Function and custom tools are supported. Hosted tools including computer use, code interpreter, file search and image generation are refused |
| Rejected request fields | A list that includes `max_output_tokens`, `temperature`, `top_logprobs`, `truncation` and `metadata` |

### Sign in with ChatGPT terms

OpenAI publishes terms for developers using this sign-in, effective 2026-11-04. As read from the page and from projects quoting it: **[Vendor]**, **[3P]**

- Requests must be for the authenticated user and arise from their activity, or from automation and background processes they expressly authorized. Express consent is required before background use.
- Use your app's own name. Do not impersonate OpenAI or another application.
- Obtain and use tokens only through the supported sign-in flow, and keep them local and under the user's control.
- Present a legally adequate privacy notice before processing users' data.
- Users must be able to use their plan through the sign-in without paying the app.
- OpenAI may monitor and suspend.

### What this means for OpenDive

- **It is the best subscription route for speed**: a plain streaming API call with images and function tools, on the user's plan, with no agent harness in the way.
- OpenDive does not need the hosted computer-use tool. It sends screenshots as images and receives ODL as text.
- **No output cap and no log-probabilities on this route.** OpenDive bounds a response by cancelling the stream at its chunk cap, and cannot use log-probability scoring as a decider here.
- **Background use needs consent.** Pre-warm requests, speculative calls, hedged requests, idle planning and calibration all spend plan allowance without a direct user action. On this route they are off until the user agrees to a plain statement of what they cost. The default preset is Economy.
- Audio is not available, so speech recognition stays local.
- OpenDive needs a privacy notice of its own before this route ships.
- The project's name sits close to "OpenAI". Confirm with OpenAI that the name and the use are acceptable before enabling the route by default.
- Which models a plan can call must be confirmed by a real request. The model list is a catalogue, not an entitlement check. **[Vendor]**
- It is a preview. Build it behind a feature flag and say "preview" in the UI.

### Codex CLI and app-server

- The Codex CLI supports signing in with ChatGPT for subscription access, or an API key for metered access. **[Vendor]**
- OpenAI's authentication documentation recommends API keys for programmatic Codex workflows, warns against exposing Codex in untrusted environments, and notes that the login may be stored in a plain file. **[Vendor]**
- The Codex app-server is a JSON-RPC interface over stdio that exposes the Codex harness: threads, turns, streaming events, approvals. Third-party clients are an intended use. **[Vendor]**
- The app-server can be configured to use a Sign in with ChatGPT token, and must be restarted with the renewed token when it expires. **[Vendor]**
- One clone already offers "ChatGPT subscription through Codex": it sends a voice clip and a screenshot after the user pauses, and keeps Codex warm between requests. **[3P]**

Use for OpenDive: a planner, or a batch actor for users who prefer the Codex harness. It is slower per turn than the direct route.

## 4. Claude plans

### What Anthropic's pages say

From Claude Code's legal and compliance page, the Agent SDK overview and a support article: **[Vendor]**

- Developers building products or services, including with the Agent SDK, should use API key authentication.
- Anthropic does not permit third-party developers to offer Claude.ai login in their own applications, or to route requests through Free, Pro, Max or Ultra plan credentials on behalf of their users. The Agent SDK overview adds "unless previously approved".
- That does not prevent an end user from signing in to the unmodified Claude Code binary with their own Claude subscription.
- A product that offers or runs Claude Code must not modify the binary, must not remove, disable or restrict any built-in authentication method, and may not pay for, resell or intermediate usage. The Commercial Terms apply.
- A product may say it runs Claude Code but may not use the name or logo as its own branding. **[3P]** summary of the same page
- When signed in with a plan, the Agent SDK, `claude -p` and third-party app usage draw from subscription limits. Max, Ultra and Team plans also include monthly API credits for runs that use an API key. The support article was last updated 2026-10-30.
- In non-interactive mode an API key variable in the environment takes precedence over the plan login. A `--bare` mode does not use the subscription login at all, and the documentation says it will become the default for non-interactive runs in a future release.

An open documentation issue on Anthropic's own repository, about a week old at this snapshot, asks exactly the question OpenDive needs answered: may a desktop app run the user's own unmodified Claude Code with their own subscription? It had no official answer when read. **[3P]**

### The history

| Date | Event | Evidence |
|---|---|---|
| 2026-01-09 | Server-side checks begin blocking tools that imitate the official client | [Press] |
| 2026-02-18 | An Anthropic engineer says the documentation update caused confusion and that local experimentation with the Agent SDK and `claude -p` is encouraged | [Press] |
| 2026-02-19 | Documentation and terms revised to restrict subscription tokens to Anthropic's own apps. Reported the next day | [Press] |
| 2026-04-04 | Subscription limits stop covering third-party agent harnesses. That usage moves to separately billed extra usage | [Press] |
| 2026-05 | A separate credit pool for programmatic use is announced for June | [Press] |
| 2026-06-15 | That change is paused. Usage keeps drawing from subscription limits | [Vendor] |
| 2026-10-07 | Monthly API credits added to higher plans | [Vendor] |
| 2026-11-12 | A usage policy reportedly takes effect against services that route requests through consumer subscriptions or misrepresent the client. Single low-grade source | [3P] |

The pattern is tightening, with reversals. Any design that depends on this route must expect it to change.

### What OpenDive does

1. **The route is experimental and off by default.** Turning it on shows a plain statement: this depends on Anthropic's current terms, those terms are unclear for this use, and Anthropic may restrict accounts.
2. **It is named for what it is**: "Claude Code (your own install)". OpenDive does not advertise "use your Claude plan".
3. OpenDive spawns the user's own installed, unmodified `claude` binary. The user signs in with Claude Code's own flow. OpenDive never sees, stores or forwards the credential, and offers no Claude sign-in of its own.
4. **OpenDive does not alter how the binary authenticates.** If an API key variable is present, Claude Code bills the API. OpenDive says so and leaves it alone.
5. Speculation, hedging, idle planning and calibration are never used on this route. Turns per minute are capped. Screenshot-heavy loops are not what a coding plan's limits assume.
6. The API-key route is recommended first for Claude models.
7. **Before promoting the route, ask Anthropic in writing** whether it is permitted, and record the answer here.

### How the integration works

- Claude Code has a non-interactive mode with streaming JSON input and output. In streaming-input mode the session stays open, accepts more messages, accepts image attachments, and can be interrupted. **[Vendor]**
- OpenDive exposes its own tools to it through an MCP server, and Claude Code calls `act` with a batch of ODL lines. The launch contract that keeps other tools out is in [../spec/06-providers.md](../spec/06-providers.md#8-agent-clis).
- The route must run in the non-bare mode, so it will need attention when the default changes.
- Every ODL line still passes OpenDive's own safety gate.

Expected speed: **[Inferred]** a coding-agent harness adds a large system prompt and its own loop. Expect one to several seconds per turn. This route is a planner and a batch actor, not a fast actor. Measure before promising anything.

## 5. Other CLIs through ACP

The Agent Client Protocol gives one JSON-RPC interface to many agent CLIs. Gemini CLI, GitHub Copilot and Cursor's agent speak it natively. Claude and Codex have adapters. **[3P]**

A single ACP adapter in OpenDive covers them as planner or batch-actor backends. Each vendor's terms still apply, and the same caution as section 4 holds: OpenDive runs the user's own installed binary, does not handle its credentials, and labels the route experimental until the vendor's terms are checked.

## 6. Rules OpenDive follows for every provider

1. Use only public, documented endpoints and official, unmodified binaries.
2. Never extract, copy or proxy another application's credentials.
3. Never identify as another client.
4. Never alter how a vendor's tool authenticates.
5. Keep API keys and OAuth tokens in the operating system's keychain, never in plain files or logs.
6. Show the user which plan or key each request is billed to, and a running usage estimate.
7. On plan routes, spend nothing in the background without express consent.
8. Treat every subscription route as optional. Losing one must not break the app.

## 7. Open items

- A written answer from Anthropic on the Claude Code route.
- Confirmation from OpenAI that computer control through text on the plan route is an eligible use, and that the project name is acceptable.
- The registration steps for a Sign in with ChatGPT client as an open-source desktop app, who owns that registration, and what forks should do.
- Which models a ChatGPT plan can call through that route, and their limits.
- Whether WebSocket continuation is available and faster in practice on the plan route.
- Claude Code's current flags for streaming input, tool restriction and MCP configuration.
