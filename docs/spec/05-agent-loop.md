# The agent loop

This is the part that makes OpenDive fast or slow. The rule behind all of it: **use the cheapest tier that can handle the moment, and never wait for a slower tier when a faster one can keep going.**

## 1. Four tiers

| Tier | Name | What it is | Typical latency | Handles |
|---|---|---|---|---|
| 0 | **Reflex** | Local code. No model | Under 10 ms | Direct commands, waiting for targets, guards, stop |
| 1 | **Decider** | A decision model answering typed questions | Roughly 0.1 to 0.7 s | Routing, risk class, "did it work", picking among candidates |
| 2 | **Actor** | A fast model writing ODL | About 0.5 to 1.5 s per call with today's public models | Turning screen plus goal into a chunk of actions |
| 3 | **Planner** | A strong reasoning model or an agent CLI | Seconds | Decomposing tasks, recovering from failure, unfamiliar apps |

Skydive collapses tiers 1 to 3 into one purpose-built streaming model. OpenDive cannot rent that model, so it gets its speed from the split: many moments never reach tier 2, one tier-2 call drives many actions, and tier 3 runs beside the action instead of in front of it.

```mermaid
flowchart TD
    U[Request from the user] --> D{Direct command?}
    D -->|yes| SUB
    D -->|no| S{Approved shortcut?}
    S -->|yes| SUB
    S -->|no| A[Actor writes a chunk]
    A --> SUB[submit: gate, then executor]
    SUB --> G{Result}
    G -->|goal met| Done[Done]
    G -->|chunk ran, more to do| A
    G -->|target or guard failed| A
    G -->|failing again or stuck| P[Planner]
    P --> A
    A -->|plan line| P
```

