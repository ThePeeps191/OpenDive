# Voice

## 1. Goals

| Goal | Target |
|---|---|
| Feedback that OpenDive is listening | Within 50 ms of the talk key going down |
| First word never clipped | Audio from before the key press is kept (pre-roll) |
| Live caption | Updated at least every 150 ms while speaking |
| Key release to a direct command's input | p50 at or under 150 ms |
| Key release to the first model-driven input | p50 at or under 500 ms at 1.0, on the `api` profile with the `fastest` preset |
| "Stop" while acting, with the microphone open | Within 200 ms of the end of the word |
| Audio leaving the machine | None by default |

## 2. Two paths

| Path | How | Default? |
|---|---|---|
| **Local cascade** | Microphone, voice activity detection and streaming recognition all run on the machine. Text goes to the loop | **Yes** |
| **Live session** | Microphone audio streams to a realtime model that handles turn-taking and calls tools | Optional, experimental |

Why the cascade is the default:

- It works with every model, including plan routes that accept no audio.
- Audio stays local.
- With hold-to-talk, pre-staging and speculative start, the model call overlaps the user's speech, which a live session cannot improve on by much. The benchmark has to confirm this.
- Direct commands need the text anyway.

## 3. Input modes

| Mode | How a request starts and ends | Status |
|---|---|---|
| **Hold to talk** | Hold the talk key, speak, release. Release is the end of the request | **Default** |
| **Tap to talk** | Tap the talk key, speak. The request ends at a pause, or at a second tap. A second tap inside the double-tap interval opens the command bar instead | In 0.2. For users who cannot hold a key |
| **Command bar** | Double-tap the talk key, type, press Enter | In 0.1 |
| **Wake word** | Say the wake word, then speak. Ends at a pause | Later. Needs the protections in [09-safety-privacy.md](09-safety-privacy.md#17-voice) first |

Why hold-to-talk is the default:

- Key release is the fastest and least ambiguous end-of-turn signal there is. No model has to guess whether the user has finished.
- The microphone is only heard while a key is physically held, so audio played by another app, or another person in the room, cannot issue a request.
- It needs no wake word and no always-on recognizer.

The talk key is Right Option on macOS and Right Control on Windows and Linux. It is configurable. Setup detects conflicts with other apps and with keyboard layouts that use the key for typing, and offers alternatives.

## 4. The local cascade

```mermaid
flowchart LR
    MIC[Microphone] --> RB[Ring buffer with pre-roll]
    RB --> VAD[Voice activity detection]
    VAD --> STT[Streaming recognizer]
    STT -->|partials, final| CON[Conductor]
    VAD -->|silence onset| CON
    KEY[Talk key] --> CON
    RB --> KWS[Stop-word spotter]
    KWS --> CON
    IDX[App, window and menu names] -->|biasing| STT
```

### Capture

- **The microphone stream is open while OpenDive is armed.** Samples go into a ring buffer that holds the last 300 ms and nothing else. They are not recognized, stored or sent until the talk key goes down.
- Why: opening an audio device takes 100 ms or more and clips the first word. With the stream open, the listening ring appears as soon as the key is down, and the 300 ms of pre-roll covers a user who starts speaking slightly early.
- The cost is that the OS microphone indicator stays lit while armed. Setup explains this in one sentence. A setting (`mic_warm = false`) opens the device only on key press, with the slower start that implies.
- The audio callback only copies samples. It does no other work.
- Device audio is resampled to 16 kHz mono for the models.
- Device changes (headphones connected, the default input changed) rebuild the stream without ending the session.

### Voice activity detection

A small local model marks speech and silence in short frames. It does three jobs:

- gates the recognizer, so silence costs nothing,
- reports **silence onset** to the conductor, which triggers speculative start ([05-agent-loop.md](05-agent-loop.md#6-speculation)),
- ends the request in tap-to-talk and wake-word modes.

### Recognition

Requirements: streaming with partial results, on-device, low latency on a CPU, and a fast final result when the key is released.

| Situation | Engine |
|---|---|
| First release (0.1) | The platform's on-device recognizer. Nothing to download, voice works at first launch |
| English, from 0.2 | A small streaming model through ONNX Runtime. Downloaded once, verified by hash |
| Other languages | A multilingual streaming model, or the platform recognizer |
| User opts in to cloud recognition | A hosted streaming recognizer |

Candidates are in [../research/02-model-landscape.md](../research/02-model-landscape.md#6-speech). Spike S6 picks the default by measuring flush time and accuracy on command-style speech. The recognizer is loaded and warm while armed.

**Biasing.** Names the user is likely to say are passed to the recognizer as hints where it supports them: installed apps, open window titles, the front app's static menu items and the labels of its own controls.

**Correction, and its limit.** After the final transcript, a word that is a close and unique match to one of those names is replaced by it ("click compost" becomes `click "Compose"`). Two rules keep this safe:

- Only names from the app's own interface are used. Text inside a web page, document or message is never used to bias or correct speech.
- Correction applies only to the slot of a matched direct command, such as the app name in "switch to …". Titles of browser and document windows are never a source, because a page controls its own title.
- A corrected word is marked as screen-derived. It does not count as something the user named when the safety gate asks whether a destination came from the user ([09-safety-privacy.md](09-safety-privacy.md#7-navigation-input-and-egress-by-destination)).

**Partial stability.** A word is stable once it has not changed for 150 ms. Captions dim unstable words. Speculation uses only stable words.

### Knowing when the user is done

| Mode | Signal | Added delay |
|---|---|---|
| Hold to talk | Key release | None |
| Tap to talk, wake word | 300 ms of silence, then a turn-detection model: likely finished ends the request, likely unfinished waits up to 700 ms more. A second tap ends it at once | 300 to 1,000 ms |

After the signal, the recognizer is flushed to produce the final transcript. That flush is the fixed cost on this path, which is why engines are compared on it.

People usually release the key a few hundred milliseconds after their last word. Speculative start uses that gap: the model call begins at silence onset, and by key release its first lines are often already buffered.

## 5. Speaking while OpenDive acts

- **Pressing the talk key pauses at once**, before a word is said. This is the main way to interrupt.
- While the key is held, the recognizer runs as usual. On release, the utterance is classified: stop, correction, addition or a new request ([05-agent-loop.md](05-agent-loop.md#9-steering)).
- **The stop-word spotter.** A tiny keyword model listens on raw audio for "stop". It runs **only while the microphone is open for a request**: the key is held, or a tap-to-talk or wake-word request is in progress. It reacts faster than the recognizer, whose partials trail speech by a couple of hundred milliseconds. It can only stop. It can never start, resume or approve anything.
- With the key up in hold-to-talk mode, nothing is listening, and "stop" must be a key, a click or real input. The overlay says so the first time a task runs.

### Echo

If spoken replies are on and the microphone is open, OpenDive could hear itself.

1. Preferred: the platform's voice-processing audio path, which cancels echo.
2. Fallback: half-duplex. Recognition is muted while OpenDive speaks.
3. With headphones, neither is needed.

Spoken replies are off by default and hold-to-talk closes the microphone between requests, so most users never meet this. Echo cancellation is a quality feature. It is not relied on for safety.

## 6. Speech output

- Captions always appear on the overlay.
- Optional spoken replies use a local voice, streamed sentence by sentence.
- OpenDive does not speak an acknowledgement before acting. It acts, and speaks only for results, questions and confirmations.
- Any talk-key press or stop gesture cuts speech output at once.
- A confirmation is read aloud if spoken replies are on. It still needs a key or a click to approve.

## 7. Live sessions

An alternative for users who want a spoken, conversational feel and accept audio leaving the machine.

### Flow

1. On arm, open a session with tool definitions: `act(lines)`, `observe()`, `delegate(task)`.
2. Stream microphone audio while the talk key is held.
3. Send frames at the cadence the provider accepts: stills when the screen is ready for one family, about one frame per second for another.
4. The model's tool calls arrive as streamed arguments. ODL lines inside `act` are submitted as they stream, through the same gate as everything else.
5. Tool results and fresh frames go back without blocking the audio.
6. `delegate` hands a hard task to the planner or actor while the session keeps talking.

### What counts as the user's words

The realtime model hears the room, and its transcript is its own account of what was said. So in a live session the local recognizer runs alongside, and **only its transcript of audio captured while the talk key was held counts as the user's request** for safety purposes. Everything the live model adds is model output.

### Provider constraints

| Constraint | Handling |
|---|---|
| Sessions with video are short on one provider | Rotate sessions with a carried summary. Send frames only around activity |
| About one frame per second at most on that provider | Local readiness and guards cover what the model cannot see between frames |
| Another provider accepts images but not video | Send a still when the screen is ready |
| Audio is billed by the minute or by the token | Close the session on disarm. Show running cost |
| An interruption can cancel a tool call | Treat it as a correction: drop the rest of that chunk |

Live mode stays experimental until it beats the cascade on the benchmark for at least one provider.

## 8. Dictation

"Type …" followed by text enters that text at the focus when the key is released, with spoken punctuation ("comma", "new line"). It needs no model call. Streaming dictation, where words appear as they are spoken, is a later addition, because a revised partial would have to be un-typed.

A new line in dictated text is a `key enter` line, so in a chat box it is held as a send like any other.

## 9. Languages and privacy

**Languages.** The direct-command grammar and the recognizer each have a language list. A language is offered when both support it. English ships first. Models handle requests in any language they understand, so an unsupported language still works for model-driven requests typed into the command bar.

**Privacy.**

- By default no audio leaves the machine and none is written to disk.
- Audio is recognized only while a request is open. The pre-roll buffer is overwritten continuously and never read otherwise.
- Transcripts are part of the audit log, as text ([16-reference.md](16-reference.md#11-records)).
- Cloud recognition and live sessions are opt-in, each with a plain statement of what is sent and to whom.
- Disarmed means the microphone stream is closed.

## 10. Budget

| Step | Budget (p95) |
|---|---|
| Talk key down to listening ring | 50 ms |
| Device start when `mic_warm` is off | 150 ms |
| Partial transcript lag behind speech | 250 ms |
| Silence onset detected | 120 ms after the last word |
| Key release to final transcript | 100 ms |
| Direct command match | 5 ms |
| Stop word, end of word to stop | 200 ms |
| Recognizer and detector CPU while a request is open | One core |
| Voice CPU while armed with no request open | Under 0.5% of a core |
