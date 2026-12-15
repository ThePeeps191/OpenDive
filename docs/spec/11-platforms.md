# Platforms

macOS is the reference platform, because that is where Skydive runs and where comparisons will be made. **1.0 ships on macOS. Windows follows as 1.1. Linux is best effort.** The core is written against traits, so each further platform is one crate, not a rewrite.

API names below come from platform documentation and general knowledge as of late 2026. Confirm each against the current SDK when implementing. Operating systems have been tightening exactly these interfaces, and several behaviours here are marked "verify" because the design depends on them.

## 1. Platform traits

| Trait | Responsibility |
|---|---|
| `Capture` | A frame stream with capture times, scoped to chosen windows or a display. Native-resolution crops on request |
| `Input` | Post marked mouse and keyboard events with explicit modifier state. Release everything |
| `InputMonitor` | See real input and stop gestures, ignoring marked events. Report liveness and secure-input state |
| `A11y` | Index refresh, hit-testing, element frames, actions, change notifications, the menu index |
| `Apps` | Launch, focus, list windows, front app, app categories |
| `Overlay` | The passive overlay per display, and the interactive control strip and command bar |
| `Hotkeys` | Consumed global hotkeys, and hold and release of the talk key |
| `AudioIn`, `AudioOut` | Low-latency capture and playback |
| `Ocr` | Text recognition on a region |
| `Speech` | The platform's on-device recognizer and voice, where they exist |
| `Permissions` | Check, request, deep-link to settings, notice changes |
| `Power` | Hold off background throttling while armed |
| `Spawn` | Start child processes that do not inherit the app's capture and control permissions |

