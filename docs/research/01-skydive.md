# Skydive: what it is and how it works

Snapshot: 2026-12-15, one day after launch. Evidence tags are defined in [../README.md](../README.md#evidence-levels). Sources are listed in [sources.md](sources.md). This file was fact-checked against its sources once. Corrections from that pass are included.

## 1. Product

Skydive is a computer-use interface inside the ChatGPT desktop app for macOS, launched on 2026-12-14. You speak or type, and it sees the screen and clicks, types and navigates apps while you watch. **[OpenAI]** Coverage also describes it as a mode of both ChatGPT and Codex, which now share one usage pool. **[Press]**

| Aspect | Detail | Evidence |
|---|---|---|
| Entry points | Icon in the ChatGPT app, a Dock icon, a keyboard shortcut | [OpenAI] |
| Shortcuts | Control-Space to start. Command-D switches between voice and typing | [3P] |
| Stop | On-screen stop button, Escape twice, or the start shortcut | [OpenAI] |
| Takeover | User input has priority. Moving the mouse takes control | [OpenAI] |
| Input | Voice or text, switchable mid-session | [OpenAI] |
| Starts early | Begins the first step while the user is still speaking | [OpenAI] |
| Overlay | Draws on an overlay, annotates apps, circles click targets, can answer with on-screen text. Colours are customizable | [OpenAI] |
| Pointer | User-adjustable mouse speed. Skydive drives the primary cursor | [OpenAI], [Press] |
| Session length | Staff say they leave it running for hours. Long sessions show reminders | [Press] |
| Memory | Shares ChatGPT's memory | [Press] |
| Permissions | Screen Recording and Accessibility. Microphone for voice. No Full Disk Access | [Press], [3P] |
| What it sees | The whole desktop, including background windows and connected monitors. No way to black out regions | [Press] |
| Availability at launch | Pro outside the EEA, UK and Switzerland. Business Premium globally. macOS only. Windows "soon" | [OpenAI] |
| Wider access | Plus and Business Standard are reported to get limited-time access over the holidays, with Plus access planned | [Press] |
| OS version | OpenAI lists no minimum. One analysis of the app says macOS 26 or later, and a user on macOS 15 reports it unavailable | [3P] |

### Usage limits

Skydive draws on the same allowance as ChatGPT and Codex. If the whole weekly allowance went to Skydive: **[OpenAI]**

| Plan | Hours per week |
|---|---|
| Pro 100 | 5 |
| Pro 200 | 10 |
| Pro 500, Default tier | 25 |
| Pro 500, Fastest tier | 2.7 |
| Business Premium | 5 |

Limits apply while it is acting or listening. **[OpenAI]** The app warns when usage spikes. **[Press]**

The roughly 9x gap between Default and Fastest hours for the same plan shows how expensive the fast tier is to serve. **[Inferred]**

## 2. Speed claims

| Claim | Detail | Evidence |
|---|---|---|
| Response time | 17x faster (Default) and 26x faster (Fastest) than existing ChatGPT computer use on the same model, GPT-6.1 Terra, Fast tier | [OpenAI] |
| What is measured | Time to see new information on screen and click on it | [OpenAI] |
| OSWorld 2.1 | About 2 minutes per task against 11, at similar accuracy, on the same model. OpenAI calls this "over 5x" | [OpenAI] |
| Human baseline | Reported median human time is 1.6 hours per task | [OpenAI] |
| Absolute figures | Read by viewers from the launch click-test video: old computer use about 4.7 s per reaction, Default about 270 to 276 ms (about 210 clicks a minute), Fastest about 178 ms (about 322 clicks a minute) | [3P], transcribed from video, not in OpenAI's text |
| Click rate | "About 300 clicks per minute" on the fastest mode, as relayed by newsletters. Outlets disagree on who first said it | [Press] |
| Reaction | Said to beat the 273 ms human median reaction time | [Press], from an OpenAI engineer's post |

Two things follow.

1. **The two headline numbers measure different things.** 17x to 26x is per-reaction latency. The benchmark gain is a little over 5x. The gap is time the model does not control: apps loading, pages rendering, animations. OpenAI says as much in its limitations, and a reviewer concluded that the model is no longer the bottleneck. **[OpenAI]**, **[Press]**
2. **The absolute figures are consistent with the ratios.** 4.7 s divided by 17 is about 276 ms, and by 26 is about 180 ms. OpenAI's written post gives no absolute latencies, so treat these as third-party readings.

## 3. Architecture

### Confirmed

- OpenAI rebuilt its computer-use implementation, including the inference stack and the software that connects the model to the computer. **[OpenAI]**
- The old loop: request a screenshot, send it, act, request another screenshot to see what happened. **[OpenAI]**
- The new design sends a live video feed of the whole desktop, so the model sees the screen continuously, including while its own actions run. **[OpenAI]**
- Voice enters the model directly as a stream of audio tokens. There is no separate transcription step. **[OpenAI]**
- The model is GPT-6.1 Terra, per the system card appendix, which compares the same Terra model across the old and new harnesses. **[OpenAI]**

### Reported

- One model takes in video and microphone audio, thinks and acts at the same time, according to the product lead. Another outlet describes the video and audio streams as interleaved. **[Press]**
- OpenAI chose Terra for its balance of performance, intelligence and cost. No other model is planned to drive Skydive in the short term, and there are no plans for model choice. **[Press]**
- Per the launch livestream, it is a fast continuous-streaming model based on 6.1 Terra. **[Press]**
- One blog paraphrases an OpenAI employee as saying the model was specially modified. **[3P]**
- Transport is WebRTC. **[Press]**, from an OpenAI engineer's post
- The video stream can be of the screen or of the user. A demo scored rock-paper-scissors from the camera feed. **[Press]**
- Continuous audio and video processing needs considerable compute. **[Press]**

That the model inside Skydive differs from the one in the public API is **[Inferred]**: the public Terra accepts no audio or video, and Skydive consumes both.

### Third-party static analysis (unverified)

One open-source project says it statically analysed the public macOS app bundle. Treat all of this as unverified, and do not build against any of it: these are private interfaces. **[3P]**

- Capture through ScreenCaptureKit, encoded to H.264 or HEVC with VideoToolbox in a low-latency mode.
- Microphone and system audio mixed and encoded to Opus.
- Video, audio and a data channel carried over a LiveKit WebRTC stack.
- Data-channel events for commands, command results, safety start and finish, and label updates.
- A newline-delimited command language: move, click, drag, scroll, press, hotkey, text, sleep, confirm, review, stop, release, inspect, plus drawing commands.
- Physical input interrupts running commands and releases held inputs.
- Lists of sensitive app bundles (password managers, terminals, browsers), a confirmation handshake, and biometric approval.
- A separate, older accessibility-tree product (Codex Computer Use) lives alongside it.

Frame rate, resolution and overlay internals are not known from any source.

### What the public API offers

The public GPT-6.1 Terra accepts text and images only. Audio and video input are listed as unsupported. OpenAI support has said native video streaming in the API has no timeline. See [02-model-landscape.md](02-model-landscape.md). **[OpenAI]**

So Skydive runs on capabilities that are not available to outside developers today. An open-source project cannot call "the Skydive model". It has to get its speed from architecture.

### A working model of Skydive

```mermaid
flowchart LR
    subgraph Mac
      SC[Screen capture] --> ENC[Video encode]
      MIC[Microphone] --> AENC[Audio encode]
      EXE[Command executor] --> OS[Mouse and keyboard events]
      OVL[Overlay]
      HID[Real user input] -->|interrupts| EXE
    end
    ENC -->|WebRTC video| M
    AENC -->|WebRTC audio| M
    subgraph Cloud
      M[Streaming Terra-based model] --> S1[Fast safety probes]
      S1 -->|flagged| S2[Reasoning monitor]
    end
    S1 -->|command lines over data channel| EXE
    M -->|labels and drawings| OVL
```

**[Inferred]** from the confirmed and reported items above. That inference runs in OpenAI's cloud is also inferred: the launch post does not say where it runs.

The four ideas that produce the speed:

1. **No round trip per step.** A session stays open. Frames go up continuously and commands come down as a stream.
2. **No verification screenshot.** The model is already watching, so it sees the result of its action without asking.
3. **No transcription hop.** Audio goes straight in, so the model can act before the sentence ends.
4. **A fast model, served fast.** A small model with a rebuilt inference path that keeps producing tokens.

OpenDive can copy ideas 1 and 2 at the client, approximate 3, and only rent 4. That is the basis of [../spec/05-agent-loop.md](../spec/05-agent-loop.md).

## 4. Safety stack

From the Skydive appendix to the GPT-6.1 Terra system card. **[OpenAI]**

- A two-step monitor runs in real time on both model outputs and computer actions.
- Tier one: new, faster probes. Tier two: a lower-latency reasoning system that reviews what tier one flags.
- The safeguards run synchronously for all users, so a flagged response or action can be stopped before it proceeds.
- Monitored areas: biological, cybersecurity, misalignment, auto-review, and risky computer-use actions.

From the launch post: a pause of a few seconds for review before actions such as sending a message or permanently deleting files. **[OpenAI]** Risky actions such as mass deletion may be slowed or refused. **[Press]**

Reported recall against the previous safeguards: **[OpenAI]**

| Tier | Category | Skydive | Previous |
|---|---|---|---|
| First | Biological | 90.3% | 94.6% |
| First | Cybersecurity | 90.2% | 90.6% |
| First | Misalignment | 82.1% | 80.7% |
| First | Auto-review | 95.2% | not available |
| Second | Biological | 95.3% | 80.0% |
| Second | Cybersecurity | 90.3% | 77.3% |
| Second | Misalignment | 99.6% | 99.5% |
| Second | Auto-review | 98.8% | not run |

Other points from the appendix: **[OpenAI]**

- No precision figures and no latency figures are published.
- No Skydive-specific prompt-injection results are published.
- A 0% completion rate for prohibited actions on both the old and new harness in the auto-review evaluation.
- A small regression on unauthorized external communication relative to the Codex harness.
- Red teaming: automated campaigns produced 4,598 candidate attacks. 18 human red teamers spent about 400 hours. Of 24 initial findings that were retested, six still reproduced and two partly did.

The lesson for OpenDive: speed forced OpenAI to redesign safety as a fast first tier plus a slower second tier, and to make it blocking. The same shape works with open components. See [../spec/09-safety-privacy.md](../spec/09-safety-privacy.md).

## 5. Privacy

- Screen images, video and microphone audio are not saved during use. **[OpenAI]**
- OpenAI says it does not train on those streams. **[Press]**
- If a safety check flags a concern, OpenAI may keep a transcript, a text summary of the screen, and an action record. **[OpenAI]** Those records are reported to be kept for 30 days unless law requires longer, with human review before any referral. **[Press]**
- The whole desktop, including background windows and other monitors, and the microphone stream leave the machine while it is on. **[Press]**, **[Inferred]**

## 6. Limitations

| Limitation | Evidence |
|---|---|
| Bounded by app and website load and render times | [OpenAI] |
| Some apps cap how fast they can be operated | [OpenAI] |
| Makes mistakes, though it tends to notice and correct them | [Press] |
| No advanced gestures such as pinch-to-zoom | [Press] |
| Cannot be controlled remotely from another device | [Press] |
| Does not work when the computer is locked | [Press] |
| Stopped at a macOS permission prompt in one demo | [Press] |
| Battery impact in long sessions | [Press] |
| macOS only. Excludes the EEA, UK and Switzerland for Pro | [OpenAI] |
| One model, one vendor, cloud only. Paid plans from $100 a month at launch, with wider access reported as coming | [OpenAI], [Press] |
| Sees everything on every monitor, with no exclusion zones | [Press] |
| Early independent tests found errors, for example picking the wrong person in a task | [Press] |

## 7. What this means for OpenDive

| Skydive property | Can OpenDive match it? | How |
|---|---|---|
| Persistent session, streamed commands | Yes | Streaming parse and immediate execution. [../spec/04-action-language.md](../spec/04-action-language.md) |
| Sees the result without asking | Yes, locally | Local change detection, readiness and guards. [../spec/03-perception.md](../spec/03-perception.md) |
| Acts before the sentence ends | Mostly | Streaming speech recognition and speculative start. [../spec/07-voice.md](../spec/07-voice.md) |
| About 180 to 280 ms per decision | Not with public models today | Amortize with chunks, reflexes and semantic fast paths. [../spec/10-performance.md](../spec/10-performance.md) |
| Fast blocking safety | Yes | Policy engine plus decision model plus reviewer. [../spec/09-safety-privacy.md](../spec/09-safety-privacy.md) |
| Overlay drawing | Yes | [../spec/08-overlay-ux.md](../spec/08-overlay-ux.md) |
| Any model, local, subscriptions, other platforms, limited capture | Skydive does not offer these | [../spec/06-providers.md](../spec/06-providers.md), [../spec/11-platforms.md](../spec/11-platforms.md) |
