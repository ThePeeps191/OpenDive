# Setup and onboarding

Goal G7: from download to a first completed task in three minutes or less, for someone who already has a key. Most open-source agents lose people here, at permissions and model configuration. This file specifies the path so that it does not.

## 1. Principles

1. **Value before permissions.** The user sees OpenDive work before granting anything.
2. **Detect, do not ask.** If a key, a signed-in agent CLI or a local model server is already on the machine, OpenDive finds it and proposes it.
3. **One recommended choice per screen.** Alternatives are one click away, not in the way.
4. **Every failure names its fix.** No dead ends, no "check the logs".
5. **Nothing is sent anywhere during setup** except to the provider the user chooses, when they choose it, and the update check, which sends only the version and platform and can be turned off.
6. **Say what it costs and who sees what**, in one sentence, at the moment of choosing.

## 2. Install

| Platform | Path |
|---|---|
| macOS | A signed, notarized disk image. Drag to Applications |
| Windows (1.1) | A signed installer, or a portable archive |
| Linux (later) | AppImage or Flatpak |

- The download contains no models. Speech and local models are fetched on demand.
- Target download size: under 40 MB.
- First launch to first screen: under two seconds.

## 3. First run

```mermaid
flowchart LR
    A[Welcome and demo] --> B[Choose how to power it]
    B --> C[Permissions]
    C --> D[Voice check]
    D --> E[First task]
    B -.tuning runs in the background, if allowed.-> E
```

| Step | Time budget | What the user does |
|---|---|---|
| 1. Welcome and demo | 30 s | Watches, or tries a command |
| 2. Power source | 30 s | One click, one paste, or one browser sign-in |
| 3. Permissions | 60 s | Three or four toggles in system settings |
| 4. Voice check | 20 s | Holds the key and says a sentence |
| 5. First task | 40 s | Says a suggested task, sees the preview, approves |
| **Total** | **3 min** | |

The three-minute budget is tested on a clean machine with a key already in hand. The permissions step is the one most likely to run over, since it depends on the OS's own dialogs.

### Step 1: welcome and demo

A short statement of what OpenDive does and that the user is always in control, then a live demo on the **virtual desktop**: a simulated screen inside OpenDive's own window.

- It needs no permissions and no model. It runs direct commands and a scripted task.
- The user can type or click suggested commands: "open mail", "scroll down", "reply to the first message".
- It shows the agent cursor, captions, a confirmation and how to stop.

The user learns how to stop the agent before the agent can touch anything real.

### Step 2: choose how to power it

OpenDive inspects the machine locally and lists what it found, with the recommended option first.

| Found | Offered as |
|---|---|
| A known provider key in the environment | "Use your existing key", with the provider named. One click |
| A local model server with a suitable model | "Use local models". One click |
| Hardware able to run local models | "Download a local model", with size, licence and expected speed |
| A signed-in Codex | "Use your ChatGPT plan through Codex", from 0.5, with a note that OpenAI recommends API keys for programmatic use |
| Nothing | The options below, as equals |

Always available:

- **Paste an API key.** The provider is recognized from the key's format. The key is tested with one small request and stored in the keychain. **Recommended**, because it is the fastest route and the one with the clearest terms.
- **Sign in with ChatGPT**, from 0.5 and only once the route is enabled in the build. Opens the browser. OpenAI's official route for plan usage, in preview. A sentence explains that speed features which make extra requests are off until the user allows them.
- **Skip for now.** Direct commands work with no model.

Not offered here: the Claude Code route. It is experimental, lives in settings under its own name, "Claude Code (your own install)", and shows a plain statement about Anthropic's terms before it can be turned on ([06-providers.md](06-providers.md#claude-code)).

After a choice, one plain sentence: which company will receive screen text and images, that audio stays on this machine, and where the bill goes.

For a cloud provider, one more choice, off until made: "Start working while I speak. This sends the front window to the provider when you press the talk key, before you have said anything, even if the request turns out not to need a model." It turns on pre-staging and speculative start.

Tuning starts in the background once a provider is confirmed and the permissions in step 3 are granted, so the fastest configuration is ready by the first real task. It spends a small number of tokens and says how many. On a plan route it waits for consent.

### Step 3: permissions

One screen with a live checklist. Each row says what the permission is for in one sentence, has a button that opens the exact settings pane, and turns green by itself when granted.

Order: microphone first, since it is a simple in-app prompt. Then screen capture. Then control of other apps. Then input monitoring if this OS version needs it.

Details that decide whether this step works:

