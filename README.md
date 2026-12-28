# gopher-harness

[![CI](https://github.com/breskos/gopher-harness/actions/workflows/ci.yml/badge.svg)](https://github.com/breskos/gopher-harness/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

<img src="https://breskos.com/wp-content/uploads/2026/11/gopher.png" alt="The gopher-harness logo" width="100" height="100">

**A local-first AI harness in Go.** Connect, run and schedule your local model backends — LLMs, vision, speech and image models — and build reliable multimodal pipelines on top of them. Compute locally, reach out to cloud APIs only when you allow it. One binary, no cgo.

> **Status: early design.** There is no usable code yet. This README describes where the project is heading and how we plan to get there. Feedback, ideas and design discussions are very welcome — open an issue or a discussion.

---

## Background

I already run a similar harness locally on my own machines and use it in production. Local models do the work, several backends are wired together into pipelines, and the data stays on my own hardware.

Building it also showed me how much is still missing in the local AI ecosystem. The inference engines have become excellent, but everything around them — orchestration, scheduling, reliability, control over what leaves the machine — is usually left to each user and a pile of scripts.

So instead of keeping my harness as a private tool, I am now rebuilding it from the ground up as an open community project: with everything I have learned from running it, but designed for everyone's backends, hardware and use cases, and written in Go so that it stays small, fast and easy to deploy. If you run models locally and know this pain, I would love to build it together with you.

— Alexander ([@breskos](https://github.com/breskos))

---

## Why

Running models locally has become easy. Making them *work together* has not.

A real workload rarely fits a single model: turning a folder of videos into searchable summaries needs ffmpeg, a speech-to-text model, a vision model and an LLM — each served by a different backend, all competing for the same GPU. Small local models are fast and private, but they break JSON, hallucinate tool calls and need retries, validation and sometimes a bigger model to fall back on. Today this usually ends up as a fragile Python script with a for-loop.

gopher-harness is the control layer above the backends you already use:

- **It connects backends instead of replacing them.** Ollama, llama.cpp, vLLM, whisper.cpp, stable-diffusion.cpp and ComfyUI stay your inference engines. The harness starts, supervises, routes and schedules them.
- **It makes non-deterministic models behave deterministically where it matters.** Schema validation, retries, repair, escalation to stronger models, hard budgets and timeouts are enforced in code — not hoped for in a system prompt.
- **It keeps your data local by default.** Cloud providers like OpenAI, Anthropic or Gemini are first-class backends, but a step only leaves your machine if your pipeline explicitly allows it, within a budget you set.
- **It is built to be operated, not babysat.** Resumable runs, content-addressed caching, full tracing and a web UI that shows exactly which step ran where, how long it took and what it cost.

## Design principles

1. **Local-first, private by default.** Nothing leaves the machine unless a policy allows it. No telemetry.
2. **Single binary, no cgo.** Cross-compiles to Linux, macOS and Windows on amd64 and arm64. Runs on a workstation, a mini PC or a NAS. Backends are spoken to over HTTP or run as supervised processes — never linked in.
3. **Not an inference engine.** We orchestrate existing backends and benefit from every improvement they make.
4. **The file is the source of truth.** Pipelines and prompt templates are plain files that you can diff, review and version in git. The web UI is an editor for those files, never a second world.
5. **Deterministic control around non-deterministic models.** Budgets, policies, validation and retries live in Go code, driven by `context.Context`.
6. **Multimodal from day one.** Text, images, audio and video are all first-class artifacts that stream through pipelines without being held in memory.
7. **Library first, product second.** Everything the binary does is available as a Go package, with small, composable interfaces.

## Architecture

```mermaid
flowchart TB
    subgraph IF["Interfaces"]
        direction LR
        UI["Web UI<br/>pipeline editor · run monitor"]
        CLI["CLI"]
        API["REST API · SSE events"]
    end

    subgraph CTL["Control layer"]
        direction LR
        PIPE["Pipelines<br/>YAML / JSON"]
        TPL["Prompt template library<br/>variants · tests · evals"]
        POL["Policies & budgets<br/>remote access · cost · time"]
    end

    subgraph ENG["Engine"]
        direction LR
        ART["Artifact store<br/>content-addressed · streaming"]
        RUN["Step runner<br/>validate · retry · escalate · resume"]
        SCHED["Scheduler<br/>VRAM · queues · priorities"]
        OBS["Tracing<br/>OpenTelemetry · logs · costs"]
    end

    subgraph LOCAL["Local backends · supervised processes"]
        direction LR
        L1["Ollama · llama.cpp · vLLM"]
        L2["whisper.cpp · Kokoro · Piper"]
        L3["stable-diffusion.cpp · ComfyUI"]
        L4["ffmpeg & other tools"]
    end

    subgraph REMOTE["Remote backends · opt-in"]
        direction LR
        R1["OpenAI · Anthropic · Gemini"]
        R2["OpenRouter · Mistral · Groq · ..."]
    end

    IF --> CTL
    CTL --> ENG
    ENG --> LOCAL
    ENG -.->|"only if policy allows"| REMOTE
```

| Layer | Responsibility |
|---|---|
| **Interfaces** | The web UI, the CLI and the HTTP API are all clients of the same engine. The UI is embedded into the binary. |
| **Control layer** | Pipelines describe *what* happens, prompt templates describe *how* a model is asked, policies describe *what is allowed*. |
| **Engine** | Runs steps, stores artifacts by content hash (which gives caching and resume for free), schedules GPU-heavy work across backends and traces everything. |
| **Backends** | Each backend declares capabilities — chat, vision, embeddings, transcription, speech, image generation — and implements only what it can do. Local ones can be started and supervised by the harness. |

## What a pipeline will look like

A typical example: turn a folder of videos into structured summaries, fully locally, with one hard case allowed to escalate to a cloud model.

```mermaid
flowchart LR
    V["videos/*.mp4"] --> F["ffmpeg<br/>extract audio + keyframes"]
    F -->|audio| W["whisper<br/>transcribe"]
    F -->|frames| VI["local vision model<br/>describe frames"]
    W --> L["local LLM<br/>summarize → JSON"]
    VI --> L
    L -->|schema valid| O["digest.json"]
    L -.->|"3× invalid, if allowed"| C["cloud model<br/>escalation"]
    C --> O
```

```yaml
# video-digest.yaml — illustrative only, the format is not final
name: video-digest

inputs:
  videos: { type: collection<video>, from: ./videos }

policy:
  allow_remote:
    steps: [digest]          # only this step may leave the machine
    budget: { usd: 2.00 }    # hard limit for the whole run

steps:
  - id: split
    uses: ffmpeg/extract
    for_each: inputs.videos
    with: { audio: wav, keyframes: every_30s }

  - id: transcribe
    uses: model/transcribe
    backend: whisper
    input: split.audio

  - id: describe
    uses: model/chat
    backend: local-vision
    template: frame-caption
    input: split.keyframes

  - id: digest
    uses: model/chat
    backend: ollama/qwen3:8b
    template: video-digest@2
    input: [transcribe.text, describe.captions]
    output: { schema: schemas/digest.json }
    retry: { attempts: 3, on: schema_error }
    escalate: [ollama/qwen3:32b, anthropic/claude-sonnet]
```

```bash
gopher-harness run video-digest.yaml
```

If the run is interrupted, running it again picks up where it stopped: every finished step is cached by the hash of its inputs, configuration and model.

---

## Roadmap

The way to the full harness is split into seven milestones, each ending in a release that is useful on its own. The [roadmap](ROADMAP.md) lists every task, what each release has to deliver and when it counts as done.

| # | Release | Focus | After this release you can … |
|---|---|---|---|
| 0 | — | Foundations | contribute, discuss and shape the core design |
| 1 | `v0.1` | Engine & CLI | run reliable multimodal pipelines from the command line, locally and with cloud escalation |
| 2 | `v0.2` | Server, Web UI & templates | run pipelines as a service, watch them live and test prompt templates across models |
| 3 | `v0.3` | Visual editor & GPU scheduler | build pipelines by clicking and share one GPU between many models |
| 4 | `v0.4` | Modalities, agents & extensions | generate images and speech, use MCP tools in agent steps, write your own extensions |
| 5 | `v0.5` | Community library & security | share and install pipelines safely |
| 6 | `v1.0` | Stable release | rely on the pipeline format and the APIs for years |

---

## Contributing

The project is at the very beginning, which is the best time to shape it. Useful contributions right now:

- Feedback on the vision and the [roadmap](ROADMAP.md)
- Use cases from your own local AI setup — which pipelines would you build? Open a [use case issue](https://github.com/breskos/gopher-harness/issues/new?template=use_case.yml).
- Experience with specific backends and their quirks
- Proposals for the [design documents](docs/design/) listed in Milestone 0

Later on, most contributions will not need deep knowledge of the core: a new backend adapter, a step type or a prompt template is a self-contained piece of Go code or a single file.

Read the [contribution guide](CONTRIBUTING.md) to get started. Everyone taking part follows the [code of conduct](CODE_OF_CONDUCT.md); how decisions are made is described in [GOVERNANCE.md](GOVERNANCE.md). Please report security issues privately as described in [SECURITY.md](SECURITY.md). Changes are listed in the [changelog](CHANGELOG.md).

## License

[Apache License 2.0](LICENSE)
