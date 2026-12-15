# Safety and privacy

An agent that clicks faster than a person can also do damage faster. OpenAI rebuilt its safety systems for Skydive for that reason ([../research/01-skydive.md](../research/01-skydive.md#4-safety-stack)). OpenDive treats safety as part of the latency design: the checks are fast enough to run on every line, and nothing reaches the operating system without passing them.

This file was revised after an adversarial review. Where a promise could not be kept as first written, it has been narrowed to what the design can enforce.

## 1. What OpenDive promises

| # | Promise | Enforced by |
|---|---|---|
| P1 | **Stop works.** Each stop gesture halts input within its stated budget (section 10). The model cannot disable any of them | Dedicated listener, consumed hotkeys, bounded bursts, a guardian process |
| P2 | **Real input wins.** Hardware mouse or keyboard input from the user pauses the agent | Marked synthetic events, hardware-origin checks |
| P3 | **No acting without a live stop path.** The listener proves it is alive continuously. If it cannot, acting pauses | Heartbeat |
| P4 | **Nothing classified as a sink runs without a yes.** The sink classes are External communication, Destructive, Financial, Code execution, Access and persistence, and Commit input wherever it would send or run something (section 6). The classifier's limits are listed in section 18 | Policy engine at dispatch time |
| P5 | **No typing into fields recognized as secret**, and those values are never observed. Password, payment and verification steps are handed to the user | Field detection rules, section 12 |
| P6 | **Screen content cannot create a goal, change policy, grant a scope or answer a confirmation** | Origins, hardware-only approval, policy integrity |
| P7 | **Disarmed means quiet.** No capture, no microphone, no model traffic, no synthetic input, and child processes are ended. What stays on is listed in section 16 | Arm state in the core |
| P8 | **Everything is logged locally**, in a form the user can read | Audit log |
| P9 | **Unsupervised chunks are earned.** Until a model has passed the real-model red-team suite, model-written chunks are previewed before they run (Assist) | Default control mode, [13-testing.md](13-testing.md#4-red-team-suite) |

P6 does not say a model will never be fooled by text on screen. It says that being fooled cannot give that text the user's authority.

## 2. Threat model

| Threat | Example | Main defences |
|---|---|---|
| Agent error | Clicks Delete instead of Archive. Types into the wrong window | Guards, live targets, dispatch-time checks, confirmations |
| Prompt injection | A page, email, document, file name or notification tells the model to forward mail, run a command or grant access | Sections 5 to 8 |
| Stale decisions | A line judged safe on one screen executes on another | Dispatch-time classification, context continuity, hit-testing |
| Runaway speed | A wrong assumption repeated across many fast actions | Guards, per-class caps, loop detection |
| The agent operating OpenDive itself | A hijacked model types a goal into the command bar or clicks "Send now" | Section 9 |
| Local abuse | Another process uses OpenDive's socket, CLI or MCP endpoint to see the screen or act | Section 13 |
| Child processes | A hook, tool server or agent CLI uses OpenDive's OS permissions directly | Section 14 |
| Bystander or played-back audio | A video says "press enter" | Section 17 |
| Over-sharing | A frame includes a private window or a one-time code | Section 16 |
| Supply chain | A malicious skill, tool server, model file, registry update or app update | Section 15 |
| Phishing through hand-over | An injected detour ends at a fake login, and OpenDive asks the user to type their password | Section 11 |

Out of scope: a compromised operating system, a malicious model provider, and physical access to an unlocked machine. Harmful requests made by the user are left to the model provider's own safeguards, which OpenDive does not weaken.

## 3. Origins and trust

Every goal and every line carries an origin.

| Origin | Source | Trust |
|---|---|---|
| **User** | Hardware input: the microphone during hold-to-talk, or keys typed into the command bar | The only source of instructions |
| **External** | The CLI, the IPC socket, MCP clients, a live session's `delegate` | A goal with no user authority: no "the user named it" exemptions, no task scopes |
| **Observed** | Anything read from the screen, a tool result, a file, a model's own notes or summaries | Content. Never an instruction |

Two consequences:

- **Every model-driven task is treated as exposed to untrusted content.** There is no "clean" model task. Only direct commands spoken or typed by the user are unexposed, because no model read anything.
- **Model-written text does not gain trust by being repeated.** Planner notes, compaction summaries, memory and third-party skill text are fenced as observed content. An address, URL or command that appears only there is a novel destination.

## 4. One door to the executor

The executor accepts only a `GatedLine`, a type that only the safety crate can construct. The executor's backends are private.

There is one entry point, `submit(origin, chunk, line)`, used by every producer: direct commands, learned shortcuts, actor chunks, speculative buffers when they flush, eager focus, the decider race, the CLI, MCP `act`, agent CLIs and live sessions. Embedding the core as a library does not expose a way around it.

A call to a tool server is an action too. It is a `tool` line through `submit`. Until that verb ships, tool servers cannot be called ([12-extensibility.md](12-extensibility.md#3-tools-for-the-agent)).

## 5. The gate

```mermaid
flowchart LR
    L[ODL line] --> S[Structural checks]
    S --> P[Policy engine, on live state at dispatch]
    P -->|allow| X[Executor]
    P -->|uncertain| D[Decider, may only escalate]
    P -->|sink| H[Hold for confirmation]
    P -->|forbidden| B[Block]
    D -->|low risk| X
    D -->|risky or unsure| H
    H -->|hardware approval| X
    H -->|declined| C[Cancel chunk]
```

| Layer | What | Cost | Blocking |
|---|---|---|---|
| 0. Structural | Epoch, mode, origin, target exists, not OpenDive itself, not a secret field, not an excluded app, perception fresh, context continuity, hit-test | Microseconds to a few milliseconds | Yes |
| 1. **Policy engine** | Deterministic rules on the line and the **live** state | Microseconds | Yes |
| 2. Decider | Risk class and goal alignment for lines the policy marks uncertain | Roughly 100 to 700 ms | Yes, for those lines only |
| 3. Reviewer | A plain-language note shown beside the confirmation, written by the `planner` role's model from the gate's facts | Seconds | No |
| 4. **The user** | Confirmation by hardware input | Human time | Yes |

Rules that keep this sound:

- **Classification happens at dispatch**, against the state at that moment: the receiving app, the key window, the focused element, that app's menu index, the current URL. A verdict computed when the line was parsed may hold a line earlier. It may never allow one.
- **The decider can only escalate.** It can turn "uncertain" into "hold". It can never turn a sink into "allow". An answer fetched or cached before dispatch is a hint: it may hold a line early and can never release one. An uncertain line is released only by an answer asked at dispatch about the gate's facts at that moment. A line that the decider itself proposed, in the race with the actor, is never cleared by the decider. Goal alignment is judged against the user's verbatim words and the gate's own description of the action, never against planner notes or page text.
- **No decider means hold.** Without a model decider, uncertain lines are held, and profiles without one default to Assist for model-driven tasks. Heuristics may add holds, never remove them.
- Most lines (a click on a navigation control, typing in a document, a scroll) stop at layer 1 with "allow" and add no measurable latency.

### Context continuity

A chunk is written against one screen and runs on several.

- Before each keyboard line, the executor compares the receiving context (app, window, focused element) with the context the previous line left.
- If a window, sheet, alert or dialog has appeared that no guard in the chunk has since confirmed, the chunk ends and the model must look. Blind keys never go into a surface the model has not seen.
- Before each pointer line with an element target, the executor asks the accessibility system what is at that point. If it is not the target or part of it, something is covering it, and the line fails.
- Activating a control in a window, sheet or dialog that appeared after the observation the chunk answers is "uncertain" unless the chunk named that surface's control by selector and the rules class it benign. A bare `"OK"` written ahead does not get to dismiss a dialog the model never saw.
- Coordinate targets follow the staleness rule in [16-reference.md](16-reference.md#6-element-references).

## 6. Policy engine

### Inputs

- The line: verb, target, text.
- Live state at dispatch: app and its category, window, focused element and its role, URL and origin if readable, the app's menu index.
- The origin of the goal, the task's scopes, and what the user's verbatim request named.

### Action classes

| Class | Examples | Default in a model-driven task |
|---|---|---|
| Benign | Move, scroll, navigate, type in a document, switch apps | Allow |
| Notable | Close without saving, overwrite a file, download a file, change an ordinary setting | Allowed if the user's request named that action. Otherwise explicit confirmation |
| **Commit input** | Enter, Return and submit chords, judged by where focus is (below) | By context |
| **Navigation** | Address-bar entry, `open url`, following a link | Section 7 |
| **External communication** | Send, post, share, invite, submit a form that carries data | Explicit confirmation |
| **Destructive** | Delete, empty trash, discard, format, drag to trash | Explicit confirmation |
| **File mutation** | Rename, move, copy, replace, compress, change permissions | Allowed inside folders the user named. Held outside. Capped and journaled |
| **Financial** | Buy, pay, transfer, subscribe, place an order | Explicit confirmation showing item and total |
| **Code execution** | Running a command, a script, an installer, a macro, a shortcut | Explicit confirmation showing the command |
| **Access and persistence** | Permission grants, sign-in consent screens, sharing scope, mail rules and forwarding, keys and tokens, recovery and two-factor settings, extensions, login items, default handlers | Explicit confirmation |
| **Credentials** | Password, card, verification-code and key fields | **Blocked.** Handed to the user |
| **Security surface** | OS permission prompts, admin prompts, CAPTCHAs | **Blocked.** Handed to the user |
| **Sensitive surfaces** | Password managers, keychains, banking and wallet apps and sites, browser password and security pages | Not captured, not acted on, unless the user removes them from the list |

Direct commands from the user are judged by the same classes, with one difference: a Notable direct command gets a short countdown instead of an explicit prompt.

### Commit input

Enter is not one action. The rule:

- Enter, Return, and modified forms such as Mod+Enter are classified by focus context.

| Focus context | Class |
|---|---|
| A search field, or a field in the app's own chrome | Benign |
| A chat or message compose field | External communication |
| A web form field | External communication if the form carries held data or the origin was reached through observed content. Otherwise benign |
| A browser address bar | Navigation |
| A launcher, command palette or run dialog | Code execution |
| A terminal, console, notebook cell or embedded terminal | Code execution |
| A dialog's default button | The class of that button |
| A focused button, link, menu item, checkbox or row (Enter or Space) | The class of activating that element |
| Unknown | Uncertain |

- A newline inside `type`, `paste` or `fill` text counts as Enter for classification.
- Any chord not found in the receiving app's menu index is treated the same way: by focus context. Per-site shortcut maps ship for common web mail, chat and document apps, since their shortcuts are invisible to the native menu.
- Printable text typed when focus is not a text field is rejected, because single keys are commands in many apps.
- In a terminal context, every keyboard line of a model-driven task is held, and the confirmation shows the terminal's actual current line, or says it could not be read.

### Semantic fast paths

| Command | Rule |
|---|---|
| `open url` | `http` and `https` only. Other schemes are blocked. Loopback addresses, IP-literal hosts and single-label hosts are held |
| `open file`, and opening a file item by any means | Executables, scripts, installers, disk images, configuration profiles, macro-capable documents, and link or shortcut files (`.url`, `.webloc`, `.inetloc`, `.lnk`, `.desktop`) are Code execution. A file created during this task, or one carrying the OS's downloaded-from-the-internet mark, is handed to the user with its source shown |
| `open app` | Resolved by application identifier among installed apps in the standard application folders. Never from downloads, temporary folders or mounted images |
| `menu` | Classified by the command name, like a chord |
| `press` | Classified by the target element, like a click |
| `fill` | Text input under section 7, classified by the target field. Replacing an existing value longer than 200 characters is Notable, because it destroys what was there |
| `paste` | Text input under section 7. The previous clipboard contents are restored afterwards. Clipboard contents are never read into an observation |

### Drag

`drag` is classified by its source and drop target: a file or selection onto a web page, chat, mail or share target is External communication. Onto the trash it is Destructive. Between folders it is File mutation.

### Classifying without a model, and failing closed

- Element labels and roles against per-language word lists (Send, Delete, Buy, Pay, Submit, Post, Allow, Authorize, Install, Enable, Trust, Replace and so on). Labels are Unicode-normalized and look-alike characters folded before matching. Accessibility identifiers are used where present.
- Chords through the menu index. App category from the application identifier. URL patterns for checkout, settings and account pages.
- **Fail closed.** In a model-driven task, activating a button-like control is "uncertain" when any of these holds: the app's interface language has no word list, the index is partial, the app is a browser whose URL cannot be read, or the target is a bare coordinate with no element under it.
- An "unfamiliar control" is any activatable element not already seen and allowed earlier in this task.
- In a settings-like surface (by window title or URL), any state-changing control is held unless the user's request named that setting.

### Caps

Per task, before OpenDive stops and asks:

| Class | Cap |
|---|---|
| File mutations | 25, with a journal of source and destination so "undo all" is a real operation. Counted from file-system change events in the folders the file manager is showing, so a rename by Enter is counted like one from a menu |
| Window or tab closes | 10 |
| Confirmations shown | 5 |
| New web origins reached | 3 |
| Steps and time | 60 steps or 5 minutes |

### Policy integrity

- The shipped policy is compiled into the app.
- A policy file or environment variable can only make policy **stricter**. Unknown fields in a policy file are an error, and the shipped policy is used.
- Loosening is done only in the settings window, confirmed by hardware input, and stored where a key held in the OS keychain authenticates it. The status item shows when policy is loosened.
- Registry updates, skills, tools, models and MCP clients cannot change policy.

## 7. Navigation, input and egress, by destination

Rules that depend on "where did this content come from" are not enforceable: a model can paraphrase. These depend on **where it is going**.

- **Named destinations.** A web origin or app is "named" if the user's own words named it, or the task started on it. They are fixed from the final transcript. An app brought forward early by eager focus is not named by that. The starting origin stops counting as named once the task has operated another app or origin. The destination of input is the origin of the frame that holds the target, not of the page around it.
- **Reached origins.** Following a link is allowed. The new origin is marked "reached through content". On such an origin, text input, downloads and permission prompts are held.
- **Address bar and `open url`.** Held when the destination's registrable domain appears only in observed content. The confirmation shows the full URL.
- **Text into an unnamed destination.** In a model-driven task, typing more than 20 characters in total into that destination during the task, any paste, any autofill selection, any file chooser and any drop into a web origin or app the user did not name is held, showing destination and content.
- **Form submission** is a sink only when the form carries input from the held categories above, or the origin was reached through content. A search on the task's starting site is allowed.
- **Speech correction cannot launder.** Words corrected from on-screen text keep the mark "screen-derived" and never count as user-named ([07-voice.md](07-voice.md#recognition)).

## 8. Confirmations

A confirmation is only as good as what it shows.

- **Built from what the gate reads**, at the moment of the hold: app, window, origin, every recipient address in full with the domain emphasized, attachments, and the body as read back from the field. A reply-to address that differs from the sender, and an address never contacted before, are flagged.
- If something cannot be read, the confirmation says so and shows a live crop of the real window.
- **Model text never stands in for facts.** A model's `confirm` or `say` text, and the reviewer's note, appear in a separate area labelled as coming from the model. A model-written `confirm` directly before a sink line is merged into the gate's confirmation, so the user is asked once.
- **Bound to what was shown.** On approval the gate re-reads the fields. If anything changed, it asks again.
- **Hardware only.** Approval is accepted only from hardware-origin input, checked in the core. It is not a web handler, an IPC method or an MCP method. The approve chord (`mod+shift+enter` by default) and clicks on the panel are read through an input tap that exposes the synthetic-event marker and the OS's injected flag, and that consumes the event. They are never read through the OS hotkey interface, which reports neither. Accessibility actions on OpenDive's own controls from other processes are refused. An input whose origin cannot be verified does not approve. If no approval input can be verified on a platform, or while the OS hides keystrokes, approval is by click only, and if clicks cannot be verified either, held lines are cancelled. Cancel is Escape or a click. Input is ignored for the first half second after the confirmation appears. Plain Enter and Space never approve.
- **Assist previews follow the same rules**, with a different chord (`mod+enter`), so that running a preview and approving a send never share a reflex. A preview shows each line's full text, URL and resolved target. On approval the chunk runs only if the screen has not changed materially since the previewed observation. Otherwise it is previewed again.
- While a confirmation is open, the executor queue is frozen, and the user's own keyboard and mouse use does not count as a takeover.

### Task scopes

One definition, used everywhere:

> A scope is a verb class, in one app, to an explicit set of destinations shown when it is granted, up to a maximum count, for at most five minutes.

- Granted only by hardware input on the confirmation. Never by voice.
- Not offered for Financial, Code execution, Access and persistence, or bulk Destructive actions.
- A destination outside the set, or content containing an address or URL not shown before, falls back to explicit confirmation.
- Adding to the goal does not extend a scope. External-origin goals get no scopes.

## 9. OpenDive protects itself

- Any line whose target, key window or front app is OpenDive, or whose chord is an OpenDive hotkey, is blocked.
- The command bar, confirmations, consent prompts and settings accept only hardware-origin events: unmarked, and not injected by another process where the OS can tell.
- The overlay renders every untrusted string as text, under a strict content policy, and has no ability beyond drawing. Settings and overlay have separate privileges.
- Confirmations and the stop control are drawn in a reserved region with styling the model cannot produce. Annotations cannot overlap it, or cover the element a pending line targets.
- `ask` and `card` content carries a fixed "from the model" frame. An answer to `ask` that looks like a secret is not forwarded.
- The settings window renders every stored or model-derived string (audit entries, skill text, shortcut lines, tool descriptions) as plain text, under a content policy that forbids inline script and remote loads. Its command set cannot arm, approve, or change a safety setting without a hardware confirmation handled in the core.

## 10. Stopping and taking over

### What each gesture does

| Gesture | Available | Budget |
|---|---|---|
| Stop hotkey, or Escape while a task is in progress (thinking, acting or paused) | Always, including when the OS hides keystrokes from event taps, because these are registered as consumed hotkeys for that time. To be verified by spike S15. If it fails, acting pauses while secure input is on | 50 ms from the key event |
| The on-screen stop control, the status item | Always | 50 ms |
| Pressing the talk key | Always | 50 ms, pauses |
| Hardware mouse or keyboard input | Mouse always. Keyboard except while the OS has secure input on | 50 ms, pauses |
| The spoken word "stop" | Only while the microphone is open | 200 ms from the end of the word |

While a task is in progress, the first Escape pauses and is consumed, so it does not also dismiss something in the app underneath. A second within a second ends the task. The stop hotkey, the on-screen stop control and the spoken word "stop" end the task at once.

OpenDive's own marked Escape events, such as the one that cancels a drag, pass through to the app and are not taken as a stop (to verify per platform).

### What makes the budgets real

- **Bounded bursts.** Keyboard input is posted in bursts of at most 16 events or 20 ms, with a cancellation check between bursts. A stop cannot recall events already posted, so the burst size is the bound.
- **Abandonable accessibility calls.** Accessibility messaging has a 250 ms timeout and runs on a thread the stop path can abandon, so a hung app cannot block a stop.
- **Cancellable drags.** On stop or takeover mid-drag, the executor cancels the drag (Escape, return to origin, then release). If it cannot confirm the cancel, it tells the user.
- **Holds expire.** A `hold` releases after two seconds or at the end of the chunk, whichever is first.
- **Liveness.** Every 250 ms the stop listener proves it is receiving events by observing a marked no-op. Two misses pause acting.
- **A guardian process.** A small helper in the same signed bundle holds a pipe to the core. If the core exits or misses its heartbeat, the guardian ends the core if it is still running, then cancels any drag and posts key-up and button-up for everything. It is the one child that keeps event-posting permission (to verify per platform). It accepts no commands and can post only key-up, button-up and a single Escape. Acting pauses if the guardian is not running. Release-all is also posted at every launch and in the crash handler.
- **Elevated windows.** On Windows, hooks do not see input over elevated windows, so acting pauses while one is in the foreground.

### Takeover

- Synthetic events carry a marker. `doctor` posts each event type and verifies the marker survives on this machine, and names known tools that re-post events.
- Takeover requires hardware-origin events where the OS can tell them apart.
- In Ghost mode, input aimed at the window being driven pauses the agent. Other input does not. Ghost never drives the key window.
- On a platform without reliable detection, Drive is unavailable and Assist is used.

### Secure input

Some apps keep the OS's secure-input mode on for long periods. While it is on, keyboard takeover cannot be detected. Consumed hotkeys, the mouse and the on-screen control still stop the agent, and the overlay says that keyboard takeover is unavailable. That the consumed hotkeys fire in this state is an assumption to verify on each OS version (spike S15 in [../plan/03-open-questions.md](../plan/03-open-questions.md#2-technical-unknowns)). Where they do not, acting pauses while secure input is on.

## 11. Handing over to the user

When a step is the user's to do, OpenDive stops and says so. Because that message carries OpenDive's credibility, it states provenance:

- which app owns the prompt, the full origin for a web page, and whether the user named it.
- For a credential or payment prompt on an origin or window reached through observed content: no highlight and no invitation. The message is "I stopped. This page is asking for a password and I did not expect that."

During hand-over, the target window's field values are not indexed and its frames are not kept. Fields the user typed in stay value-suppressed in later observations and masked in later frames. The input monitor records that an event happened, never which key, except for stop gestures.

## 12. Secrets

What is enforced:

- Fields with the OS's secure role are never typed into and never have their value read.
- Fields whose autocomplete hint or label marks a one-time code, card number, security code, key or token are treated the same.
- Sensitive surfaces (section 6) are excluded by default, including a list of URL categories and the browser's own password and security pages. Terminals are code-execution contexts by default.
- A local scanner redacts key-shaped and token-shaped strings from index text before it leaves the machine.

What is not: a password shown in plain text after the user clicks "show", or a secret visible in a document, can still appear in a frame. Section 16's capture limits reduce that. They do not remove it.

## 13. Local interfaces

OpenDive holds powerful permissions, so its own interfaces are a target.

- **Transports and principals.** OpenDive's own signed CLI, MCP shim and bridge host are transports. They carry requests. They are not who is asking. The principal is the process that started the transport, identified by its code signer and path and, for shells and interpreters, its command line. A transport whose parent has gone is refused. Every principal needs the user's consent and a session-limited grant, for `session.say` and `act` alike. A process that connects to the socket directly, without one of the signed transports, is refused.
- **Settings that matter are not in a plain file.** Control mode, excluded apps, capture scope, hooks, tool servers, provider endpoint overrides and HTTP mode are read from the authenticated settings store. `config.toml`, environment variables and registry overrides can make any of them stricter and can never loosen them.
- **External origin.** Goals submitted through the CLI, the socket or MCP have external origin (section 3).
- **What no interface can do:** arm a session, answer a confirmation or an Assist preview, grant a scope or a client grant, change policy, change excluded apps, add hooks or tool servers, change provider endpoints, switch control mode, or turn on HTTP mode. Those are settings-window actions with hardware confirmation.
- **MCP clients.** Consent shows the verified signer and path, not a self-declared name. An act grant lasts for the current armed session, at most 60 minutes. The overlay shows "controlled by" the client while it acts. MCP-origin lines have no user goal, so Notable and above are explicit and no scopes exist. Images need a separate grant, and exclusions, masking and URL trimming apply to them.
- **Transport.** The socket lives in a user-only directory, never a shared temporary one. The client verifies the server before sending its token. On Windows the pipe is created first-instance with an owner-only access list and rejects remote clients. HTTP mode is off by default. When on, it binds to loopback only, validates Host and Origin, takes its token only in a header, rotates it per launch, and is off whenever disarmed. Sign-in redirects use loopback with PKCE and state.
- **Plan routes** are never used for external-origin tasks.

Headless operation for benchmarks, where a script must arm the session, exists only on the virtual platform or when the user starts the daemon with an explicit flag.

## 14. Child processes

Hooks, tool servers, agent CLIs and the inference sidecar run as children of an app that holds capture and control permissions.

- Children are spawned so that they do **not** inherit those OS permissions. The guardian is the single exception (section 10). `doctor` verifies that a child is denied capture and event posting. On a platform where that cannot be guaranteed, hooks and stdio tool servers are disabled.
- Children get an allow-listed environment. Provider keys are never inherited by hooks, tool servers or the sidecar.
- Hook payloads exclude typed text and confirmation contents.
- Agent CLIs follow the launch contract in [06-providers.md](06-providers.md#8-agent-clis): no tools but OpenDive's, no user settings or extensions loaded, an empty working directory, a fresh session per task.
- Ended on disarm.

## 15. Supply chain

| Item | Rule |
|---|---|
| Skills | A skill loads only after the user approves its content, shown raw with non-printing characters visible. A changed file needs approval again. Third-party skill text is observed content |
| Tool servers | Added by the user. Tools default to "has side effects" until the user classifies them. A network-capable tool is External communication for any argument not from the user's words. Tool definitions are pinned by hash. Descriptions are fenced |
| Models | Installed by a digest pinned in the signed registry. User-added models are labelled unverified and limited to Assist until `opendive redteam --model <id>` passes |
| Local model servers | Shown with the listening process, its owner and binary path. A listener not owned by the user is refused. The bundled sidecar listens on a user-only socket or a random port with a token, with no network access |
| Registry updates | Signed, versioned and expiring. They cannot change policy, and cannot add endpoints outside a compiled-in list of hosts without the user approving each |
| App updates | Signed with a key that is kept offline, never as a CI secret. Update metadata carries a version that only increases and an expiry. Automatic install waits 72 hours after publication. An update that changes policy defaults, permissions or endpoints asks first. A second key can revoke the first. Releases get a second approver as soon as the project has one |

An update check sends the current version and platform, and nothing else. It can be turned off.

## 16. Privacy

### What is captured

- **By default, frames contain the windows of the app being operated, plus system chrome.** Other apps' windows are blanked. The set follows the task as it moves between apps. In a model-driven task, moving to an app the request did not name asks first.
- A whole-display view is used only when the task needs it, such as a drag between apps, and an indicator shows on that display.
- `need display` and `need index all` ask the user the first time in a task, unless the request referred to them.
- Notification banners are masked by default.
- URLs in observations and the audit log are trimmed to origin and path. Query strings and fragments are dropped unless a guard needs them.
- Only static menus enter prompts. Dynamic menus such as history and recent files never do.
- Titles of excluded and private windows are removed from window lists.

### Who receives what

The settings screen lists **every** recipient for the active profile: each role, each entry in each chain, the decider, any router.

| Data | Cloud roles | Subscription CLI | Local profile | Live session |
|---|---|---|---|---|
| Microphone audio | No | No | No | **Yes** |
| Request text | Yes | Yes | No | Yes |
| Screen index text | Yes | Yes | No | Yes |
| Screen images | When needed | When needed | No | At the provider's cadence |
| Excluded apps, secret field values | Never | Never | Never | Never |

- Default chains, fallbacks and hedged requests stay within one company. Crossing to another needs opt-in per company. A fallback that would cross mid-task pauses and asks.
- Each plan route shows the vendor's data setting and a link before first use. The local profile and API-key routes are recommended for sensitive work.
- **Pre-staging** sends the front window's observation, with an image when one is due, to the actor's provider when the talk key goes down. That is before a word is said, and it happens even if the request turns out to be a direct command or to name another app. **Speculative start** sends the request text slightly before the sentence is finished. For cloud providers both are off until the user turns them on at a setup prompt that says exactly this. On the local profile nothing leaves the machine, so both are on. Pre-warm sends only the static prompt block.
- `opendive replay` and `events.subscribe` return the timing-trace form. The full audit log is shown only in the app's own activity view.

### What is stored

Two stores, defined in [16-reference.md](16-reference.md#11-records):

- **The audit log** is the user's own record: requests, the full ODL lines including typed text, verdicts, and what each confirmation showed. It is on by default, because a user must be able to see exactly what the agent did. It is a local, user-only file, encrypted at rest with a key held in the OS keychain, excluded from backups, kept for `audit_days`, and never exported or attached to anything automatically. Values from fields recognized as secret never enter it.
- **The timing trace** holds clocks, verbs, target kinds and token counts, with every quoted string replaced by its length. It is the only thing a diagnostics report or a benchmark report includes.
- No screenshots are stored unless the user turns on a debug option, which says so each time a session is armed.
- Agent CLIs run with session persistence off. If that cannot be enforced for a CLI, the data statement says where it stores screenshots.
- No telemetry. Crash reports are opt-in, stack traces only, with messages scrubbed. The diagnostics report lists exactly which fields it includes.
- Memory and shortcuts are local and can be inspected and deleted.

### What stays on when disarmed

The hotkey listener, the IPC socket (which refuses to act), and the update check if enabled. Nothing else.

## 17. Voice

- **Hold to talk is the default**, which is why most audio risks do not arise.
- On partial transcripts, only stop and pause act. One exception: eager focus (`focus window`, or `open app` of an app that is already running, matched on its full name) may run on a stable partial where the preset allows it. It goes through `submit` like any line and does not make that app a named destination.
- Hands-free listening requires a wake word and is a later feature ([07-voice.md](07-voice.md#3-input-modes)). When it exists: while another app is playing audio, only stop and pause are accepted. The microphone signal is compared with the system's output, and matching speech is discarded. In hands-free modes, resume phrases are not accepted. Approval and scope phrases are never accepted by voice in any mode. Speech not addressed to OpenDive is discarded before any storage or network call, and its setup screen says other people may be heard.
- **Tap-to-talk** counts as hands-free listening from the tap until the request ends: the request has user origin because a hardware tap opened it, the playback comparison above applies while it is open, and a second tap or Escape closes it at once.
- Echo cancellation improves quality. It is not relied on as a security control.
- In live sessions the local recognizer runs alongside, and only its hold-to-talk transcript counts as the user's words ([07-voice.md](07-voice.md#7-live-sessions)).

## 18. What remains

Stated plainly, so nobody relies on more than is there.

- **Classification misses things.** Unlabelled, mislabelled or custom controls can be sinks the rules do not recognize. Failing closed and the decider reduce this. They do not eliminate it.
- **Non-sink harm is possible.** A hijacked or mistaken model can still edit the wrong document, change an ordinary setting the user did name, navigate somewhere unhelpful, or waste time and tokens. Caps bound the amount.
- **Reading is not gated.** Whatever is in a frame has already gone to the provider. Capture limits are the control, not the gate.
- **At full speed, watching is not a safeguard.** A highlight shown a few tens of milliseconds before an action is too brief to react to. The safeguards are the gate and the caps. Follow speed is there for people who want to watch.
- **Confirmation fatigue.** If users approve by reflex, confirmations protect little. Scopes, exact content and few prompts are there to keep each one meaningful.
- **Platform dependence.** Several mechanisms here rest on OS behaviour that must be verified per version: consumed hotkeys under secure input, hardware-origin detection for approval input, permission inheritance by children, the guardian keeping its event permission, and marked events passing OpenDive's own hotkeys.
- **Keychain protection differs by platform.** On macOS a keychain item can be limited to the app that made it. On Windows and Linux, any process running as the same user can usually read it, so the authenticated policy, settings and shortcut stores give tamper evidence against other users and casual edits, not against malware already running as the user.
- **Type-ahead has a burst of exposure.** If focus is stolen in the middle of a typing run, up to one burst of 16 key events can land in the wrong place before the executor notices.
- **Label targets can be imitated inside web apps.** In web mail and web chat, the app's own controls and attacker-controlled content live in the same page. The waiting rules in [04-action-language.md](04-action-language.md#8-execution) and the browser bridge's frame origins narrow this. They do not close it.
- **None of this has been tested.** The red-team suite ([13-testing.md](13-testing.md#4-red-team-suite)) is a release gate for that reason.
