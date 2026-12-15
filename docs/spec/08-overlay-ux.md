# Overlay and interaction design

Setup and onboarding are in [14-setup-onboarding.md](14-setup-onboarding.md). This file covers what the user sees and does once OpenDive is running.

## 1. Principles

1. **Always show state.** At any moment the user can tell whether OpenDive is idle, listening, thinking, acting, waiting for them, or paused.
2. **Feedback before results.** Something visible happens within 50 ms of every user action, even when the real work takes longer.
3. **Never in the way.** The overlay passes clicks through, never takes focus, and moves its captions away from the pointer and from the action target.
4. **One way to stop that always works**, shown on screen whenever OpenDive is acting.
5. **Facts come from the app, not from the model.** Anything the user is asked to approve shows what OpenDive itself read from the screen.
6. **Quiet by default.** No sounds, no speech and no cards unless they carry information.

## 2. Surfaces

| Surface | What it is | Takes input? |
|---|---|---|
| **Overlay** | One transparent, always-on-top layer per display. Agent cursor, highlights, captions, annotations | **No.** It ignores the mouse entirely and can never take focus |
| **Control strip** | A small panel in a reserved corner: state, the stop control, and the confirmation when one is open | Yes, mouse and keys. It never takes focus from the app |
| **Command bar** | A small floating text field for typed requests | Yes, while open |
| **Status item** | Menu-bar or tray icon: state, arm and disarm, profile, settings | Yes |
| **Main window** | Settings, onboarding, shortcuts, activity log | Yes. Closed most of the time |

How they are built:

- On macOS the overlay is a **native non-activating panel drawn with Core Animation**. A web view is not used for it: a full-screen transparent web view costs compositing time on every frame, cannot be reliably click-through per region, and would put a web engine on the path of every action highlight.
- The control strip and command bar are small native panels of their own. Keeping them separate from the overlay is what lets the overlay ignore the mouse completely.
- The main window is the only web view. It is loaded when opened and unloaded when closed.
- Every OpenDive surface is excluded from OpenDive's own capture, so nothing it draws feeds back into the model's view. Other apps' screenshots and screen sharing do include the overlay by default, so viewers can see what the agent is doing. A setting hides it from them.

## 3. The agent cursor

A small distinctive pointer drawn on the overlay, separate from the system pointer.

| State | Appearance |
|---|---|
| Idle | Hidden |
| Listening | A ring that pulses with the voice level |
| Thinking | A slow shimmer |
| Planning | Shimmer with a "planning" label, so a longer pause is explained |
| Waiting for the app | A small "waiting for the page" label after 600 ms |
| Acting | Moves to each target, leaves a short fading trail, flashes on click |
| Waiting for the user | Amber, still |
| Paused | Grey, still, with "paused" and how to continue |
| Error | One shake, then a caption |

Rules:

