# Perception

Perception answers three questions as cheaply as possible: what is on screen, what changed, and is the app ready for the next action. It runs while a session is armed, so a fresh view is always available and nothing waits for a screenshot.

The observation format the model sees is defined in [16-reference.md](16-reference.md#2-observation-format). This file defines how it is produced.

## 1. Design

- **Always-on capture into a latest-frame slot.** "Taking a screenshot" becomes reading a pointer.
- **Hybrid view.** The accessibility tree gives exact, cheap, text-form targets. Pixels cover everything the tree does not.
- **Change-driven.** Work happens when the screen changes, not on a timer.
- **Readiness, not sleep.** The next action goes ahead the moment its own target is actionable.
- **Local verification.** Guards are checked here against a baseline, so the model is not asked "did that work?".

## 2. Capture

| Property | Requirement |
|---|---|
| Scope | By default, the windows of the app being operated plus system chrome. Other apps' windows are blanked ([09-safety-privacy.md](09-safety-privacy.md#16-privacy)) |
| Display | The display holding most of the focused window. Section 10 covers several displays |
| Resolution | Frames are requested from the compositor **at the size the model will see**, not at native resolution. Native-resolution crops are fetched on demand for zoom and text recognition |
| Pixel format | A luma-first format (4:2:0). Change detection reads the luma plane, and the JPEG encoder takes the planes directly |
| Rate | Up to 60 frames a second while acting, delivered only on change. 2 a second while armed and idle, until the talk key is pressed |
| Queue depth | Small and latest-wins, so frames are never stale |
| Own overlay | Excluded from capture, so the model never sees OpenDive's drawings and overlay animation never counts as change |
| Excluded apps | A user list of apps and windows that are never captured |
| Pointer | Position and shape are recorded separately, not baked into frames |

Why capture at model size: a native frame from a high-density display is tens of megabytes. Hashing and encoding that within a few milliseconds is not possible. A frame at model size is about a megabyte of luma.

Where the OS cannot filter other apps out at capture, their window rectangles are masked after capture, and a frame is dropped if an excluded window moved during it ([11-platforms.md](11-platforms.md)).

### Frame record

```
Frame {
  t_capture_ns, display_id, size_px, scale,
  dirty_hint: [Rect],       // from the OS, a hint only
  changed:    [Rect],       // from tile hashes, authoritative
  planes,                   // pooled buffer handle
  seq
}
```

## 3. Change detection

- The luma plane is split into tiles of 16 by 16 pixels at model size. Each tile gets a fast non-cryptographic hash.
- OS dirty rectangles say where to look. **A change counts only when a tile's hash differs.** Apps repaint identical pixels often.
- Changed tiles are merged into rectangles.

Kinds of motion:

| Kind | Rule |
|---|---|
| Tiny | At most 2 tiles, such as a caret. Ignored for readiness, counted for guards that name the region |
| Animated | A region that was already changing continuously before the action. Masked out of readiness |
| **Busy** | A region that **starts** animating after an action: a spinner, a progress bar. Not masked. The step is reported as busy until it stops or times out |

Budget: at or under 1 ms per frame at model size.

## 4. Readiness

After an action, the executor needs to know when it can go on. Older agents sleep for a fixed time, and that is the largest avoidable cost.

A step is ready at the **earliest** of:

1. **The next line's target is actionable.** If the next line names a reference, label or selector, the executor waits for that target to exist, be enabled, be hit-testable, and keep the same box for two consecutive frames ([04-action-language.md](04-action-language.md#8-execution)). Nothing else has to go quiet.
2. **An accessibility notification explains the action.** Focus moved to the target, a value changed, a window, sheet or menu opened or closed, a layout finished. Then one frame with no further notification.
3. **Pixels are quiet.** No change outside animated regions for three consecutive display refreshes, about 50 ms at 60 Hz.

| Parameter | Default | Notes |
|---|---|---|
| Quiet | 3 unchanged refreshes | Adapts per app between 2 and 12 from observed behaviour |
| No visible effect | 400 ms. 120 ms after a modified chord, Enter or scroll. 150 ms after an accessibility press | If nothing changed and no notification arrived, report "no visible effect". The guard, if any, decides whether that is a failure |
| Busy limit | 2,500 ms | A busy region still animating is reported in the observation as `busy` with its box |
| Target wait | 1,500 ms | Default for rule 1. A line can override it |

Before a new observation is built for the model, rule 3 (or rule 2 for index-only observations) must hold, so the model never sees a half-drawn screen.

Readiness is reported with timestamps for first change, last change and ready. Those feed the clocks in [10-performance.md](10-performance.md#2-clocks).

## 5. Guards and the baseline

A guard such as `expect text "Sent"` is useless if "Sent" was already on screen.

- When an input line is dispatched, perception records a **baseline**: the tile hashes and the set of visible text.
- A text guard passes only if the text was **absent from the baseline**, or lies in a region that changed since it. `expect gone` is the inverse.
- `expect changed` compares tile hashes with the baseline.
- Property guards on elements are evaluated when a relevant accessibility notification arrives, and on each frame, and on a 4 ms timer. There is no long polling interval.
- A guard that arrives after its condition already became true since the baseline passes at once. Lines stream in while earlier ones execute, so this is common.

Text matching is a case-insensitive substring match over the front window's labels and values, then on-device text recognition of the front window. A guard can be scoped to an element: `expect text "Saved" in @e7`.

## 6. Accessibility index

### Refresh

The index must be fresh before an index-first model call, so its cost is on the reaction path.

- **It runs inside the readiness window.** The refresh starts at the first quiet frame, restarts if the screen changes, and the request waits for it for at most its time box.
- **Changed tiles drive it.** Elements whose boxes intersect changed tiles are re-queried. New content is found by hit-testing at the centres of changed regions. Unchanged regions are not walked again.
- **Visible first.** A full walk goes breadth-first from the focused element and the pointer, skips subtrees whose box lies outside the window's visible area, and stops at the time box.
- **Batched.** Attributes for an element are fetched in one call where the platform allows.
- **Off the hot threads.** One worker thread per target process makes the OS calls, with a 250 ms messaging timeout for queries, so a hung app cannot block the executor or the stop path.

| Setting | Default |
|---|---|
| Time box for a refresh | 30 ms. On expiry the index is marked partial |
| Scope | The focused window, plus menus and sheets as they open |
| Roles kept | Interactive or informative: buttons, fields, links, menu items, rows, tabs, checkboxes, sliders, and static text near them |

Spike S4 sets the rule for heavy apps: if an un-boxed full refresh cannot stay under 80 ms at p95 for an app class, that class defaults to pixel-first ([../plan/03-open-questions.md](../plan/03-open-questions.md#2-technical-unknowns)).

### Identity

- An element's primary identity is the **OS element handle**. With it goes a fingerprint from the observation that introduced it: role, label, parent, position among siblings.
- References (`@e17`) are numbered **per task**, so they stay short.
- At execution time a reference is valid only if the handle is alive and its role and label still match. Otherwise the line fails as stale. There is no silent re-matching to a different element with the same label, which matters in lists of similar rows.
- A **durable selector**, `role:"label"`, names an element without a session. Learned shortcuts and skills use it.

### What the model is sent

| Rule | Value |
|---|---|
| Element cap | 80 |
| Token budget | About 1,200 |
| Priority over the cap | Focused element, elements near the pointer, elements changed since the last observation, then reading order |
| Geometry | None when no image accompanies the index. With an image, each row carries the element's centre **in the image's coordinates** |
| Diffs | After the first observation in a task, only added, removed and changed rows are sent. A change means role, label, value or state. Movement alone is not a change, and a scroll is reported as one event line |
| Text | Labels and values are escaped and fenced as screen content |

### Coverage

Some windows expose little: canvases, games, some toolkits. Coverage is scored per window from two things: the number of interactive leaf elements, and the share of tiles containing text that fall inside some indexed element. One large "web area" element does not count as coverage.

Below a threshold, the window is treated as pixel-first: a keyframe goes with every step.

### Secret and sensitive elements

Fields recognized as secret are listed without a value and flagged. The rules are in [09-safety-privacy.md](09-safety-privacy.md#12-secrets).

### App bridges

For the web browser, a companion extension can supply a far better index than either the tree or pixels. It is specified in [17-browser-bridge.md](17-browser-bridge.md) and plugs in behind the same index and executor interfaces.

## 7. Pixels for the model

### Keyframes

A keyframe is **the focused window**, plus any window that opened since the last observation if it belongs to the app being operated, at the actor's preferred size. Other windows are not pictured. This is 30 to 60% fewer image tokens than a downscaled whole display, and small text survives better.

| Setting | Default | Source |
|---|---|---|
| Long edge | Per model, from the registry | Auto-tune adjusts it |
| Format | JPEG. Chroma subsampling is tuned per model, since full chroma keeps coloured text sharper | Auto-tune |
| Encode budget | At or under 4 ms from the planes | Measured in the bench |

A keyframe is encoded as soon as the screen is ready, before anyone asks for it.

### When pixels are sent

| Situation | Sent |
|---|---|
| Good coverage, small change | Index diff only |
| Good coverage, large change (new window, new page) | Index plus a keyframe |
| Poor coverage | A keyframe every step |
| The actor asks (`need frame`, `need zoom`) | A keyframe, or a native-resolution crop |
| Every 4 steps regardless | A keyframe, so drift cannot accumulate |

After each compaction the context holds at most the last three keyframes. Between compactions older ones stay, because removing an image can invalidate a provider's cache ([05-agent-loop.md](05-agent-loop.md#8-context)).

Sending only changed regions as patches is an **experiment**, off by default.

## 8. Local text recognition

- Used for text guards when the accessibility tree does not contain the text, and for label targets in pixel-first windows.
- Region-limited, on a native-resolution crop.
- Never used on secret fields or excluded windows.

## 9. Coordinate spaces

| Space | Definition |
|---|---|
| **Canonical** | A display identifier plus physical pixels on that display. The executor works here. There is no single global space on some platforms |
| Model | Whatever the actor emits, declared by its adapter: pixels of the image it was sent, or normalized 0 to 999 |

Rules:

- Each observation carries the mapping from model space to canonical, and the mapping is stored with the chunk. A coordinate is always converted with the mapping of the observation it answered.
- References, labels and selectors need no conversion. They are resolved live.
- On Wayland, where elements have no global position, targets are acted on only through accessibility actions.
- A calibration self-test clicks known targets on the fixture app at several scales and reports the error. It runs in `opendive doctor` and in CI.

## 10. Several displays

- The observed display is the one holding most of the focused window. When focus moves to another display, perception switches and sends a keyframe.
- The observation header lists every display with its size and marks the observed one.
- Other displays are sampled twice a second for change only, so a window that opens there is noticed.
- Mixed scale factors are a named test case.

## 11. Observation builder

Given the session state and a model's capabilities, the builder produces the smallest observation that is enough.

```
Observation {
  seq                    // increases with every observation
  header:  app, window, url if readable, focus, displays, coverage, partial
  index:   full | diff | none
  image:   keyframe | crops | none
  events:  what happened since the last observation
  mapping: model space to canonical
}
```

## 12. Budget

On the reference machine ([10-performance.md](10-performance.md#1-metrics)), p95:

| Step | Budget |
|---|---|
| Frame arrival after a screen change | One refresh interval |
| Change detection | 1 ms |
| Pixel-quiet decision after the last change | 3 refreshes plus 5 ms |
| Encode a keyframe from the planes | 4 ms |
| Tile-driven index refresh | 15 ms |
| Full index refresh | 30 ms, time-boxed |
| Region text recognition | 60 ms |
| Build an observation from ready parts | 1 ms |

These are assertions in the harness benchmark. The fixtures include a 200 ms fade-in, a tree of 2,000 nodes and a delayed second paint, because a tiny fixture with one-frame changes would pass budgets that real apps miss ([13-testing.md](13-testing.md#2-fixtures)).
