# Browser bridge

A companion browser extension that gives OpenDive an exact view of the page and a direct way to act on it. Planned for M6, the second speed pass. It is optional: everything works without it, through the accessibility tree and pixels.

## 1. Why

A large share of everyday tasks happen in a browser, and the browser is where the generic path is weakest.

| Without the bridge | With it |
|---|---|
| The page is read through the OS accessibility tree, which browsers build lazily and expose slowly | The extension reads the page's own structure directly |
| "The page finished loading" is inferred from pixels going quiet | The browser reports navigation and load events |
| The URL is read from the address bar, when it can be read | The extension reports the exact URL and origin of the tab and of each frame |
| Clicks are synthetic pointer events at coordinates | The element can be scrolled into view and activated by reference, with a pointer event as fallback |
| Password and card fields are recognized by role and label | The page's own field types and autocomplete hints are available |

The last two rows matter for safety as much as for speed: the gate's rules about destinations depend on knowing the real origin.

## 2. Parts

```mermaid
flowchart LR
    subgraph Browser
      CS[Content script, per frame] <--> SW[Extension service worker]
    end
    SW <-->|native messaging| HOST[od-bridge host]
    HOST <-->|local IPC, first-party| CORE[OpenDive core]
```

| Part | Job |
|---|---|
| Content script | Builds the element list for its frame, watches for changes, performs element actions |
| Service worker | Tracks tabs and navigation, routes messages, enforces the extension's own rules |
| `od-bridge` host | A small signed binary the browser starts through native messaging. Forwards messages to the core over the local socket |
| Core | Treats the bridge as an index source and an executor backend for the browser's front tab |

The extension is published in the browser's extension store and its source is in the repository. Chromium-family browsers first, then Firefox, then Safari, which needs a different packaging route.

## 3. What it provides

### Index source

For the front tab of the focused browser window:

- The interactive elements in view: role, accessible name, value, state, bounding box in page and screen coordinates, and whether the element is actually hit-testable.
- The same closed role list and observation format as the native index ([16-reference.md](16-reference.md#2-observation-format)). The model cannot tell which source produced a row.
- Changes are pushed as they happen, coalesced to one message per animation frame.
- Each frame's origin. Elements inside a cross-origin frame are tagged with that frame's origin.
- Field hints: input type, autocomplete purpose, whether a field is a password, one-time-code or payment field.

Native browser chrome (tabs, address bar, dialogs, the extension toolbar) still comes from the accessibility tree. The two sources are merged by screen position.

### Events

| Event | Used for |
|---|---|
| Navigation started, committed, finished | Readiness, and the gate's navigation rules |
| Document ready, network idle for a short period | Readiness on pages that keep painting |
| A dialog, permission prompt or download started | Handed to the gate. Permission prompts are the user's |
| Tab switched, opened or closed | Keeping the index pointed at the right tab |

### Executor backend

The `bridge` backend ([04-action-language.md](04-action-language.md#10-executor-backends)) supports:

- scroll an element into view,
- focus an element,
- set a text field's value the way a user's typing would, firing the events a page expects,
- activate an element.

Rules:

- **Real input stays the default for clicks.** Pages can tell a scripted click from a real one, and some refuse scripted clicks for good reasons. The bridge supplies the exact, current, scrolled-into-view position, and the executor posts a real pointer event there. Scripted activation is used only when the page ignores a pointer event that did reach the element. It is never used to reach an element that is covered or hidden, since that is exactly what the hit-test exists to refuse.
- Every line still goes through `submit`. The bridge is a backend behind the gate, never a way around it.
- The bridge never fills a field marked as a password, one-time code or payment field.

## 4. Safety and privacy

The extension can read every page the user visits, so its limits are part of the design.

| Rule | Detail |
|---|---|
| Works only while armed and operating that tab | When OpenDive is disarmed, or the browser is not the app being operated, the content script does nothing and sends nothing |
| Local only | The extension talks to the local host process and to nothing else. It has no network permission of its own |
| No page-visible footprint | It adds nothing to the page that a site could detect or interfere with, and exposes no API to page scripts |
| Private windows | Off unless the user enables it in the browser's own extension settings. Titles and URLs of private tabs are never listed |
| Excluded sites | The sensitive-site list ([09-safety-privacy.md](09-safety-privacy.md#12-secrets)) is enforced in the extension itself, so nothing is read from those pages even if the core asks |
| Page content is observed content | Everything the bridge reports is fenced as untrusted, exactly like text read any other way. A better index does not make page text more trustworthy |
| Host identity | The host accepts connections only from the extension's known ID, and verifies that the process that started it is an allow-listed browser, by signature. The core accepts the host only by its code signature, and that connection carries bridge messages only |
| Permissions | The minimum the browser allows for this job. Requested at install with a plain explanation, and listed in the docs |

Query strings and fragments are trimmed from URLs before they go into a prompt, as elsewhere.

## 5. Readiness with the bridge

On a browser tab, readiness ([03-perception.md](03-perception.md#4-readiness)) gains two signals:

- **Target actionable**, checked by the content script against the live page: present, enabled, in view, not covered, position unchanged for two animation frames.
- **Navigation finished** plus a short quiet period, in place of waiting for pixels to go still.

Pixel-based readiness stays as the fallback for canvas-heavy pages.

## 6. Without the bridge

Nothing depends on it. If the extension is not installed, is disabled, or does not answer within a few milliseconds, the browser is handled like any other app. `doctor` reports whether it is connected, and setup offers it once, after the first web task, with the measured difference it would make.

## 7. Test plan

- A set of local test pages: forms, late-loading content, nested and cross-origin frames, shadow trees, a canvas app, pages that reject scripted clicks.
- The same tasks run with and without the bridge. The difference is published.
- Adversarial pages: hidden instructions, look-alike buttons, a page that tries to detect or message the extension, a frame that imitates the parent's origin.
- A check that nothing is sent while disarmed, verified by counting messages at the host.

## 8. Open points

- Which browsers after the Chromium family, and in what order.
- Store review time and policy for an extension with these permissions.
- Whether a debugging-protocol connection is a useful alternative for developers. It is more capable, needs the browser started with a flag, and is out of scope for ordinary users.
