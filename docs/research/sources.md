# Sources

Read on 2026-12-14 and 2026-12-15. Most were read through a fetch service that summarizes pages, sometimes from a stored copy, so a detail may have been lost. A second pass fact-checked the research files against these sources and added the ones marked "second pass". Follow the link before relying on any single figure.

Reliability key: **A** primary vendor source. **B** established press or newsletter. **C** blog, aggregator, forum post or project README (self-described, unverified).

## Skydive

| Source | What it supports | Reliability |
|---|---|---|
| [OpenAI, "Meet Skydive"](https://openai.com/index/meet-skydive/) | Product behaviour, speed ratios and how they were measured, architecture summary, privacy, plans, limits | A |
| [OpenAI, Skydive appendix to the GPT-6.1 Terra system card](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive) | Model identity, two-tier safety stack, recall table, red teaming | A |
| [MacStories, first-look review](https://www.macstories.net/stories/openais-skydive-redefines-computer-use-again/) | Demo details, model choice rationale, limits, what is missing | B |
| [Engadget](https://www.engadget.com/2345641/chatgpt-can-now-use-your-computer-while-you-tell-it-what-to-do/) | Streaming architecture description, product-lead quote, plan hours, the no-training statement | B |
| [Fast Company](https://www.fastcompany.com/91658001/openai-skydive-ai-model-release) | Interleaved video and audio, research areas combined, demos, limited-time Plus access | B |
| [VentureBeat](https://venturebeat.com/orchestration/openai-unveils-skydive-a-persistent-audio-visual-agent-that-controls-your-entire-computer-by-voice-in-near-realtime) | Retention of flagged records, what is captured, no exclusion zones, no model choice. Second pass | B |
| [Forbes](https://www.forbes.com/sites/gabrielalinzainescu/2026/12/15/openais-skydive-runs-your-mac-by-voice-starting-at-100-a-month/) | Red-team findings count. Second pass | B |
| [Bloomberg, via Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/openai-let-users-control-computers-190009743.html) | Plus access planned. Second pass | B |
| [Latent Space AINews](https://latent.space/p/ainews-template-substack-style-6ccd999f58f86e89/) | WebRTC transport, streaming model based on Terra, click rate, reaction-time remark, shared usage pool, criticisms, early tests | B |
| [TechFlow](https://techflowpost.com/en-US/article/36211/openai-astra-skydive-slow-fast) | Paraphrase of an employee saying the model is modified | C |
| [The Decoder](https://the-decoder.com/openai-launches-skydive-to-let-chatgpt-control-computers-via-live-video/) | Corroborates the live-video design | B |
| [9to5Mac](https://9to5mac.com/2026/12/14/openai-teases-mysterious-livestream-announcement-today-dive-in/) | Teaser and launch timeline | B |
| [AppleScoop](https://applescoop.org/story/chatgpt-skydive-mac-what-it-is-who-gets-it-how-to-use) | Default shortcuts. Second pass | C |
| [OpenAI community thread](https://community.openai.com/t/meet-skydive-use-your-computer-at-the-speed-of-thought/1431315) | A user report on OS version. Second pass | C |
| [A social post transcribing the launch click test](https://x.com/alexmichael/status/2132558961962353040) | Absolute latency readings. Seen only as a search snippet. Second pass | C |
| [wr-web/openskydive README](https://github.com/wr-web/openskydive) | Claimed static analysis of the app bundle. Unverified | C |

## Models and APIs

| Source | What it supports | Reliability |
|---|---|---|
| [OpenAI model page, GPT-6.1 Terra](https://developers.openai.com/api/docs/models/gpt-6.1-terra) | Modalities, tools, endpoints, prices | A |
| [OpenAI model page, gpt-realtime-2.1](https://developers.openai.com/api/docs/models/gpt-realtime-2.1) and [mini](https://developers.openai.com/api/docs/models/gpt-realtime-2.1-mini) | Modalities, prices, context | A |
| [OpenAI model page, GPT-Live-1.1](https://developers.openai.com/api/docs/models/gpt-live-1.1) | Full-duplex voice model, no image or video, per-minute price | A |
| [OpenAI community, support reply on video in the Realtime API](https://community.openai.com/t/when-will-gpt-realtime-2-1-with-live-video-input-be-released-in-the-api/1392430/3) | Images accepted, native video has no timeline | A |
| [OpenAI API reference, Responses](https://developers.openai.com/api/reference/python/resources/responses) | Computer tool and a batched-actions field | A |
| [OpenAI, WebSocket mode guide](https://developers.openai.com/api/docs/guides/websocket-mode), corroborated by [Microsoft's page for the same API](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/websockets) | Persistent connection, continuation, `generate: false` warm-up. Second pass | A |
| [OpenAI, prompt caching guide](https://developers.openai.com/api/docs/guides/prompt-caching) and [cookbook](https://developers.openai.com/cookbook/examples/prompt_caching_201) | Cache minimum, what breaks caches, small first-token gain. Second pass | A |
| [Releasebot, OpenAI release notes](https://releasebot.io/updates/openai) | GPT-6.3 Astra date and media understanding | C |
| [Lindy on GPT-6.1 Terra](https://www.lindy.ai/blog/gpt-6-1-terra) | Price, context, output speed and first-token times by effort | C |
| [DEV on Terra](https://dev.to/yong_yu_f98e15562e9b120a0/gpt-61-terra-at-15-first-computer-call-the-none-effort-knob-and-the-272k-price-cliff-j1a) | The `none` effort and the 272k price step | C |
| [Google, Live API capabilities](https://ai.google.dev/gemini-api/docs/live-api/capabilities) | Models, 1 fps video, audio formats, session limits, tool calling. Stored copy from early November | A |
| [9to5Google on Gemini 4 Live](https://9to5google.com/2026/12/02/gemini-4-live/) and [kingy.ai](https://kingy.ai/blog/gemini-4-live-guide/) | Release, proactive video, first-audio timing, missed screen changes. Second pass | B, C |
| [Google, Computer Use](https://ai.google.dev/gemini-api/docs/computer-use) and [fourweekmba](https://fourweekmba.com/ai-gemini-computer-use-reaches-ga-388-days-after-first-preview/) | Supported models, availability, pricing change | A, C |
| [Anthropic, computer use tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool) and [changelog](https://claude.com/changelog/computer-use-generally-available) | Toolset version, supported models, zoom, batch actions, date | A |
| [Anthropic, prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) | Minimum prefix, pre-warming with `max_tokens: 0`, invalidation rules. Second pass | A |
| [Anthropic, latency optimization cookbook](https://platform.claude.com/cookbook/latency-optimization-latency-optimization), [fast mode](https://platform.claude.com/docs/en/build-with-claude/fast-mode), [Opus 5.5 migration guide](https://platform.claude.com/docs/en/models/opus-5-5/migration-guide) | Effort and fast-mode effects, prefill and sampling restrictions. Second pass | A |
| [BenchLM, OSWorld 2.1](https://benchlm.ai/benchmarks/osworld-2-1) and [LLMLearner](https://llmlearner.com/rankings/osworld-2-1) | Leaderboard snapshot | C |
| [Scholar Compass, OSWorld 2.1](https://scholarcompass.net/en/tasks/computer-use-agents/benchmarks/osworld-2-1) | Strict against partial scores | C |
| [vanja.io on Skydive](https://vanja.io/chatgpt-skydive/) | Terra's OSWorld 2.1 score from OpenAI's chart | C |
| [H Company, Holo4](https://hcompany.ai/newsroom/holo4) and [its 27B model card](https://huggingface.co/Hcompany/Holo4-27B) | Sizes, licences, vendor scores | A |
| [XLANG, OpenCUA](https://github.com/xlang-ai/OpenCUA) | Sizes, scores | A |
| [Mobile-Agent-v3.5 paper (GUI-Owl-1.5)](https://arxiv.org/pdf/2602.16855) | Grounding and agent scores | A |
| [local-studio issue 109](https://github.com/baney75/local-studio/issues/109) | Survey table of local models, licences, injection caveat | C |
| [Kimi K3.1 Pro overview](https://deepinfra.com/blog/kimi-k3-1-pro-model-overview) and [self-hosting note](https://www.orcarouter.ai/blog/kimi-k3-1-pro-weights-released-self-hosting-cost) | Size, licence, context, weight size | C |
| [OpenBMB, MiniCPM-o](https://github.com/OpenBMB/MiniCPM-V) and [model card](https://huggingface.co/openbmb/MiniCPM-o-4_5) | Full-duplex omni model, running on a Mac | A |
| [KDnuggets on open omni models](https://www.kdnuggets.com/5-open-source-omni-ai-models-that-handle-text-images-audio-and-video) | Qwen3-Omni | C |

## Decision models

| Source | What it supports | Reliability |
|---|---|---|
| [cellcog, Decisions API](https://cellcog.ai/blog/openai-decisions-api/) | Endpoint, question types, limits, price, comparison with Jev | C |
| [TechCrunch, Decisions API availability](https://techcrunch.com/2026/10/22/openai-makes-its-jev-competitor-widely-available-as-decision-model-competition-heats-up/) | Timeline, OpenAI's latency figures, other entrants | B |
| [LiteLLM on Jev image input](https://docs.litellm.ai/blog/typesafe_jev_images) | Experimental image input in Jev. Second pass | C |
| [Victor Dibia, how Jev works](https://victordibia.com/explainers/jev/) | Scoring explanation, latency range, price | C |
| [samcodeman on Jev and Kev](https://www.samcodeman.com/writing/jev-new-shape-of-llm-decision-model) | Question types, Kev sizes and timing, calibration caveats | C |
| [Cua, CUA-S1 model card](https://github.com/trycua/cua/blob/main/libs/cua-s1/MODEL_CARD.md) | Status of CUA-S1 | A |

## Speech and inference speed

| Source | What it supports | Reliability |
|---|---|---|
| [Pinggy](https://pinggy.io/blog/best_open_source_self_hosted_speech_to_text_models/), [Micdrop](https://micdrop.dev/blog/top-open-source-speech-to-text-models), [andrew.ooo](https://andrew.ooo/answers/best-on-device-speech-to-text-models-edge-ai-assistants-2026/), [capz](https://capz.app/blog/best-open-source-speech-to-text-models) | Speech-to-text model comparison. They disagree on some details | C |
| [Pipecat Smart Turn](https://github.com/pipecat-ai/smart-turn) | Turn detection model | A |
| [LiveKit turn detector](https://pypi.org/project/livekit-plugins-turn-detector) | Text-based turn detection | A |
| [Bitdoze, open-source TTS](https://www.bitdoze.com/best-open-source-tts/) | Kokoro licence and size. Not re-checked | C |
| [freellmapi, Groq and Cerebras](https://freellmapi.co/groq-vs-cerebras) and [deai.org](https://www.deai.org/news/cerebras-vs-groq) | Throughput and first-token figures | C |
| [DEV, 30 days of latency data](https://dev.to/max_bob/fastest-ai-inference-api-in-2026-30-days-of-latency-data-for-groq-cerebras-sambanova-and-43-386k) | First-token times from fresh connections | C |
| [modelgrep, Claude Haiku 5.5](https://modelgrep.com/models/anthropic/claude-haiku-5.5) | Speed and first-token tracker | C |

## Open-source projects

| Source | What it supports | Reliability |
|---|---|---|
| [GitHub topic: skydive](https://github.com/topics/skydive) | Some of the projects. Others were found by web search | C |
| [saadkamal/opensky](https://github.com/saadkamal/opensky) | Connections, timings, costs | C |
| [Rikinshah787/open-skydive](https://github.com/Rikinshah787/open-skydive) | Reflex engine, live timings | C |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | Command-per-line planner, timing clocks, safety defaults | C |
| [trycua/cua](https://github.com/trycua/cua), [Cua Driver](https://cua.ai/cua-driver) and [the driver's README](https://github.com/trycua/cua/blob/main/libs/cua-driver/README.md) | Background driver, MCP, bench, licence | A |
| [Cua on macOS window internals](https://github.com/trycua/cua/blob/main/blog/inside-macos-window-internals.md) | Use of private window-server interfaces | A |
| [OpenDive organization on GitHub](https://github.com/OpenDive/dev-guidelines) | Existing use of the name | C |

## Subscriptions and protocols

| Source | What it supports | Reliability |
|---|---|---|
| [Anthropic, Claude Code legal and compliance](https://code.claude.com/docs/en/legal-and-compliance) | Authentication and credential rules, conditions for products that run Claude Code. Second pass | A |
| [Anthropic, Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview) | The "unless previously approved" restriction. Second pass | A |
| [Anthropic support, Agent SDK with a Claude plan](https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan) | What draws from subscription limits | A |
| [Anthropic, streaming input mode](https://code.claude.com/docs/en/agent-sdk/streaming-vs-single-mode), [headless mode](https://code.claude.com/docs/en/headless), [authentication](https://code.claude.com/docs/en/authentication) | Persistent sessions, images, interrupts, bare mode, key precedence | A |
| [Open documentation issue on anthropics/claude-code](https://github.com/anthropics/claude-code/issues/115817) | The unanswered question about desktop apps running the user's Claude Code. Second pass | C |
| [The Register](https://www.theregister.com/2026/02/20/anthropic_clarifies_ban_third_party_claude_access), [Gigazine](https://gigazine.net/gsc_news/en/20260220-anthropic-third-party-block), [The Next Web](https://thenextweb.com/news/anthropic-openclaw-claude-subscription-ban-cost/), [Axios](https://axios.com/2026/04/06/anthropic-openclaw-subscription-openai) | Policy history. Second pass | B |
| [OpenAI, Sign in with ChatGPT terms](https://openai.com/policies/sign-in-with-chatgpt-terms/) | Developer obligations. Second pass | A |
| [OpenAI, plan usage overview](https://developers.openai.com/siwc/token-sharing-open-source), [preview limitations](https://developers.openai.com/siwc/token-sharing-open-source/preview-limitations), [Codex app-server](https://developers.openai.com/siwc/token-sharing-open-source/codex-app-server), [quickstart](https://developers.openai.com/siwc/quickstart) | Flow, request rules, supported inputs, eligibility | A |
| [OpenAI help, using your plan in other apps](https://help.openai.com/en/articles/20001542-using-your-chatgpt-plan-in-other-apps-and-sites) and [consumer page](https://learn.chatgpt.com/docs/sign-in-with-chatgpt) | What users see, eligible plans | A |
| [OpenAI, Codex authentication](https://developers.openai.com/codex/auth) and [auth notes](https://learn.chatgpt.com/docs/auth) | Sign-in methods, API-key recommendation for programmatic use | A |
| [OpenAI, the Codex App Server](https://openai.com/index/unlocking-the-codex-harness/) | App-server design | A |
| [WorkOS](https://workos.com/blog/sign-in-with-chatgpt-plan-usage-scope), [eesel](https://www.eesel.ai/blog/sign-in-with-chatgpt), [apidog](https://apidog.com/blog/sign-in-with-chatgpt/) | Scope, caps, partner list, token lifetimes | C |
| [appmorphy](https://www.appmorphy.com/blog/use-claude-subscription-in-other-apps), [dbggr](https://dbggr.dev/articles/claude-chatgpt-subscription-coding-tools/), [tech-insider](https://tech-insider.org/ie/claude-code-agent-pricing-split-2026/) | Policy commentary | C |
| [Zed, Agent Client Protocol](https://zed.dev/acp) | ACP and supporting agents | A |

## Platforms

| Source | What it supports | Reliability |
|---|---|---|
| [Apple developer forums, macOS 27.3 event taps](https://developer.apple.com/forums/thread/857997) | Permission changes in 27.3, Input Monitoring for event taps | B |
| [Wojciech Kulik on the macOS 27.3 permission](https://wojciechkulik.pl/blog/macos-27-3-new-accessibility-permission-warning-is-beyond-ridiculous/) and [DEV](https://dev.to/alanwest/macos-273-accessibility-warning-keeps-popping-up-dont-reset-your-permissions-55nj) | Rename history and the split into two settings | C |
| [Peekaboo pull request 1078](https://github.com/openclaw/Peekaboo/pull/1078) | macOS 27 Settings row names | C |
| [A password-manager community thread on secure input](https://www.1password.community/1password-at-work-58/secure-input-blocking-other-apps-event-taps-25015/index1.html) | Secure input left on in the background. Second pass | C |
| [GNOME, remote desktop and screen casting](https://live.gnome.org/Projects/Mutter/RemoteDesktop) | Portal APIs on Wayland | A |
| [libei portal tracking issue](https://gitlab.freedesktop.org/libinput/libei/-/issues/1) | Portal support by desktop | A |

## Not found

- Skydive's frame rate, resolution or token rates.
- Absolute Skydive latencies in OpenAI's own text. The figures in circulation were read off a video by third parties.
- Any independent measurement of Skydive's speed claims.
- Skydive-specific prompt-injection results.
- A public statement from OpenAI on why the product is called Skydive.
- An official answer from Anthropic on whether a desktop app may run a user's own Claude Code under their subscription.