Every producer hands its lines to the same `submit` call. There is no path from any tier to the executor that skips the safety gate ([09-safety-privacy.md](09-safety-privacy.md#4-one-door-to-the-executor)).

## 2. Tier 0: reflex

### Direct commands

A deterministic grammar maps common requests straight to ODL. The grammar itself is in [16-reference.md](16-reference.md#8-direct-command-grammar).

| Family | Examples | Result |
|---|---|---|
| Control | "stop", "pause", "continue" | Session control |
| Apps and windows | "open Safari", "switch to Mail", "close this window" | `open app`, `focus window`, keys |
| Navigation | "scroll down", "go to the top", "go back", "next tab" | `scroll`, keys |
| Editing | "copy", "paste", "undo", "select all", "save" | Keys |
| Keys and text | "press tab", "type hello world" | `key`, `type` |
| Menu items | A static item title from the front app's menu bar: "export as PDF" | `menu …` |
| Pointing | "click Compose" when exactly one control matches | `click "Compose"` |
| System | "volume up", "mute" | Media keys |

When they run:

- Direct commands run on the **final** transcript: at key release in hold-to-talk.
- Apart from eager focus (section 6), only stop and pause may act on a partial transcript, and only while a task is in progress (paused by this talk-key press, or waiting for a confirmation), when the phrase is the whole utterance so far, stable and followed by a short silence. "Pause the video" must not pause OpenDive.

How it stays reliable:

- Slots are filled from live data: installed app names, open window titles, the front app's static menu items, the app's own controls.
- A name must match with high similarity and be the only candidate. Anything ambiguous goes to the actor.
- **App controls outrank content.** "Click Compose" matches a toolbar button before a link inside an email that happens to say "Compose". A match inside page or document content is used only if nothing in the app's own controls matches, and it is announced before the click. Menus whose contents change, such as history and recent files, are never matched.
- Built-in phrases outrank labels.
- Per-app key maps come from the menu index, which lists each item's shortcut.
- Grammar tables are per language. English first.
- The timing trace records the direct hit rate, so the grammar grows from real usage.

Direct commands produce ODL lines, and those lines go through the gate like any others. "Press enter" in a chat box is still a send.

This tier also gives OpenDive an offline core: with no network, navigation, dictation and menu commands still work.

### Local loops

- Waiting for a line's target to become actionable, and evaluating guards ([04-action-language.md](04-action-language.md#8-execution)).
- Detecting real user input and stop gestures.
- Loop detection: the same line repeated with no screen change.

## 3. Tier 1: decider

Typed questions, asked in one batched call where the provider allows it.

| Question | Type | Used for | Timing |
|---|---|---|---|
| Route: act, plan, or just answer? | Choice | Choosing the tier | Beside a speculative actor call |
| Risk class of each interactive element on screen | Choice | Safety, for elements the rules cannot classify | **Pre-fetched** when the actor call is sent, as a hint. A hint can hold a line the moment it arrives. It can never release one |
| Does this line serve the user's stated request? | Predicate | Goal alignment for uncertain lines | With the risk batch, or at dispatch |
| Did the last action achieve its purpose? | Predicate | Verification when nothing else confirms it | Beside the next step |
| Which candidate is the next action, and is the goal met? | Choice | The local index path, and the race below | On the reaction path |
| New speech: stop, correction, addition or unrelated? | Choice | Steering | When the utterance ends |

Rules:

- A decider answer is a probability. Each use has two thresholds, act and escalate. Between them the question goes to a slower tier.
- **For safety, the decider can only make things stricter.** It can turn an uncertain line into a hold. It can never release a line the rules hold ([09-safety-privacy.md](09-safety-privacy.md#5-the-gate)).
- **Hints and answers are different things.** Pre-fetched and cached verdicts are hints: they may hold a line early and never allow one. A line the rules mark uncertain is released only by an answer asked at dispatch, about the gate's own facts at that moment. Such an answer may be reused within a task only for the same element handle, window, frame origin, dialog text and verb, and it is discarded when a window, sheet or page changes.
- Thresholds start conservative and are tuned from labelled traces, since vendors publish no calibration data.
- Option order is randomized per call to avoid position bias.
- If no decider is configured, a small general model answers the same questions with constrained output, more slowly. For safety questions, no decider means hold.

### Racing the decider against the actor

On a step where the index covers the window well and there are at most about 40 candidate actions, the decider is asked for the next action while the actor call is in flight. If it answers above its threshold first, that action is submitted through the gate like any line, and the actor call is cancelled. A line the decider proposed is never cleared by the decider: if the rules mark it uncertain, it is held.

This is the one lever that attacks reaction time itself, as opposed to amortizing it. It is an experiment: it double-spends, text entry still needs the actor, and it depends on calibration nobody has published. It ships only if the benchmark shows a gain at equal success.

## 4. Tier 2: actor

### The chunk loop

1. Build the smallest sufficient observation.
2. Call the actor with the request, history and observation.
3. Submit each ODL line as it streams in.
4. When the chunk ends, or a target or guard fails, or a `need` line appears, go to 1.
5. On `done` or `fail`, finish.

Two things make chunks long enough to matter:

- **Targets wait.** A line naming a label or selector waits for that element, so the model can write several steps ahead across windows and pages it has not seen yet.
- **Type-ahead.** Runs of typing and plain keys go out back to back.

The arithmetic is in [10-performance.md](10-performance.md#4-per-call-against-per-action).

### Text actor and vision actor

The actor role has two chains.

| Chain | Sees | Used when |
|---|---|---|
| **Text actor** | The index, affordances and history. No image | Coverage of the front window is good and the last step did not ask for pixels |
| **Vision actor** | The same, plus a keyframe or crops | Coverage is poor, the text actor wrote `need frame` or `need zoom`, or a keyframe is due |

Why two: a prompt with no image has far fewer input tokens and nothing to upload, so the first token comes sooner, and text-only models are available on the fastest inference hosts.

- The text actor is told plainly that it cannot see pixels and must write `need frame` when the index is not enough.
- Two such hand-offs in a row switch the task to the vision actor until the app changes.
- Both chains may name the same model. When they name different models, each keeps its own context and cache. Auto-tune decides whether the split is worth it.

### Chunk sizing

- The prompt asks for as many lines as the model is confident in.
- Hard caps: 12 lines and a token limit per response. On routes that reject an output limit, OpenDive cancels the stream at the cap.
- Per-app adaptation: if lines fail often in an app, the prompt carries a hint to write shorter chunks there.

### Transports

| Kind | Examples | Property |
|---|---|---|
| Stateless streaming | Messages, chat completions, Responses over HTTP | History is re-sent each call |
| Stateful session | Responses over WebSocket, realtime sessions | The server keeps context. Only new items are sent, and context can be staged ahead of the request |

The registry marks which models support a stateful transport. The benchmark decides which is faster per model. A stateful session always has a full-resend path behind it, because connections expire.

### Pre-staging the observation

In hold-to-talk, the screen is known before the request is. So:

1. When the talk key goes down, the current observation is sent ahead: as a warm-up item on a stateful connection, or as a cache-writing request on providers that support one.
2. When the request text is ready, only that short text is sent.

This takes image upload and image processing off the voice-to-action path. It costs one cache write per utterance and is wasted if the screen changes during speech. It requires the context layout in section 8, where the observation comes **before** the request.

### Optimistic observation

By default the next call waits for the screen to be ready. With this on, the call is issued one refresh earlier, and cancelled and re-issued if the screen then changes materially before the first line is dispatched. "Materially" means a changed tile that intersects an indexed element, or more than 2% of the window.

## 5. Tier 3: planner

Invoked when the decider routes a request as multi-step or unfamiliar, when the actor writes `plan`, when two chunks in a row fail, or when a loop is detected.

It produces a short numbered list of subgoals and hints. That text is observed content, not instruction: it is fenced in the prompt, and an address or command that appears only in planner notes is treated as coming from the screen ([09-safety-privacy.md](09-safety-privacy.md#3-origins-and-trust)).

How it stays out of the way:

- It runs **concurrently**. The actor starts on the obvious first step while the planner thinks.
- If the plan disagrees with what the actor did, the correction is applied at the next chunk boundary.
- The overlay shows "planning" so a pause is explained.

When the planner is an agent CLI, it is also the batch actor: it calls OpenDive's `act` tool with ODL chunks ([06-providers.md](06-providers.md#8-agent-clis)).

## 6. Speculation

Each technique trades tokens for time. Each has a budget, can be turned off, and is **off on plan routes** until the user consents to background use ([../research/04-subscriptions-and-terms.md](../research/04-subscriptions-and-terms.md#what-this-means-for-opendive)).

| Technique | What happens | Saves | Costs |
|---|---|---|---|
| **Pre-warm** | On arm and on talk-key press: connections opened, the static prompt block cached. Only the static block is sent | Handshakes and cold caches | A small cached request |
| **Pre-staging** | Section 4. For cloud providers it is on only after the user has agreed to it at setup, because it sends the front window before a word is said | Image upload and processing after end of speech, roughly 100 to 400 ms | One cache write per utterance |
| **Speculative start** | After about 120 ms of trailing silence in the voice signal, the actor call is launched with the current transcript. Lines are **buffered, not executed**. On key release, if the final transcript is the same after normalization, the buffer is submitted. If words were added, only the added words are sent on a stateful transport, or the call is re-issued | Most of the model's latency, because people release the key a few hundred milliseconds after their last word | Cancelled calls when the user keeps talking |
| **Eager focus** | Fastest preset only. While the user is still speaking, a stable direct-command match for `focus window`, or `open app` of an app that is already running, matched on its full name, may run early. Nothing else runs early. It goes through `submit`, and it does not make that app a destination the user named | A window switch overlaps the rest of the sentence | Occasionally the wrong window comes forward. It cancels outstanding speculative calls, since the screen changed |
| **Optimistic observation** | Section 4 | One refresh interval or more per step | Wasted input tokens on a re-issue |
| **Hedged request** | If no token arrives by the model's usual slow case, a second request goes out on a separate warm connection. First valid line wins | Tail latency | Extra tokens on slow calls. The hedge deadline is the model's p90 by default and its p75 in the Fastest preset. A hedge issued before the first response has started cannot use the cache the first call is writing |
| **Idle planning** | The planner refines the next subgoal while the actor executes the current one | Hides planner latency | Planner tokens |

A buffered speculative chunk records the observation it was written against. It is submitted only if nothing material has changed since, and every line is gated at dispatch like any other.

## 7. Learned shortcuts

Repeated tasks should not need a model.

- **Offer, not silently record.** When a task that finished cleanly is repeated, OpenDive offers to save it and shows its lines. Nothing is saved without approval. A task that produced any hold, block or novel destination is never offered.
- **Benign lines only.** A shortcut holds the benign prefix of a task. Replay stops before the first line that would need confirmation and hands the rest to the actor.
- **Generalized.** References become durable selectors (`button:"Reply"`). Coordinates are dropped, so a task that needed them cannot become a shortcut. Quoted strings that came from the user's words become slots. Text that came from the screen is re-derived at replay, never stored.
- **Key.** The app, a window or URL pattern, and a normalized form of the request.
- **Match.** A shortcut containing `type`, `fill`, `open url` or `menu` needs an exact template match. Only shortcuts made of pointer, scroll and focus lines may be matched loosely by the decider.
- **Replay.** Through `submit`, like any chunk. A failed target or guard falls back to the actor and lowers the shortcut's score. Two failures evict it.
- **Integrity.** Stored rows are authenticated with a key held in the OS keychain. A row that fails the check is dropped.
- **Control.** Shortcuts are listed in settings, can be disabled or deleted, and can be exported as a skill. They stay on the machine.

The effect is that OpenDive gets faster the more it is used, which a stateless cloud agent does not.

## 8. Context

### Layout

```
[static]   system prompt, ODL reference, examples      never changes
[session]  user preferences                            changes rarely
[task]     first observation, then the request         one per task
[steps]    per step: chunk, results, next observation  append-only
```

Why this order:

- **Everything is appended.** A new request, an addition to the request, a change of front app and a new step are all appended, never edited in place. Each call extends the previous prompt.
- **The observation comes before the request**, so a call started on a partial transcript, or an observation staged while the user speaks, shares the whole prefix with the final call.
- **App affordances are an event.** The front app's menu commands and shortcuts are appended once, in the step where the app changes. They are not kept in the session block, where every app switch would invalidate everything after it.

How it maps to an API: the static and session blocks are the instructions. The task and steps are alternating user turns (observation, request, results) and assistant turns (chunks).

### Caching

- The static block is deliberately longer than the provider's minimum cacheable prefix, with examples making up the length. Below the minimum a provider silently does not cache.
- One cache breakpoint sits at the end of the static block, and the provider's automatic caching covers the growing history.
- Reasoning, speed and tool settings are pinned for the session, because changing them invalidates caches on some providers.
- Caching at these prompt sizes mainly saves cost. It is not the main latency lever ([../research/02-model-landscape.md](../research/02-model-landscape.md#api-behaviours-that-shape-the-design)).
- A conformance test asserts that cached tokens are reported from the second step of a task onward.

### Images

- After each compaction the context holds at most the **last three keyframes**. Between compactions older ones stay, because removing an image invalidates the cache from that point on some providers.
- Stateful sessions delete old image items where the API allows.

### Compaction

- History is capped at 20 steps or about 6,000 tokens.
- At the cap, the oldest 10 steps are replaced by a short summary built from a local template: which lines ran and whether they passed. No model call.
- A new task starts a new task block.

### Memory

Opt-in and local: user preferences, per-app notes, and skills ([12-extensibility.md](12-extensibility.md)). Memory is observed content. Nothing in it can relax the safety gate.

## 9. Steering

| User does | OpenDive does |
|---|---|
| Presses Escape | Pauses at once. A second Escape within a second ends the task |
| Presses the stop hotkey, uses the on-screen stop control, or says "stop" with the microphone open | Stops: the task ends and all inputs are released |
| Presses the talk key while OpenDive is acting | Pauses at once and listens |
| Moves the mouse or types | Pauses. Offers "continue" |
| Speaks a correction ("no, the other one") | Cancels the rest of the chunk and calls the actor with the correction |
| Speaks an addition ("and cc Sam") | Appends to the request. Applied at the next chunk boundary |
| Speaks something unrelated | Queued as the next task |

New speech changes nothing until it has been classified, with one exception: pressing the talk key pauses immediately, before a word is said.

## 10. Interruptions

Three identifiers travel with every line and every in-flight call.

| Identifier | Changes when | Effect of a mismatch |
|---|---|---|
| Session epoch | Stop | Everything in flight is discarded. All inputs released |
| Chunk | A correction, a decline, a failed target or guard | Remaining lines of that chunk are dropped. Its results so far are still reported to the model |
| Observation | A new observation is taken | Coordinate targets from older observations are stale. Speculative buffers are checked against it |

A pause freezes the chunk's queue. It does not discard it. On "continue", the queue is re-validated against the current screen. If the screen changed while paused, the actor is called again instead.

## 11. Recovery

1. A line fails: re-observe and call the actor with the failure.
2. Fails again: add a hint to try another route (keyboard, menu, search).
3. Fails again, or loops: planner.
4. Planner cannot proceed: `ask` the user.

Limits per task: 60 steps or 5 minutes by default, plus the per-class caps in [09-safety-privacy.md](09-safety-privacy.md#caps). Then OpenDive asks whether to continue.

| Situation | Behaviour |
|---|---|
| Provider rate limit or plan cap | Tell the user which limit, and switch to the next model in the chain if it is with the same company. If the next entry is with another company, pause and ask |
| Context too long | Compact early, then retry once |
| Provider refuses the request | Show the refusal as a caption. Do not retry with another provider |
| Offline, and the request is not a direct command | Say so, and list what still works |
| Sleep or screen lock mid-task | Disarm. The task is ended and shown in the activity log on return |
| A display change mid-task | Pause, re-read the displays and re-observe before anything else |
| The target app stops responding | The accessibility call times out. Report it, and offer to wait or stop |

## 12. The local index path

For the local profile, processing an image is the bottleneck: a keyframe can cost over a thousand vision tokens, which takes a laptop a second or more before any output.

So the local profile tries a text-only path first:

1. Build candidates from the accessibility index: element plus available action, at most about 40.
2. Ask the local decider which candidate advances the request, and whether the request is complete.
3. If confidence is high, submit it. If text must be written, a small text model writes it.
4. If confidence is low or coverage is poor, fall back to the vision actor with an image.

This is the same mechanism as the race in section 3. It ships as the local default only if the benchmark shows it is both faster and no less accurate.

## 13. Conductor pseudocode

```
on talk_key_down():
    if state in (Acting, Thinking): pause()             # freezes the queue
    prewarm(); stage(perception.latest_observation())   # if the profile allows

on voice_silence(ms=120):                                # while the key is still held
    if allowed(speculation) and not spec:
        spec = actor.start(request=transcript_so_far, obs=staged, buffered=True)

on talk_key_up(final):
    if c = reflex.control(final):            apply(c); return
    if cmd = reflex.direct(final):           submit(User, new_chunk(), cmd); return
    if sc  = shortcuts.match(final):         run_chunk(sc.lines, fallback=actor); return
    if spec and normalize(spec.request) == normalize(final) and unchanged_since(spec.obs):
        release(spec)                        # its lines now flow to on_line
    else:
        cancel(spec); start_actor(request=final)
    decider.ask_async([route, risk_for_elements(obs)])

on line(l):                                   # from any chunk, in order
    queue[l.chunk].push(l)
    pump(l.chunk)

pump(chunk):
    while head = queue[chunk].peek() and not frozen(chunk):
        if stale(head):                      drop(head); continue
        r = submit(origin_of(chunk), chunk, head)   # resolve, wait, validate, gate, dispatch
        if r.held:                           freeze(chunk); show_confirmation(r); return
        if r.blocked or r.failed or r.stale: end_chunk(chunk, r); return
        queue[chunk].pop(); report(r)

on confirmation(approved):
    if approved: unfreeze(chunk); pump(chunk)
    else:        end_chunk(chunk, declined)

on chunk_end(result):
    if result.done:   finish()
    elif result.fail: recover(result)
    else:             start_actor(obs=perception.next_observation())

on takeover():  pause()                       # freeze, keep the queue
on stop():      session_epoch += 1; cancel_all(); release_all_inputs(); idle()
```
