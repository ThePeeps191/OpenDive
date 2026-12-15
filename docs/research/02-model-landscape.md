# Model and API landscape

Snapshot: 2026-12-15. This file dates fastest. Model IDs, prices and limits change monthly, so the build keeps them in a data file ([../spec/06-providers.md](../spec/06-providers.md#3-model-registry)), not in code. Evidence tags are defined in [../README.md](../README.md#evidence-levels). This file was fact-checked against its sources once, and corrections from that pass are included.

## 1. The short version

1. **No public API offers what Skydive uses**: continuous video in, audio tokens in, and a stream of actions out from one fast model.
2. The closest public options are **Gemini Live** (video at up to 1 frame per second, short sessions with video) and **OpenAI Realtime** (audio plus still images, no video).
3. **Public fast vision models are not as fast as Skydive needs.** Trackers put first-token times between about 0.5 and 1.5 seconds at low reasoning effort (section 7). The gap has to be closed by client architecture.
4. **Decision models** are a new fast tier: they pick from fixed options instead of writing text. Vendors claim 70 to 500 ms, and OpenAI's own figure is 100 to 180 ms. One outside measurement of five judgments on a screenshot took 736 ms.
5. **Open-weight GUI models** now run on a laptop. Expect one to two seconds per pointing decision on a good Mac for 2B to 4B models.
6. Benchmark numbers are mostly vendor-reported and use different benchmark versions. OpenDive must measure for itself.

## 2. Duplex ("live") APIs

These hold one connection open, take microphone audio continuously, and can call tools.

### OpenAI

| Model | Input | Output | Video | Notes | Evidence |
|---|---|---|---|---|---|
| `gpt-realtime-2.1` | Text, audio, image | Text, audio | No | 128k context, configurable reasoning effort, function calling. WebRTC, WebSocket or SIP. Text $4 in and $24 out per million tokens. Audio $32 in and $64 out. Image input $5 | [Vendor] |
| `gpt-realtime-2.1-mini` | Text, audio, image | Text, audio | No | Text $0.60 and $2.40. Audio $10 and $20. Image input $0.80 | [Vendor] |
| `gpt-live-1.1` | Audio, text | Audio, text | No | Full duplex: listens while speaking. Separate endpoint. Hands reasoning and tools to a backend agent. No images. $0.05 a minute active, $0.02 on standby | [Vendor] |

- OpenAI support said in September 2026 that the Realtime API accepts image inputs, that native video streaming is a separate capability, and that there is no timeline to share. **[Vendor]**
- GPT-6.3 Astra, released 2026-12-11 US time, added audio and video understanding through the Responses API. That is for understanding media you send, not a live action loop. **[3P]** aggregating vendor notes

### Google

| Item | Detail | Evidence |
|---|---|---|
| Models | `gemini-3.8-live`, `gemini-3.8-live-extended-thinking`, and a legacy 3.1 Flash Live | [Vendor], from a page copy dated early November |
| Newer | Gemini 4 Live arrived 2026-12-02 with "proactive video": it can speak up when the shared screen changes. Off by default | [Press] |
| Input | Audio, text, and video as JPEG or PNG frames at **up to 1 frame per second** | [Vendor] |
| Audio | 16 kHz PCM in, 24 kHz PCM out | [Vendor] |
| Session limits | 15 minutes audio-only. **2 minutes with video**, extendable with session management | [Vendor] |
| Tools | Function calls are non-blocking by default on 3.8 Live, with scheduling modes | [Vendor] |
| Interruptions | Voice activity cancels generation and pending function calls | [Vendor] |
| Transport | WebSocket | [Vendor] |

Third-party measurements of Gemini Live: **[3P]**

- End of speech to first action request: median 1.31 s (Gemini 4 Live) and 1.16 s (Gemini 3.8 Live through a router), four runs each, by one Skydive clone.
- First audio: 0.39 s for Gemini 4 Live against 1.18 s for 3.8 Live, in one reviewer's test. The same reviewer saw the model miss 5 of 24 screen changes.
- Another clone's README reports about 0.6 to 0.7 s to first audio and about 0.5 s to a tool call.
- One project estimated cost between $0.63 and $3.08 per hour depending on how long screen sharing stays on.

### Open weights

| Model | What it does | Caveat | Evidence |
|---|---|---|---|
| MiniCPM-o 4.5 | 9B model. Full duplex: continuous video and audio in, text and speech out. The model card describes running it on a Mac | Not trained to emit GUI actions | [Vendor] |
| Qwen3-Omni 30B-A3B | End-to-end omni model with streaming audio and video interaction | Same caveat | [3P] |

One Skydive clone fine-tuned a small omni model to emit actions from a few hundred examples, under a non-commercial research licence. It is a research toy, but it shows the direction. **[3P]**

## 3. Request-and-response computer use

| Vendor | How | Models | Notes | Evidence |
|---|---|---|---|---|
| OpenAI | `computer` tool in the Responses API. Returns structured actions, with a field for batches | GPT-6.1 Terra and others | Terra: text and image in, $1 in and $5 out per million tokens, cached input $0.05, 1.05M context, a `none` reasoning effort. Requests over 272k input tokens are billed at higher rates | [Vendor], [3P] |
| Anthropic | `computer_toolset_20260801`. No beta header. 17 actions including `zoom`. Can return several actions per turn | Fable 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5 | Left beta on 2026-08-19 | [Vendor] |
| Google | Computer Use tool. Generally available since 2026-10-30. Browser, mobile and desktop environments | Gemini 4 models and several Flash models. The list differs between Google's pages | No extra fee beyond tokens. No free tier. Gemini 3.8 Flash's list price is reported to double on 2027-01-01 | [Vendor], [Press] |
| OpenAI-compatible hosts | Chat completions with images | Kimi K3.1 Pro, Qwen, Holo and others | No native tool. Prompted action format | [Vendor] |

### API behaviours that shape the design

Read from vendor documentation on 2026-12-15, some of it by a reviewer. Re-verify each at build time. **[Vendor]**

| Behaviour | Consequence |
|---|---|
| OpenAI's Responses API has a WebSocket mode: one persistent connection, each turn sends only new items with `previous_response_id`, and a `generate: false` request warms up state without producing output. OpenAI cites up to about 40% faster long tool chains. Connections last up to 60 minutes | A way to pre-stage context while the user is still speaking |
| Anthropic accepts a `max_tokens: 0` request that writes the prompt cache and returns at once | The same, for Claude models |
| Prompt caches have a minimum prefix: 1,024 tokens for OpenAI, 512 for current Claude models, 4,096 for current Gemini models. Below it, a request runs uncached with no error | The static prompt block must be deliberately above the minimum |
| On Anthropic, adding or removing an image anywhere in the prompt invalidates the cache for message content. Changing reasoning or speed settings also invalidates caches | Images must be pruned in blocks, and settings pinned per session |
| At small prompt sizes caching mainly saves cost. OpenAI's own cookbook measured only a small first-token gain near 1,000 tokens | Caching is not the main latency lever. Effort, model, input size and pre-staging are |
| Newer Claude models reject a prefilled response start. Some reject sampling parameters. Opus 5.5 cannot disable thinking | These are per-model capabilities, not global request settings |
| Anthropic's fast mode gives up to 2.5x output speed at twice the price, on Opus 5.5 only | It does not help a small, fast actor |

### OSWorld 2.1

Leaderboard snapshot from 2026-12-15, partial-credit score on 108 tasks. Scores are reported by the model makers. **[3P]** aggregation of **[Vendor]** numbers.

| Rank | Model | Score |
|---|---|---|
| 1 | Claude Opus 5.5 | 81.8 |
| 2 | Claude Fable 5.1 | 80.7 |
| 3 | Claude Sonnet 5.5 | 80.1 |
| 4 | MiniMax M4 | 80.0 |
| 5 | Kimi K3.1 Pro (open weights) | 79.6 |
| Lower | GPT-6 Astra | 75.8 |
| Not ranked | GPT-6.1 Terra at max effort, from OpenAI's own chart | 74.2 |

Read these with care:

- The metric is partial credit. One tracker lists Opus 5.5 at 48.7 on the strict pass-or-fail metric against 81.8 partial.
- Top scores are at maximum reasoning effort, which is slow. Skydive's point is that a lower-scoring fast model at low effort finishes tasks sooner.
- OSWorld, OSWorld-Verified, OSWorld 2.0 and 2.1 are different benchmarks. Numbers across them do not compare.

## 4. Open-weight GUI models

Compiled from vendor pages, papers and one third-party survey. Scores are self-reported unless noted.

| Model | Sizes | License | Reported results | Evidence |
|---|---|---|---|---|
| Holo4 (H Company, 2026-09-28) | 27B dense, 35B-A3B mixture of experts (3B active) | 27B: CC BY-NC 4.0. 35B-A3B: Apache-2.0 | 85.2% (27B) and 80.8% (35B-A3B) on OSWorld in the vendor's harness, but 61.7 and 30.9 on OSWorld 2.0. Also writes code and calls MCP tools | [Vendor] |
| Holo-3.1 | 0.8B, 4B, 9B, 35B-A3B | Apache-2.0 | GGUF builds. Community MLX build for 4B | [3P] |
| GUI-Owl-1.5 | 2B, 4B, 8B, 32B | MIT | OSWorld-Verified 52.3 (8B) and 56.5 (32B). ScreenSpot-Pro 80.3 with crop refinement (32B) | [Paper], [3P] |
| OpenCUA | 7B, 32B, 72B | MIT | OSWorld-Verified 26.6, 34.8, 45.0. ScreenSpot-Pro 50.0, 55.3, 60.8 | [Vendor] |
| UI-TARS-1.5 | 7B | Apache-2.0 | Repository archived on 2026-11-09 | [3P] |
| Fara1.5 (Microsoft) | 4B, 9B, 27B | Not stated in our source | Browser only | [3P] |
| UI-Venus-1.5, EvoCUA | Various | Check each | Specialists fine-tuned from Qwen3-VL | [Paper] |
| Kimi K3.1 Pro | 2.8T total, 104B active | Custom, MIT-style with conditions | 79.6 on OSWorld 2.1. About 1.56 TB of weights, so not a local model | [Vendor], [3P] |
| Qwen3-VL | 2B and up | Check each | General vision models that can point | [3P] |

Local pointing speed, measured by one project on an M3 Max with 48 GB: **[3P]**

| Model | Median wait | Correct points |
|---|---|---|
| Qwen3-VL 2B | 1.14 s | 7 of 7 |
| Gemma 3 4B | 1.58 s | 1 of 7 |
| A 35B-A3B Qwen model | 1.77 s | 7 of 7 |
| Qwen3-VL 4B | 2.33 s | 7 of 7 |
| Qwen3-VL 8B | 4.94 s | 7 of 7 |

Notes:

- Mixture-of-experts models with about 3B active parameters are fast for their quality. That is why the A3B sizes matter for local use.
- No open GUI model publishes prompt-injection robustness. One survey cites a benchmark in which visual injections succeeded up to 51% of the time against computer-use agents. **[3P]** The harness must supply the security.
- Licences differ. Holo4-27B is non-commercial. The registry must carry a licence note per model, and OpenDive must not bundle weights.

## 5. Decision models

A decision model does not write text. You give it context and typed questions, and it returns an answer from your options with probabilities.

| Product | Detail | Evidence |
|---|---|---|
| TypeSafe Jev (September 2026) | Boolean, choice and score questions. Vendor latency 70 to 500 ms. $0.042 per million input tokens, output free. Text by default. Since version 1.14, opt-in experimental image input and a bounding-box question type, both flagged by the vendor as not production-ready | [3P], [Press] |
| OpenAI Decisions API | `POST /v1/decisions` on `gpt-6-luna`. Predicate, choice and score questions. Accepts text, **images**, JSON and conversation history. Up to 400 questions per request. $0.10 per million input tokens, no output charge. Public beta 2026-10-06, generally available 2026-10-22 | [3P], with the dates from [Press] |
| OpenAI's latency claims | About 10x faster than the Responses API. OpenAI's API product lead described 1 to 3 seconds falling to 100 to 180 ms. One customer reported 1.4 s falling to 0.13 s | [Press] |
| Kev | Open-weight recreation in 0.8B, 4B and 9B sizes. The 4B answered three questions in 495 ms on an M5 laptop. Weaker calibration than Jev | [3P] |
| CUA-S1 | Source code for a small per-element option scorer from the Cua project, forms first. No weights or results published yet, and a future checkpoint may carry different terms. Not usable today | [Vendor] |
| Others | Press names further entrants in this category | [Press] |

How it works, as far as outsiders can tell: read the prompt once, then read the probabilities of each fixed option instead of generating tokens. The trick works on any model you host that exposes log-probabilities. **[3P]**

One single-run measurement by a Skydive clone: five typed judgments about a screenshot came back in 736 ms through the Decisions API, against 2,619 ms to first text through the Responses API. **[3P]**

Caveats: **[3P]**

- No explanation comes back, only numbers.
- Questions in one call cannot see each other's answers.
- Option order can change the answer.
- No vendor has published a calibration benchmark. Set thresholds from your own labelled examples.
- This whole category is sourced from press and blogs here. Confirm the API and its terms before building on it.

Where OpenDive uses them: the fast safety tier, routing, verifying that an action worked, choosing among accessibility-tree candidates. See [../spec/05-agent-loop.md](../spec/05-agent-loop.md).

## 6. Speech

### Speech to text

| Model | Size | Licence | Streaming | Notes |
|---|---|---|---|---|
| Moonshine v2 Streaming | 34M to 245M | MIT (English) | Yes | Built for CPU and edge. Good default for local, low-latency English |
| Parakeet Realtime EOU | 120M | NVIDIA Open Model License | Yes, 80 to 160 ms | English. Emits an end-of-utterance token |
| Parakeet TDT 0.6B v3 | 0.6B | CC-BY-4.0 | Chunked | 25 European languages. Very high throughput |
| Voxtral Mini 4B Realtime | 4B | Apache-2.0 | Yes. Configurable delay up to 2.4 s, with 480 ms recommended. Sources give the minimum as 80 or 240 ms | 13 languages. Two roundups say it wants a 16 GB GPU |
| Whisper large-v3 | 1.5B | MIT | No | Broadest language coverage. Batch |

All **[3P]** from several roundups. Operating systems also ship on-device recognizers. Verify their current APIs at build time.

### Turn detection

| Component | Detail | Evidence |
|---|---|---|
| Silero VAD | Small local speech detector. Says whether speech is present | [3P] |
| Smart Turn v3.2 | BSD 2-clause. Works on raw audio, so it hears prosody. 8 MB quantized CPU model, 23 languages. Runs only at pauses. Inference reported between about 10 ms and 65 ms | [Vendor], [3P] |
| LiveKit turn detector | Works on the transcript. Under 500 MB of memory. One version of its page gives about 25 ms. Own model licence | [Vendor] |

### Text to speech

Kokoro-82M (Apache-2.0) runs faster than real time on a CPU and has streaming servers. One server reports under 60 ms to the first audio chunk, while a competing vendor's benchmark reports open-source engines as far slower. **[3P]** Both are unverified, so measure.

## 7. Inference speed

| Host or model | Output speed | Time to first token | Evidence |
|---|---|---|---|
| GPT-6.1 Terra, public API | About 91 tokens per second | 1.3 s at low effort, 1.7 s at medium, 5.7 s at high. No figure for `none` | [3P] |
| Claude Haiku 5.5 | About 150 to 170 on a public tracker. Anthropic's cookbook reports a fitted 581 at medium effort. The two disagree | 0.75 s median on the tracker, effort unspecified. 0.50 s in the cookbook for a one-token reply to a 17k-token prompt | [3P], [Vendor] |
| Cerebras, Qwen 3.8 27B | About 1,850 tokens per second, vendor figure. Whether Cerebras serves it with image input is unverified | Not independently reported | [Vendor] |
| Cerebras, gpt-oss-120b | About 1,780 measured, 3,000 claimed | 1.59 s on a 10,000-token input in one independent measurement | [3P] |
| Groq, gpt-oss-120b | About 450 to 500 | 4.93 s on the same 10,000-token test. 0.8 to 1.5 s from fresh connections in a 30-day probe | [3P] |

What matters for OpenDive:

- **The public Terra is not the Skydive model.** At low effort its first token takes over a second in one tracker. Whether `none` effort is much faster is unknown and is the first thing to measure.
- **Reasoning effort dominates latency.** The same model can start answering in under a second or in over a minute. The actor must run at the lowest effort that still works.
- **Time to first token is noisy.** Connection reuse, region, queueing and input size each move it by hundreds of milliseconds.
- **Output length matters less on fast hosts.** At 90 to 200 tokens per second, a 50-token JSON tool call costs 250 to 550 ms and an 8-token command line 40 to 90 ms. At 1,500 tokens per second the difference is about 30 ms.
- **Image tokens cost input time.** Qwen-style models spend roughly width times height divided by 784 tokens, so about 1,340 tokens for a 1024 by 1024 image. **[3P]**

## 8. Choosing models by role

Starting points to be confirmed by benchmarks. Roles are defined in [../spec/06-providers.md](../spec/06-providers.md).

| Role | Cloud candidates | Local candidates |
|---|---|---|
| Text actor (index only) | A fast text model on a fast-inference host, Claude Haiku 5.5 at low effort, Gemini Flash | A small local text model, a local decider |
| Vision actor | GPT-6.1 Terra at `none` or low effort, Claude Haiku 5.5, Gemini 3.8 Flash, a fast-hosted open vision model, Holo4 through its API | Holo-3.1 4B or 9B, GUI-Owl-1.5 4B or 8B, an A3B mixture-of-experts model |
| Planner | GPT-6.3 Astra, Claude Opus 5.5 or Sonnet 5.5, Gemini 4, or an agent CLI | The largest model the machine can run |
| Decider | OpenAI Decisions API, Jev | Kev 4B, log-probability scoring on a local model |
| Live session | Gemini 3.8 or 4 Live, `gpt-realtime-2.1` or mini | MiniCPM-o 4.5 (experimental) |
| Speech to text | A hosted streaming recognizer, if the user accepts audio leaving the machine | Moonshine v2, Parakeet, the platform recognizer |
| Turn detection | Not needed | Silero VAD plus Smart Turn |
| Text to speech | Vendor voices | Kokoro, the platform voice |
