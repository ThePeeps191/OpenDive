# Open-source landscape

Snapshot: 2026-12-15. Everything about the projects below is their own description, read one day after Skydive launched. None was installed or run for this document. Star counts and features will have moved. Evidence tags are defined in [../README.md](../README.md#evidence-levels).

## 1. The field is already crowded

Web search and GitHub's topic page turned up at least ten open-source "Skydive alternatives" within a day of the launch. Most say they were built quickly with coding agents. This changes the question from "can an open version exist" to "why would someone pick this one".

| Project | Stack | Approach | Notable ideas | Licence |
|---|---|---|---|---|
| saadkamal/opensky | Electron, JavaScript | Many connections: ChatGPT plan through Codex, Gemini Live, OpenAI Realtime, routers, Ollama, a local omni model | Signed Mac and Windows builds, plus a Linux build. Publishes its own timing tests. Plain notes on what each connection sends | MIT |
| wr-web/openskydive | Python, browser console | WebSocket JPEG frames, incremental JSON parsing, two-tier safety, three latency tiers | Claims a static analysis of Skydive's app. Zero-permission virtual desktop demo. Fine-tunes a small omni model for actions | Apache-2.0 |
| Rikinshah787/open-skydive | Rust, one binary, egui | Agent loop, experimental live mode, and a local "reflex" engine | Reflex engine: the model hands a perception-action loop to local code. Skills in the `SKILL.md` format. MCP client | MIT or Apache-2.0 |
| walidboulanouar/freefall | Python brain, Swift menu-bar app | Planner writes one command per line, a decision model answers quick questions, a safety gate checks each line | Six timing clocks per action. Dry-run by default. Background mode. Refuses to start live mode without a working kill switch | MIT |
| AZERDSQ131/Open-Skydive | TypeScript on Node | Mistral models, always-on transcription, uses cua-driver for actions | Reuses an existing driver instead of writing one | Not checked |
| caoxing9/openskydive | Swift | MCP server so Claude Code or Codex can see and drive the Mac | MCP-only design | Not checked |
| Open-Dev-Society/OpenSkydive | Swift | Mac voice assistant that controls apps with several models | | Not checked |
| roowus/scuba | Python | Built on Cua | Reuse of Cua | Not checked |
| ericshang98/open-skydive | Swift | Local OCR, voice, interruptible computer use | Local OCR | Not checked |
| icodehq/opensky | Early development | Windows first, local models | Windows-first positioning | Not checked |
| themanojdesai/freedive | Planned | Fully local | Local-only positioning | Not checked |

All **[3P]**. One project also built an iPhone remote for the real Skydive, which shows demand for remote control.

### Numbers the projects report

| Measurement | Value | Source project |
|---|---|---|
| End of speech to first action request, Gemini Live | 1.16 to 1.31 s median | opensky |
| Local "scroll down" voice command, no screenshot | 0.31 to 0.37 s | opensky |
| Local label command | 7.7 ms median | opensky |
| Reflex engine on coloured targets | 42 ms average reaction, 1,442 clicks per minute | open-skydive |
| Virtual-desktop step with a small local action model | About 0.2 to 0.3 s | openskydive |
| Five typed judgments on one screenshot, decision API against generation | 736 ms against 2,619 ms | freefall |

None is comparable to OpenAI's numbers, and the projects say so. The reflex figure is colour-blob tracking, not model-driven control. They still show where the time goes: **anything that avoids a model call is one to two orders of magnitude faster than anything that makes one.**

### What these projects appear to lack

Judging only from their own descriptions: **[Inferred]**

- A shared, reproducible benchmark. Each measures something different.
- Chunked execution with local verification. Most still take one model call per action.
- A defended position on prompt injection beyond confirmations and keyword lists.
- Hybrid perception. Most choose either screenshots or the accessibility tree.
- Depth on subscriptions beyond "sign in through the Codex CLI".

These are guesses from reading, and some of these projects already ship things OpenDive only plans: a zero-permission demo, signed installers, a ChatGPT-plan connection, a reflex engine, per-action clocks.

## 2. Capability comparison

Every cell is **claimed** by the project's own README unless marked tested. Nothing here is tested yet. The first benchmark task for OpenDive is to run the leading two on the same tasks ([../spec/10-performance.md](../spec/10-performance.md#7-benchmark-suite)).

| Capability | opensky | openskydive | open-skydive | freefall | OpenDive, planned |
|---|---|---|---|---|---|
| Platforms | macOS, Windows, Linux | Windows first, others best effort | macOS | macOS | macOS, then Windows |
| Voice | Yes | Yes | Yes | Push to talk | Hold to talk, local recognition |
| Live session providers | Gemini Live, OpenAI Realtime | Adapters listed | Gemini Live, OpenAI Realtime | Both | Optional |
| ChatGPT plan | Through Codex | No | No | No | Official sign-in route, and Codex |
| Local models | Ollama and others | vLLM, own fine-tune | Ollama and others | Ollama and others | Yes, with an index-first path |
| Direct commands without a model | Some | Fast gate tier | Reflex engine | Local heuristics | Grammar plus menu index |
| Chunked actions with guards | Not described | Not described | Not described | One command per line, no guards described | Core design |
| Accessibility tree | Not described | No, listed as missing | Not described | Used for actions | Hybrid, index-first |
| Safety gate | Stop, permissions checklist | Two-tier | Allow, review, block | Per-line gate, dry-run default | Typed gate at dispatch, origin rules |
| Benchmark | Own timing tests | Virtual-desktop bench | Reflex bench | Timing logs, bench planned | Reproducible suite with a baseline mode |
| Zero-permission demo | No | Yes | No | Dry-run | Yes |

## 3. Building blocks worth reusing

### Cua

MIT-licensed infrastructure for computer-use agents. **[Vendor]**

| Part | What it is | Use for OpenDive |
|---|---|---|
| Cua Driver | Drives native apps **in the background** without taking the cursor or focus. Speaks MCP. macOS, Windows, Linux. Reads the accessibility tree. Its authors describe using private window-server interfaces on macOS | Optional action backend for Ghost mode ([../spec/04-action-language.md](../spec/04-action-language.md#10-executor-backends)). Avoids re-implementing fragile private-API work |
| Cua Bench | Tasks, evaluation and trajectory export | Candidate harness for accuracy runs |
| Lume | Local macOS and Linux virtual machines on Apple Silicon | Safe place to run benchmarks and red-team tests |
| CUA-S1 | Source for small decision models for computer-use choices. No weights published yet | Watch, not usable today |

A caution: a copy of the project's README describes the Cua desktop app as under a different, source-available licence. Only the MIT parts are candidates. Check the licence file of each part.

### Voice pipelines

| Project | Use |
|---|---|
| Pipecat | Open framework for realtime voice agents. Home of Smart Turn |
| LiveKit Agents | Realtime agent framework with adapters for OpenAI Realtime and Gemini Live, including video frame sampling |
| sherpa-onnx | Runs Moonshine, Parakeet and others locally with streaming |

OpenDive does not need a whole voice framework. It needs voice activity detection, streaming recognition and turn detection in-process. These projects are references and model sources. See [../spec/07-voice.md](../spec/07-voice.md).

### Agent frameworks and apps

| Project | Relevance |
|---|---|
| UI-TARS Desktop | Polished open desktop agent app. Reference for onboarding and operator UX |
| Agent S | Planner plus grounder composition. Reference for pairing a strong planner with a small grounding model |
| OpenCUA | Open models, data and tools. Reference for action formats and training data |
| OSWorld | The benchmark Skydive is measured on |
| Playwright | Its auto-waiting, actionability-checked actions are the model for OpenDive's target semantics |
| Peekaboo and similar MCP servers | Reference for macOS permission handling. One has already adapted to the macOS 27 permission rename |

### Protocols

| Protocol | Relevance |
|---|---|
| MCP | Tools for the agent, and a way to expose OpenDive to other agents |
| Agent Client Protocol (ACP) | One JSON-RPC interface to many coding-agent CLIs. Gemini CLI, Copilot and Cursor speak it natively. Claude and Codex through adapters |
| `SKILL.md` | Folder-per-skill instructions with a name and description. Already used by at least one of these projects, so skills could be shared |

## 4. Lessons to take

1. **Measure with named clocks.** Freefall's per-action timing log is the right instinct. OpenDive defines its clocks precisely in [../spec/10-performance.md](../spec/10-performance.md#2-clocks).
2. **Refuse to run without a working kill switch.**
3. **Dry-run first.** A mode that shows what would happen builds trust and makes demos safe.
4. **Be explicit about what each connection sends.** Opensky's table of what leaves the machine per provider is worth copying.
5. **Offer a zero-permission demo.** A virtual desktop in a window lets people try the agent, and lets CI test it, without granting control of a real machine.
6. **Hand narrow loops to local code.** The reflex idea generalizes: readiness detection, guards, waiting for a target.
7. **Do not copy private interfaces.** One project documents Skydive's private endpoints. Building on those would be fragile and a terms problem. OpenDive uses public, documented APIs only.

## 5. Build new, or fork

A Rust project with a reflex engine and a permissive licence already exists, so forking is a real option.

| | Fork an existing project | Build new |
|---|---|---|
| Time to a first demo | Days | Weeks |
| Fit with this spec | Poor. The gate as a type, ODL, hybrid perception and per-chunk scheduling are structural, not features to bolt on | Exact |
| Code quality known | No. The candidates are days old | Under the owner's control |
| Borrowing ideas and small pieces | Possible either way, with attribution under their licences | Same |

Recommendation: build new, and read the leading two closely first. This is an owner decision in [../plan/03-open-questions.md](../plan/03-open-questions.md).

## 6. Naming

- A GitHub organization named OpenDive already exists. Its public guidelines repository refers to blockchain development. **[3P]** The repository name is free, but search results and package names may collide.
- Several projects use "OpenSkydive" or "Opensky". "Skydive" is OpenAI's product name, and another company's agent platform also uses it. Keeping the word out of the project name is the right call.
- "OpenDive" is also close to "OpenAI". OpenAI's sign-in terms forbid impersonating it ([04-subscriptions-and-terms.md](04-subscriptions-and-terms.md#sign-in-with-chatgpt-terms)), so the plan route makes the name worth confirming.
- Before the first release, check the name on the package registries and domains the project will use.
