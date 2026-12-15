# ODL: the action language

ODL (OpenDive Lines) is how every producer tells OpenDive what to do: models, direct commands, learned shortcuts, the CLI and MCP clients. One command per line, plain text.

The exact prompt, the worked example, the role list and the key table are in [16-reference.md](16-reference.md), which is the normative file for formats. This file defines the language and how it executes.

## 1. Why a custom language

| Need | How ODL meets it |
|---|---|
| Few output tokens | `click @e17` is about 4 tokens. The same action as a JSON tool call is 30 to 60. On a model writing 100 to 200 tokens a second that saves 150 to 500 ms on the first action. On hosts writing over 1,000 a second the saving is about 30 ms |
| Execute while the model is still writing | A line is complete at its newline. Nothing later can change its meaning |
| Works with every provider | Any model that can write text can write ODL. Native tool formats are translated at the adapter |
| Cheap safety classification | The verb and target are enough to classify most lines without a model |
| Targets that wait | A line that names an element waits for that element, so chunks survive screen transitions |
| Local verification | Guards are part of the language |

Skydive is reported to use a newline-delimited command language too ([../research/01-skydive.md](../research/01-skydive.md#third-party-static-analysis-unverified)). ODL is designed independently from public needs and does not copy that format.

## 2. A taste

```
click "Compose"
fill "To" "dana@example.com"
fill "Subject" "Thursday"
```

Three lines from one model call. `"To"` and `"Subject"` did not exist when the model looked at the screen. Each line waits for its own target to appear and become usable, so no guard or pause is needed between them. A full exchange is in [16-reference.md](16-reference.md#3-one-exchange).

## 3. Lexical rules

- UTF-8. One command per line.
- The lexer is tolerant of how models really write: `\r` is stripped, runs of spaces outside strings collapse to one, code-fence lines and leading list markers such as `1. ` or `- ` are ignored, blank lines and comment-only lines are skipped.
- **End of stream counts as a newline** when the response stopped normally. A partial last line is discarded only on a token-limit stop, a cancel or a transport error.
- Strings are double-quoted with `\"`, `\\`, `\n` and `\t` escapes.
- `#` after a space starts a comment to end of line.
- A trailing ` !` on an input command means "do not wait after this".
- An unknown verb is an error for that line. The chunk stops and the error is reported to the model. `tool` and `repeat` are reserved for later versions and report "reserved".

## 4. Targets

| Form | Example | Resolution |
|---|---|---|
| Element reference | `@e17` | The element introduced by an observation in this task. Valid only while its handle is alive and its role and label still match |
| Reference with offset | `@e17+40,0` | Offset in points from the element's centre |
| Label | `"Compose"` | Matched live against element labels in the front window's own controls first, then page or document content, then on-screen text. Exactly one match is required |
| Selector | `button:"Send"` | A role plus a label. Unambiguous where a bare label is not, and durable across sessions |
| Coordinates | `640 412` | Converted from the model space of the observation the chunk answers |
| Special | `@focus`, `@pointer` | The focused element. The pointer position |

Preference order for models, stated in the prompt: reference, then selector or label, then coordinates. The first three are resolved live and cannot miss by a few pixels.

In the tables below, `T` is any target and `E` is an element target: any form except coordinates.

## 5. Commands

### Pointer

| Command | Meaning |
|---|---|
| `click T [MODS]` | Left click, optionally with modifiers held: `click @e5 shift+cmd` |
| `dclick T [MODS]`, `rclick T [MODS]`, `mclick T [MODS]` | Double, right, middle click |
| `move T` | Move the pointer |
| `drag T -> T` | Press at the first target, move, release at the second |
| `scroll T up\|down\|left\|right [N]` | Scroll at the target. N is in lines, default 3 |
| `scroll T dx=N dy=N` | Scroll by points |

### Keyboard and text

| Command | Meaning |
|---|---|
| `key CHORD [CHORD …]` | Press chords in order: `key mod+a backspace` |
| `hold CHORD`, `release CHORD` | Keep keys down across other commands. A hold releases itself after two seconds or at the end of the chunk |
| `type "text"` | Enter text at the current focus |
| `fill E "text"` | Focus the field, replace its content with the text, and verify it |
| `paste "text"` | Enter text through the clipboard. Used only when `fill` and `type` cannot do the job |

`type` never presses Enter or Tab. A `\n` or `\t` inside its string splits the line into `type` and `key enter` or `key tab` lines, and each is judged by the safety gate separately. This matters because Enter sends in many apps.

Key names are in [16-reference.md](16-reference.md#5-key-names). `mod` means Command on macOS and Control elsewhere.

### Semantic fast paths

These skip the GUI. They are faster and cannot mis-click.

| Command | Meaning |
|---|---|
| `open app "Name"` | Launch or bring forward an application |
| `open url "https://…"` | Open a web address in the default browser. `http` and `https` only |
| `open file "path"` | Open a file with its default app |
| `focus window "Title"` | Bring a window forward by title match |
| `menu "File" > "Export" > "PDF…"` | Invoke a menu item by path, without opening the menus visually |
| `press E` | Perform the element's default accessibility action |

### Guards and flow

| Command | Meaning |
|---|---|
| `expect text "…" [in E] [within MS]` | The text appears, or is in a region that changed since the previous action |
| `expect gone "…" [in E] [within MS]` | The text disappears |
| `expect changed [x y w h] [within MS]` | The region, or the window if omitted, changes |
| `expect E.PROP [VALUE] [within MS]` | An element property holds. `exists`, `focused` and `enabled` take `true` or `false`, default `true`. `value` takes a string. `role` takes a role name |
| `expect app "Name" [within MS]` | The named app is frontmost |
| `wait MS` | Fixed delay. Discouraged |

`within` defaults to 1,500 ms and may be at most 120,000. Guards are evaluated against the baseline described in [03-perception.md](03-perception.md#5-guards-and-the-baseline), so text that was already on screen does not satisfy `expect text`.

A failed guard stops the chunk. The actor is called again with what failed and a fresh observation.

Most steps need no guard, because the next line's own target is the check. Guards are for three cases: before keys that go to "whatever has focus" after the screen changed, to confirm the final result, and to wait for something slow.

### Requests to perception

| Command | Meaning |
|---|---|
| `need frame` | Send a fresh keyframe with the next observation |
| `need zoom x y w h` | Send that region at full resolution |
| `need index [menu\|all]` | Send a wider accessibility snapshot |
| `need display N` | Switch the observed display |

A `need` line ends the chunk and triggers the next model call immediately.

### Talking to the user

| Command | Meaning |
|---|---|
| `say "text"` | Caption on the overlay, spoken if speech output is on |
| `ask "question?"` | Ask and wait for the user's answer |
| `confirm "question?"` | Ask for approval before the next line |

The safety gate holds risky lines whether or not the model writes `confirm`. A `confirm` directly before a held line is merged into that one confirmation ([09-safety-privacy.md](09-safety-privacy.md#8-confirmations)).

### Overlay

| Command | Meaning |
|---|---|
| `note T "text"` | A label anchored to a target |
| `circle T`, `arrow T -> T`, `box x y w h` | Annotations |
| `card "markdown"` | A floating card with formatted text |
| `clear` | Remove annotations |

### Control

| Command | Meaning |
|---|---|
| `done ["summary"]` | The goal is met |
| `fail ["reason"]` | The goal cannot be met |
| `plan ["what is needed"]` | Hand the problem to the planner tier |

## 6. Grammar

```ebnf
response = { line "\n" } [ line ] ;
line     = [ command ] [ " #" text ] ;
command  = input [ " !" ] | guard | request | talk | overlay | control ;

input    = pointer | keys | text_cmd | semantic ;
pointer  = ( "click" | "dclick" | "rclick" | "mclick" ) " " target [ " " mods ]
         | "move " target
         | "drag " target " -> " target
         | "scroll " target " " ( dir [ " " int ] | deltas ) ;
mods     = modname { "+" modname } ;
modname  = "cmd" | "ctrl" | "alt" | "shift" | "mod" ;
dir      = "up" | "down" | "left" | "right" ;
deltas   = "dx=" sint [ " dy=" sint ] | "dy=" sint ;

target   = element | int " " int ;
element  = ref | string | selector ;
ref      = "@e" int [ ( "+" | "-" ) int "," sint ] | "@focus" | "@pointer" ;
selector = role ":" string ;

keys     = "key " chord { " " chord } | "hold " chord | "release " chord ;
chord    = { modname "+" } keyname ;
text_cmd = ( "type " | "paste " ) string | "fill " element " " string ;
semantic = "open " ( "app " | "url " | "file " ) string
         | "focus window " string
         | "menu " string { " > " string }
         | "press " element ;

guard    = "expect " condition [ " within " int ] | "wait " int ;
condition= "changed" [ " " rect ]
         | ( "text " | "gone " ) string [ " in " element ]
         | "app " string
         | element "." prop [ " " value ] ;
prop     = "exists" | "focused" | "enabled" | "value" | "role" ;
value    = "true" | "false" | string | role ;

request  = "need " ( "frame" | "zoom " rect | "index" [ " menu" | " all" ] | "display " int ) ;
talk     = ( "say " | "ask " | "confirm " ) string ;
overlay  = "note " target " " string | "circle " target | "arrow " target " -> " target
         | "box " rect | "card " string | "clear" ;
control  = ( "done" | "fail" | "plan" ) [ " " string ] ;

rect     = int " " int " " int " " int ;
string   = '"' { char | escape } '"' ;
escape   = "\" ( '"' | "\" | "n" | "t" ) ;
int      = digit { digit } ;
sint     = [ "-" ] int ;
```

`keyname` and `role` are the closed lists in [16-reference.md](16-reference.md). Punctuation keys have names (`plus`, `hash`, `bang` and so on), so `+`, `#` and `!` never appear inside a chord. Property guards take an element, never coordinates.

Results sent back to the model have their own small grammar:

```ebnf
result   = "ok " range | "fail " int " " reason | "stale " int " " what
         | "declined " int | "busy " rect ;
range    = int [ "-" int ] ;
```

The language version is declared once in the prompt (`ODL 1`). New verbs are additive. Changing or removing one needs a new version.

## 7. Streaming parser

- Input arrives in arbitrary fragments. The parser buffers to the next newline, then emits one line or one error. It never waits for the end of the response.
- Text before the first valid line is dropped and counted in the timing trace, so prompts can be tuned to stop it.
- **A response with no valid line** (a refusal, or a question in prose): its first 200 characters are shown as a caption, the actor is retried once with the error, and then the task fails.
- The parser is a pure function of bytes to events, and it is fuzzed ([13-testing.md](13-testing.md)).

## 8. Execution

### Order

The conductor keeps one first-in, first-out queue per chunk. A line is submitted only when every earlier line has a final verdict and a result. A held or paused line freezes the queue behind it. Lines still streaming in after a hold are parsed and kept, not dispatched. After a failure or a decline, the stream is cancelled.

### Per line

Every line enters through `submit` ([09-safety-privacy.md](09-safety-privacy.md#4-one-door-to-the-executor)). Inside it, in order:

1. **Identity.** The line carries the session epoch, the chunk and the observation it answers. If the epoch or the chunk is out of date, the line is dropped. If only the observation is older, coordinate targets are stale and element targets are still resolved live ([05-agent-loop.md](05-agent-loop.md#10-interruptions)).
2. **Resolve and wait.** A line that names an element waits, up to 1,500 ms by default, until the target exists, is enabled, is hit-testable, and has kept the same box for two frames. This is the main readiness mechanism: it is why a chunk can continue across a window opening or a page loading. Four rules stop a wait from being satisfied by the wrong thing:
   - **The previous line comes first.** A match that already existed before the previous line was dispatched does not shorten the wait. That line's readiness must hold first, and the match is then made in whichever window is frontmost. So `fill "To" …` after `click "Compose"` cannot land on a "To" that was on the old screen.
   - **Only new elements satisfy a wait early.** An element that appeared after that dispatch can end the wait as soon as it is usable.
   - **One match, checked twice.** Exactly one element may match, in the highest tier that has any match (the app's own controls, then content, then recognized text). Uniqueness is checked at resolve and again at the hit-test. A match inside a cross-origin frame, or on an origin reached through content, never satisfies a bare label.
   - **Unseen surfaces are not trusted.** Activating a control in a window, sheet or dialog that appeared after the observation the chunk answers is classed as uncertain by the gate ([09-safety-privacy.md](09-safety-privacy.md#context-continuity)).
3. **Validate.**
   - Reference: the handle is alive and role and label match, else `stale`.
   - Point: the centre of the element's visible part. If no part is visible, scroll it into view once, then fail as not visible. A hit-test at the centre must return the element or a part of it, else fail as covered.
   - Coordinates: a small patch of pixels around the point must match what the model saw, else `stale`.
   - Keyboard line: the front app and focused window must be the ones the previous line left. If a window, sheet or dialog appeared that no guard has since confirmed, the chunk ends and the model looks again.
4. **Gate.** The gate classifies the line against the live state at this moment ([09-safety-privacy.md](09-safety-privacy.md#5-the-gate)). Only an allowed or approved line becomes the `GatedLine` that a backend will accept.
5. **Dispatch** through the chosen backend. Record the dispatch clock.
6. **Wait**, by the rules below.
7. **Report** the result to the conductor and the records.

### How long to wait after a line

| After | Wait |
|---|---|
| `move`, overlay commands, `say` | None |
| `type` lines and arrow, Home, End and Backspace keys in a run | None between them. This is type-ahead. A run starts only from a confirmed text field that is not secret. Between bursts the executor checks that focus has not moved, and a move ends the chunk. Readiness is checked once, at the end of the run |
| Tab, Space, Delete, Escape and single printable keys | They end a run. The executor waits for focus to settle, which is one accessibility notification and usually a few milliseconds, and the next line is gated against the new focus. So the secret-field and destination checks always see where the next text will really go |
| A modified chord, Enter, `scroll` | Until ready ([03-perception.md](03-perception.md#4-readiness)). "No visible effect" is declared after 120 ms here, not the usual 400 |
| A click, `press`, `drag`, `open`, `focus`, `menu`, `fill`, `paste` | If the next line names an element, wait for that element. Otherwise until ready |

A trailing ` !` skips the wait. A following `expect` is evaluated against the baseline taken at dispatch, so it passes the moment its condition is true, even if that happened before the guard line arrived.

### Parking

A chunk whose last line is an `expect` with a long `within` waits locally for it. This lets a task wait for a download or a reply without calling the model in a loop.

### Automatic checks

- After `fill`, the field's value is read back once the value-changed notification arrives, or after 150 ms. On a mismatch OpenDive does not type again on top of it. It reports the failure and records it in the per-app tuning table. Apps that reformat or autocomplete input are exempt from read-back.
- After `open app` and `focus window`, the frontmost app or window is checked.
- An accessibility press that produces no notification and no pixel change within 150 ms is retried once as a real click.
- After a line the gate classes as a sink, a failed guard is reported to the user as "could not confirm" and the action is **never retried**.

### Results sent back to the model

```
ok 1-4
fail 5 timeout waiting for "Send"
```

After a chunk that ran to the end, the model gets `ok` with the range and the next observation.

## 9. Pointer and typing mechanics

- A click is three events from OpenDive's own event source with every modifier flag set explicitly: move to the point, button down, button up. The move matters, because apps update hover and tracking state on it. A physically held key, such as the talk key, never leaks into synthetic events.
- The pointer goes to its target in one step. No animation delays the click. The overlay's cursor animates afterwards so the user can follow.
- When a target was not in the index, the executor waits one frame after the move before pressing, so hover state can settle.
- A double click sets the click count on the second pair.
- A drag sends several intermediate moves with a short dwell, since many apps ignore an instant drag.
- Text goes out in bursts of at most 16 events or 20 ms, with a cancellation check between bursts, so a stop is never more than one burst late.
- A "follow speed" setting adds delay between actions for people who want to watch. The default is fastest.

## 10. Executor backends

| Backend | How it acts | When used |
|---|---|---|
| `events` | Synthetic mouse and keyboard events | The default, always inside web content, and whenever a keyboard line follows |
| `ax` | Accessibility actions: press, set value, menu invoke | Native controls and menu items, where a per-app table shows it works. Falls back to `events` once if it has no visible effect |
| `bridge` | An app bridge such as the browser extension | When one is connected for the front app |
| `ghost` | A background driver | Ghost mode, later |
| `dry` | Draws the action on the overlay, sends nothing | Dry-run and Show |
| `virtual` | Drives the virtual desktop | Tests, demo, CI |

Why `ax` is not simply preferred: an accessibility press sends no mouse-down, hover or focus events. Many web and cross-platform controls ignore it silently, and it can act on a background window so that the typing that follows lands elsewhere.

Backend choice is per line and automatic. The trace records which backend ran.

## 11. Telling synthetic input from real input

Every event OpenDive posts carries a private marker. The input monitor ignores marked events.

**Takeover** means the user is taking control: a key other than the talk key goes down, a mouse button goes down, or the pointer travels at least 12 points within 150 ms. Momentum scrolling and sensor jitter are ignored. See [09-safety-privacy.md](09-safety-privacy.md#10-stopping-and-taking-over).

## 12. Translating provider-native tools

Some providers work best with their own computer-use tool. The adapter translates in both directions, so the core only ever sees ODL.

| Native action | ODL |
|---|---|
| Click, double click, right click at x,y | `click`, `dclick`, `rclick` |
| Type text | `type` |
| Key press or combination | `key` |
| Scroll at x,y | `scroll` |
| Drag from a to b | `drag` |
| Wait | `wait`, replaced by a readiness wait where safe |
| Screenshot request | `need frame` |
| Zoom request | `need zoom` |

A batch of native actions becomes a chunk. Native tools cannot express element targets that wait, guards or semantic fast paths, so that path makes more round trips. The registry records, per model, whether native tools or plain ODL benchmarks better.

## 13. Compatibility and planned additions

- A valid ODL 1 line always means the same thing.
- ODL is also the format for learned shortcuts ([05-agent-loop.md](05-agent-loop.md#7-learned-shortcuts)) and the MCP `act` tool ([12-extensibility.md](12-extensibility.md)).
- Planned: `tool`, to call an MCP tool from a chunk, and `repeat`, a bounded local loop such as "click Next until it is gone". Both are subject to the same gate and caps.