- **Wording matches the OS version.** The control permission has had several names across recent macOS releases ([11-platforms.md](11-platforms.md#permissions)). The screen shows the name and a picture for the version that is running.
- **Warn before the warning.** Where the OS shows a strong caution, OpenDive says beforehand what the dialog will say and why an app like this needs the permission.
- **No restart where avoidable.** Status is polled, so a row updates without relaunching. If the OS requires a relaunch, one button does it and returns to this screen.
- **Verify for real.** After the toggles, OpenDive does a round trip on its own fixture window: capture it, read its accessibility tree, click its test button, and see the click arrive. Only then is the row green.
- **Explain the microphone light.** One sentence: the microphone indicator stays on while OpenDive is armed, so the first word is never clipped, and nothing is heard until the talk key is held. A switch next to it turns this off.
- **Partial is fine.** Each missing permission maps to a reduced mode, stated on the row.

| Missing | Still works |
|---|---|
| Microphone | Typed requests |
| Screen capture | Direct commands, and tasks that need only the accessibility tree |
| Control of other apps | Nothing that acts. Show mode, once it ships in 0.8 |

### Step 4: voice check

- The user holds the talk key and says anything. The words appear live.
- If the default key conflicts with another app or with the keyboard layout, alternatives are offered here.
- The input device and level are shown. A wrong device is the most common voice failure.
- In 0.1 the platform recognizer is used. From 0.2 a faster model downloads in the background, and voice works in the meantime.
- People who cannot hold a key are offered tap-to-talk on this screen.
- Spoken replies are offered here as an option, off by default.

### Step 5: first task

Three suggested tasks that are safe and visibly useful, for example "open the notes app and write a shopping list".

- The first task runs in **Assist**: OpenDive highlights what it is about to do and runs it when the user presses the approve key.
- The stop controls are shown once more, including which ones work when a password field is focused.
- Afterwards, one line explains Drive mode and where to turn it on. It is not pushed.

## 4. Defaults

A new user changes nothing and gets:

| Setting | Default |
|---|---|
| Profile | The one chosen in step 2 |
| Preset | Balanced with an API key. Economy on a plan route. Fastest on local |
| Control mode | Assist for model-driven tasks. Direct commands run at once |
| Input | Hold to talk |
| Replies | Captions. No speech |
| Confirmations | The shipped policy |
| Capture scope | The windows of the app being operated |
| Excluded apps | Password managers, banking and similar, pre-filled from what is installed |
| Audit log | Local, encrypted, kept 14 days |
| Launch at login | Off. Offered after a few sessions |
| Telemetry | None |

## 5. Local models

- Offered only on hardware that can run them at a usable speed ([11-platforms.md](11-platforms.md#9-minimum-hardware)).
- If a model server is already installed, OpenDive uses it and asks it to fetch the model. The server's owning process is shown, and a listener that does not belong to the user is refused.
- Otherwise OpenDive can run its bundled inference sidecar and download the model itself.
- Before any download: name, size, licence and expected speed on this machine.
- Downloads are resumable, verified against a pinned digest, and stored in the platform cache directory.
- The user can start on a cloud profile while a local model downloads.

## 6. When things go wrong

| Situation | What the user sees |
|---|---|
| Key rejected | Which provider said no, and why if the provider says |
| Plan route unavailable for this account | That the plan does not include it, and the other options |
| Model calls too slow on this network | The tuning result, and a faster option if one exists |
| Permission looks granted but input does not arrive | The specific cause if known (a re-signed build, secure input active, a tool that re-posts events) and the fix |
| No microphone input | The device list and a level meter |
| Agent CLI not signed in | The exact command to sign in with that tool |
| Anything else | A "run diagnostics" button that runs `opendive doctor` and offers a report to copy. The report lists exactly which fields it contains, and none of them is screen content |

## 7. After setup

- **Arming** is one hotkey or one click. Disarmed is the state after login, after sleep and after the screen locks.
- **Updates** are signed and applied on next launch, with short release notes. An update that changes safety defaults, permissions or where data goes asks first.
- **Registry refresh** is offered when model entries are older than 90 days.
- **Re-tune** is offered when the network or a model entry changes.
- **Uninstall.** Removing the app removes the binary. An in-app option also removes data, keychain items and downloaded models, and shows how to revoke OS permissions and any plan-usage grant.

## 8. Measuring setup

Setup quality is checked with people, not telemetry.

- A scripted first-run test on a clean machine before each release, timed against the budget in section 3.
- A handful of observed first runs with new users per major release.
- The step where each person hesitates is the next thing to fix.