`od-platform-virtual` implements all of them against the virtual desktop, for tests and the onboarding demo ([13-testing.md](13-testing.md)). Trait sketches are in [16-reference.md](16-reference.md#14-trait-sketches).

## 2. macOS

**Target:** the current and previous major versions, Apple Silicon first.

| Area | Approach | Notes |
|---|---|---|
| Capture | A ScreenCaptureKit stream filtered to the windows of the app being operated, delivered at model resolution in a luma-plus-chroma pixel format | The OS scales and converts on the GPU, so hashing and encoding touch few bytes. Changed-region metadata is a hint only. Tile hashes decide |
| Native crops | A second, on-demand capture of a small region at full resolution | For `need zoom` and local text recognition |
| Input | Quartz events posted with an explicit event source, each carrying a marker in its user-data field, with modifier flags set on every event | Explicit flags stop the user's physically held modifiers from leaking into synthetic input |
| Input monitor | A listen-only event tap on the stop thread | Sees real input. Skips marked events. Reports when the OS disables the tap |
| Stop keys | Escape and the alternative stop chord are registered as **consumed global hotkeys while OpenDive is acting**, through the OS hotkey interface | Verify (spike S15): that these fire while secure input is on, when an event tap sees no keys |
| Talk key | A lone modifier, seen through the event tap as a modifier-state change | A plain hotkey interface cannot report hold and release of a lone modifier |
| Accessibility | `AXUIElement` for the tree, hit-testing and actions. `AXObserver` for notifications. Every call on a per-app worker thread with a messaging timeout | Batched attribute reads. Some web-based apps expose content only after an accessibility flag is set on them |
| Menu index | The accessibility menu-bar tree, walked once per app activation, off the hot path | Gives item titles and key equivalents |
| Apps | `NSWorkspace` for launch, activation and the running-app list | |
| Overlay | A borderless, non-activating panel per display that ignores mouse events, joins all Spaces and floats above full-screen apps, drawn with Core Animation layers | No web view. Excluded from OpenDive's own capture by the content filter |
| Control strip, command bar | Small non-activating panels that accept clicks and, when needed, keys | They never make OpenDive the active app |
| Audio | Core Audio through the audio engine API. The voice-processing unit when echo cancellation is wanted | |
| OCR | The Vision framework's text recognizer | Region-limited |
| Speech | The on-device speech framework | The 0.1 recognizer |
| Power | An activity assertion while armed. Interactive quality-of-service on hot threads | Stops App Nap and timer coalescing from delaying short waits |
| Spawn | Children are launched so that the OS attributes them to themselves, not to OpenDive | Verify (spike S16): that a child is denied capture and event posting |

### Permissions

| Permission | Needed for | Name in System Settings |
|---|---|---|
| Screen capture | Perception | "Screen & System Audio Recording" |
| Control of other apps | Posting input, reading the accessibility tree | "Accessibility" before macOS 27. Renamed in 27.0, and reported as split in 27.3 into a setting for controlling other apps and one for assistive technology. Read the exact names for the running version at build time ([../research/sources.md](../research/sources.md)) |
| Microphone | Voice | "Microphone" |
| Input monitoring | The listen-only tap, on versions that require it | "Input Monitoring" |

Things that have bitten other projects:

- **Silent failure.** Without the control permission, posted events are discarded with no error. Always preflight, and verify with a real round trip in `doctor`: post a marked event and see it arrive.
- **The 27.3 flow.** The newer setting has a stronger warning and a different grant flow, and event taps are reported to behave differently. Onboarding uses the wording for the running version and is re-tested on each point release.
- **Permissions follow the code signature.** An unsigned or re-signed build loses its grants. Development builds use one stable signing identity. This is why the very first milestone produces a signed bundle, even an empty one.
- **Recurring screen-capture prompts.** Recent versions periodically ask the user to re-confirm. A denial mid-session disarms cleanly.
- **Secure input.** While a password field or a terminal's secure-entry mode is active, event taps receive no keystrokes. OpenDive detects this state. Keyboard takeover cannot be seen, so the overlay says so, and the consumed stop keys, the mouse and the on-screen control remain. OpenDive never types into the field that caused it.
- **Attribution.** A helper started from a terminal is attributed to the terminal. That is why the CLI and the MCP shim forward to the app.
- **Tools that re-post events.** Some keyboard and mouse utilities re-emit events and strip the marker. `doctor` tests whether the marker survives and names known tools.

### Packaging

- A signed and notarized app in a disk image, with the hardened runtime. The guardian helper and the bridge host are inside the bundle, signed with the same identity.
- Not sandboxed: controlling other apps is incompatible with the App Sandbox.
- Signed updates, with the key handling in [09-safety-privacy.md](09-safety-privacy.md#15-supply-chain).
- A package-manager formula once releases are stable.

Notarization needs a paid developer account ([../plan/03-open-questions.md](../plan/03-open-questions.md)). Without one, builds work but users see a warning at first launch and permission grants are fragile.

## 3. Windows

**Target:** Windows 11. Planned as release 1.1.

| Area | Approach | Notes |
|---|---|---|
| Capture | Windows.Graphics.Capture with a Direct3D frame pool, per window or per display | Desktop Duplication is the alternative and reports changed rectangles |
| Own windows | Excluded with the display-affinity flag | |
| Input | `SendInput` with a marker in the extra-info field | |
| Input monitor | Low-level keyboard and mouse hooks on the stop thread | Injected events carry a flag |
| Stop keys | Registered hotkeys while acting | |
| Talk key | Right Control, through the low-level hook | |
| Accessibility | UI Automation with cache requests and runtime identifiers | Patterns: Invoke, Value, SelectionItem, ExpandCollapse, Toggle |
| Overlay | A layered, topmost, non-activating, click-through window per display, drawn with the system compositor | |
| Audio | WASAPI | |
| OCR, speech | The built-in APIs | |
| Timers | High-resolution waitable timers | The default timer resolution is too coarse for short waits |
| Power | Opt out of power throttling while armed | |

Known limits:

- **Elevated windows.** A normal process cannot send input to an elevated one, and hooks do not see input over it. OpenDive pauses acting while an elevated window is in front, and says why.
- **UAC prompts** appear on a separate secure desktop. They are the user's.
- Unsigned installers trigger reputation warnings.

Packaging: a signed installer and a portable archive, with signed updates.

## 4. Linux

**Status:** best effort, after Windows. The desktop is fragmented, and Wayland intentionally restricts what an agent needs.

### X11

| Area | Approach |
|---|---|
| Capture | Shared-memory capture, with the Damage extension as a hint |
| Input | The XTest extension |
| Overlay | An override-redirect ARGB window with an empty input shape |
| Hotkeys | Key grabs |

### Wayland

| Area | Approach | Notes |
|---|---|---|
| Capture | The ScreenCast portal, frames over PipeWire | The user approves a source. A restore token can skip the dialog next time on some desktops |
| Input | The RemoteDesktop portal, which hands back an emulated-input connection | Support differs by desktop. Persistent grants are limited by design |
| Positions | Elements have no global position | Targets are acted on through accessibility actions only |
| Overlay | The layer-shell protocol where the compositor has it | Elsewhere: captions only |
| Hotkeys | The GlobalShortcuts portal | Support varies |

### Both

- Accessibility through AT-SPI.
- Audio through PipeWire or PulseAudio.
- Packaging as an AppImage and a Flatpak. The Flatpak uses portals throughout.

`opendive doctor` reports, for the running session, which of these are available and what is degraded.

## 5. Capability matrix

| Capability | macOS | Windows | Linux X11 | Linux Wayland |
|---|---|---|---|---|
| Change-driven capture | Yes | Yes | Yes | Yes |
| Capture scoped to one app's windows | Yes | Yes | Partial | By portal choice |
| Synthetic input | Yes | Yes, not into elevated windows | Yes | Through the portal |
| Real-input detection | Yes. Keys are hidden during secure input | Yes. Not over elevated windows | Yes | Limited |
| Stop keys that work when keystrokes are hidden | To verify | Yes | Yes | Varies |
| Accessibility tree | Yes | Yes | Varies by app | Varies by app |
| Menu index | Yes | Partial | Partial | Partial |
| Click-through overlay | Yes | Yes | Yes | Compositor-dependent |
| Hold-to-talk on a modifier | Yes | Yes | Yes | Varies |
| Children denied the app's permissions | To verify | Not applicable in the same form | Not applicable | By portal |
| Drive mode | Yes | Yes | Yes | Only where real-input detection is reliable |
| Ghost mode | Research | Research | No | No |

Where a capability is missing, the feature that needs it is disabled with an explanation. It is never silently approximated.

## 6. Displays and scaling

- The executor's canonical coordinates are a display identifier plus physical pixels on that display ([03-perception.md](03-perception.md#9-coordinate-spaces)). The platform crate converts to whatever its input API wants.
- Each display's scale, size and origin are re-read on every configuration change, which also forces a fresh observation.
- Mixed-scale multi-display setups, a display to the left of the main one (negative coordinates), and a display connected mid-task are named test cases.
- Each display has its own overlay.

## 7. Keyboards and input methods

- `type` sends Unicode text, independent of the keyboard layout.
- `key` chords are mapped to physical keys through the **current layout**. `key mod+c` presses whichever key produces "c". The platform crate resolves characters to key codes at runtime and again when the layout changes.
- Symbol keys use names (`plus`, `slash`), so a chord does not depend on where a symbol sits on a layout.
- While an input method is composing, `type` could be intercepted. The executor uses `paste` or an accessibility value-set for that field instead, and reports it.
- A non-QWERTY layout and at least one input-method language are named test cases.
- Right-to-left interface languages mirror the app's layout. Nothing in OpenDive assumes left-to-right positions.

## 8. System states

| State | Behaviour |
|---|---|
| Screen locked, screen saver, sleep | Disarm. A task in progress is ended and shown in the activity log on return |
| Fast user switching | Disarm |
| A full-screen app or game with exclusive display | The overlay may not be shown. Acting is refused if the stop control cannot be drawn and the stop keys cannot be registered |
| Screen sharing or recording by another app | Allowed. The overlay is visible to viewers unless the user hides it |
| Do-not-disturb or focus modes | No effect on stop. Sound cues follow the system setting |
| Remote-desktop session | Detected where possible. Drive is unavailable if real-input detection cannot be trusted |

## 9. Minimum hardware

| Use | Requirement |
|---|---|
| Cloud and plan profiles | Any machine that runs the OS versions above |
| Local speech recognition | Any recent CPU |
| Local profile, small models | 16 GB of memory |
| Local profile, mid-size models | 32 GB of unified memory, or a 16 GB GPU |

The setup detector uses these to decide which profiles to offer.