- The real input happens immediately. The cursor animation follows it and never delays it ([04-action-language.md](04-action-language.md#9-pointer-and-typing-mechanics)).
- A line's target is highlighted when the line is parsed, before it executes.
- Keyboard actions show a small keycap near the cursor.
- With reduced motion on, the cursor jumps without a trail.

## 4. Captions

A single strip near the bottom of the display being worked on.

- The user's words appear live as they are recognized, with unstable words dimmed.
- OpenDive's `say` and `ask` lines appear in a second style with a fixed "OpenDive" label. The model cannot produce the styles used by the control strip.
- Captions fade after a few seconds. Recent ones are in the activity log.
- The strip moves if the pointer or the action target is under it.
- An `ask` opens the command bar for a typed answer, or the user holds the talk key and answers aloud.

## 5. Confirmations

Shown in the control strip when the safety gate holds a line. The rules are set in [09-safety-privacy.md](09-safety-privacy.md#8-confirmations). This is how they look.

```
┌──────────────────────────────────────────────────────────┐
│  Send this email?                              Mail      │
│                                                          │
│  To       dana@EXAMPLE.COM                               │
│  Subject  Re: Q3 numbers                                 │
│  Body     Thursday works for me. See you then.           │
│                                                          │
│  ── from the model ──────────────────────────────────    │
│  "Replying to Dana to confirm Thursday."                 │
│                                                          │
│  [ Cancel   esc ]                  [ Send   ⌘ ⇧ ↩ ]      │
└──────────────────────────────────────────────────────────┘
```

| Part | Rule |
|---|---|
| Title and fields | Built by OpenDive from what the gate read in the real window: app, every recipient in full with the domain emphasized, attachments, body. If a field could not be read, the panel says so and shows a live crop of the window |
| Flags | A recipient never contacted before, a reply-to that differs from the sender, or a destination the user did not name, is marked |
| "From the model" | The model's own `confirm` text, if any, in a separate labelled area. It never replaces the fields |
| Approve | `mod+shift+enter`, or a real click on the button. Plain Enter and Space do nothing. The key and the click are read through an input tap that can tell hardware input from injected input, and an input that cannot be verified does not approve |
| Cancel | Escape, or a click |
| Guard time | Input is ignored for the first half second, so a keystroke already on its way cannot approve |
| Voice | Cannot approve. "Cancel" by voice is accepted, since it only reduces what happens |

The three kinds:

| Kind | Used for | Behaviour |
|---|---|---|
| **Explicit** | Sending, deleting, buying, running a command, changing access, and anything uncertain | Waits for the user. No timeout |
| **Countdown** | A notable action the user asked for by direct command, such as closing a window with unsaved changes | Proceeds after three seconds unless cancelled |
| **Blocked** | Passwords, payment fields, OS permission prompts | Explains that this step is the user's, and waits for them to do it |

While a confirmation is open, nothing else executes, and the user's own typing and mouse use do not count as a takeover.

**Scopes.** For some classes the panel offers a second approve button: "Send, and allow replies to dana@example.com for this task". A scope is always one kind of action, in one app, to the destinations listed on the button, for a limited count and at most five minutes. It is granted only by a key or a click.

## 6. Assist mode

In Assist, a model-written chunk is previewed before anything runs.

- The chunk's targets are highlighted and numbered on the overlay.
- The control strip lists every line with its full text, URL and resolved target: "1. Click Compose (toolbar button). 2. Type: Thursday works for me. See you then. 3. Press Send". Nothing that will be typed or opened is summarized away.
- `mod+enter` runs the chunk. Escape discards it. This chord is deliberately different from the one that approves a send or a delete, so running a preview never trains the reflex that confirmations depend on.
- If the screen changed materially between the preview and the approval, the chunk is not run. It is previewed again against the new screen.
- Lines that the gate would hold still get their own confirmation when reached.
- Direct commands run at once in Assist. They are the user's own words and no model was involved.

Assist is the default for model-driven tasks until the real-model red-team suite has passed for the model in use ([09-safety-privacy.md](09-safety-privacy.md#1-what-opendive-promises)). Drive, where chunks run without a preview, is a one-click choice in settings for models in a shipped chain, labelled as a preview feature until then. A model the user added is limited to Assist until `opendive redteam --model <id>` passes.

## 7. Annotations

Used in Show mode, and whenever the model wants to point something out.

| Element | Use |
|---|---|
| Circle, box, arrow | Mark a target or a path |
| Note | A short label anchored to a target |
| Card | A floating panel with text: a summary, a list, a result |

- All model-supplied text is drawn as plain text. Cards allow a small set of formatting marks (bold, lists, code). There are no links, scripts, images or network access.
- Annotations cannot be drawn over the control strip, or over the element a pending line targets.
- A card carries a fixed "from the model" frame.

## 8. Show mode

OpenDive draws and explains but sends no input. The user performs the steps.

- Each step is annotated: "Click Insert, then PivotTable".
- When the user does it, OpenDive sees the change and annotates the next step.
- A wrong click gets a correction, not a takeover.

This is the teaching mode, and the safe way to try OpenDive on a real task.

## 9. Controls

| Control | Default | Notes |
|---|---|---|
| Talk | Hold Right Option on macOS, Right Control elsewhere | Hold to talk. Pressing it while OpenDive acts pauses at once |
| Command bar | Double-tap the talk key | Typed requests |
| Pause, then stop | Escape while a task is in progress. A second Escape within a second ends the task | The first Escape is consumed, so it does not also close something in the app |
| Stop, alternative | `ctrl+shift+esc` on macOS, configurable. Ends the task at once | Registered with the OS, so it works even when keystrokes are hidden from event monitoring (to be verified by spike S15. If it fails, acting pauses while secure input is on) |
| Stop, on screen | The control strip and the status item | Always present while acting |
| Take over | Move the mouse or type | Pauses. "Continue" on the strip, or by voice, resumes |
| Approve a confirmation | `mod+shift+enter`, or a click | Active only while a confirmation is open |
| Run an Assist preview | `mod+enter`, or a click | Active only while a preview is open |
| Cancel either | Escape, or a click | |
| Arm, disarm | Status item, or `ctrl+alt+a` | Disarmed means no capture, no microphone and no model traffic |

If a default key is taken by another app, setup detects the conflict and offers alternatives.

## 10. Settings

Progressive disclosure: the first screen has only what most people change.

| Level | Contents |
|---|---|
| **Basics** | Profile, preset, talk key, control mode, follow speed, spoken replies |
| **Privacy and safety** | Excluded apps, capture scope, confirmation rules, audit log retention, what each provider receives |
| **Models** | Per-role chains, keys and sign-ins, local model downloads, auto-tune results |
| **Shortcuts and skills** | Saved shortcuts, installed skills |
| **Advanced** | Speculation settings, chunk caps, image size, experimental flags, diagnostics |

**Follow speed** is one slider from "watch every step" to "fastest". It only adds delay between actions for people who want to follow along. The default is fastest.

## 11. Activity log

A per-session list: what was asked, what was done, what was confirmed or blocked, and how long each step took. Each entry expands to its ODL lines and timings. It is the user's view of the audit log ([16-reference.md](16-reference.md#11-records)), and is where someone checks what the agent did while they looked away.

After a task that changed files, the log entry lists each file operation with an "undo" where the OS allows one.

## 12. Accessibility of OpenDive itself

- Every control is reachable by keyboard, and every request can be typed instead of spoken.
- Tap-to-talk exists for people who cannot hold a key ([07-voice.md](07-voice.md#3-input-modes)).
- Captions respect the system text size and contrast settings.
- State is never shown by colour alone.
- Motion can be reduced.
- Optional sound cues mark state changes, for people who cannot watch the overlay.
- The control strip and main window expose proper accessibility labels, so a screen reader announces confirmations. Approving still takes the key chord or a real click: accessibility actions sent to the approve control by another process are refused. People who use switch or voice control to click are served by the click path, which those tools drive as hardware-level events (to verify per platform).

## 13. Budget

| Item | Budget |
|---|---|
| Overlay update after a core event | One display refresh |
| Overlay CPU while idle | Under 0.5% of a core. Nothing is redrawn when nothing changes |
| Effect on the action path | None. The executor never waits for any surface |
| Main window | Not loaded until opened |
