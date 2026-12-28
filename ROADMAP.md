# Roadmap

The way to the full harness is split into seven milestones. Each one ends in a release that is useful on its own and lists what it has to deliver and when it counts as done. Milestone 1 is split into pre-releases so that there is something to try early.

The order and the details will change as we learn. Progress is tracked in GitHub issues and milestones; this file is the map. Until `v1.0`, minor versions may change the pipeline format and the APIs; every breaking change is listed in the [changelog](CHANGELOG.md) with migration notes.

| # | Release | Focus | After this release you can … | Status |
|---|---|---|---|---|
| 0 | — | Foundations | contribute, discuss and shape the core design | in progress |
| 1 | `v0.1` | Engine & CLI | run reliable multimodal pipelines from the command line, locally and with cloud escalation | planned |
| 2 | `v0.2` | Server, Web UI & templates | run pipelines as a service, watch them live and test prompt templates across models | planned |
| 3 | `v0.3` | Visual editor & GPU scheduler | build pipelines by clicking and share one GPU between many models | planned |
| 4 | `v0.4` | Modalities, agents & extensions | generate images and speech, use MCP tools in agent steps, write your own extensions | planned |
| 5 | `v0.5` | Community library & security | share and install pipelines safely | planned |
| 6 | `v1.0` | Stable release | rely on the pipeline format and the APIs for years | planned |

```mermaid
flowchart LR
    M0["0 · Foundations"] --> M1["1 · Engine & CLI"]
    M1 --> M2["2 · Server & Web UI"]
    M2 --> M3["3 · Editor & scheduler"]
    M2 --> M4["4 · Modalities, agents,<br/>extensions"]
    M3 --> M5["5 · Community & security"]
    M4 --> M5
    M5 --> M6["6 · v1.0"]
```

## Milestone 0 — Foundations

*Goal: a project that people can contribute to from the first day, and a core design that has been discussed in public before code depends on it.*

### 0.1 Repository & tooling
- [x] Go module `github.com/breskos/gopher-harness`
- [ ] Package layout (`core`, `backends/…`, `steps/…`, `server`, `ui`, `cmd/gopher-harness`)
- [x] Go version policy: support the two most recent Go releases
- [x] CI on Linux, macOS and Windows: build, `go vet`, `go test -race`, `golangci-lint`, `govulncheck`
- [x] Cross-compilation check for amd64 and arm64 with `CGO_ENABLED=0`
- [x] Automated dependency updates
- [ ] Coverage reporting
- [ ] Release pipeline with GoReleaser: binaries, checksums, SBOM, signed artifacts

### 0.2 Community setup
- [x] `CONTRIBUTING.md` with development setup, coding conventions and review process
- [x] Code of conduct and `SECURITY.md` with a private disclosure channel
- [x] Issue templates: bug, feature, backend request, use case
- [x] Pull request template
- [ ] Labels (`good first issue`, `help wanted`, `area/*`, `milestone/*`)
- [ ] GitHub Discussions with categories for ideas, questions, show & tell and design
- [x] Short governance note: who decides, how maintainers are added

### 0.3 Design documents

Written in [`docs/design/`](docs/design/), each moving from *proposed* through public discussion to *accepted*.

- [x] Design process and template
- [ ] Artifact model: types, MIME, content addressing, streaming, collections
- [ ] Message model: multimodal parts, tool calls, usage, provider-specific extensions without lowest-common-denominator lock-in
- [ ] Capability model: one small interface per capability (chat, embed, transcribe, speak, generate image)
- [ ] Pipeline format: structure, references between steps, typed inputs and outputs, versioning
- [ ] Policy model: remote access, budgets, permissions
- [ ] Error model: retryable, validation, budget, policy, backend unavailable, cancelled
- [ ] Configuration: backend definitions, global settings, secrets, data directory layout
- [ ] No-cgo policy: how external tools and backends are integrated
- [ ] Versioning and compatibility policy for the pipeline format, the Go API and the HTTP API

### 0.4 Spikes

Throwaway code to test the designs before they are accepted.

- [ ] End to end: CLI → local model → JSON validated against a schema
- [ ] Streaming responses through `iter.Seq2`
- [ ] ffmpeg as a supervised subprocess with progress and cancellation

**Done when:** CI is green on all platforms, the artifact, message, capability and pipeline designs are accepted, and a newcomer finds a `good first issue` to start with.

## Milestone 1 — Engine & CLI (`v0.1`)

*Goal: reliable multimodal pipelines from the command line, with local and cloud backends.*

### `v0.1.0-alpha.1` — Hello pipeline

- [ ] Core types: `Artifact` (text and JSON first), `Message`, `Step`, `Pipeline`, `Run`
- [ ] Backend configuration file with environment variable interpolation for secrets
- [ ] OpenAI-compatible chat backend, blocking and streaming, tested against Ollama and llama-server
- [ ] Steps: `file/read`, `file/write`, `model/chat`
- [ ] Prompt rendering with Go `text/template`
- [ ] Pipeline parser for format `v1alpha1` in YAML and JSON
- [ ] Reference resolution between steps, DAG construction, cycle detection
- [ ] Sequential execution
- [ ] Typed errors following the error model
- [ ] CLI: `run`, `validate`, `version`

**Done when:** a pipeline that reads a file, asks a local model and writes the answer runs on Linux, macOS and Windows.

### `v0.1.0-alpha.2` — Multimodal

- [ ] Content-addressed artifact store on disk, with a `gc` command to clean up
- [ ] Artifact types for image, audio, video and collections; MIME detection
- [ ] Image parts in chat messages for vision models
- [ ] `Transcribe` capability via OpenAI-compatible endpoints, with timestamped segments
- [ ] `Embed` capability
- [ ] ffmpeg steps: probe, extract audio, extract keyframes (by interval or scene change), resample, cut
- [ ] ffmpeg discovery and version check with a helpful error if it is missing
- [ ] Text steps: chunk (by characters, tokens or headings), split, join
- [ ] `for_each` fan-out over collections, gather results
- [ ] Input adapters for text, Markdown, JSON, CSV, images, audio and video
- [ ] PDF input through an external converter, or page images for a vision model

**Done when:** the video digest example above runs end to end on local backends.

### `v0.1.0-alpha.3` — Reliability

- [ ] Parallel execution with a bounded worker pool
- [ ] Concurrency limits per backend and globally
- [ ] Structured output: JSON Schema from file, schema generation from Go structs for library users
- [ ] Constrained decoding where the backend supports it (JSON schema response formats, grammars)
- [ ] Validation of every structured output, repair prompt on failure
- [ ] Retry policies: attempts, exponential backoff with jitter, which error classes to retry
- [ ] Escalation chains: an ordered list of models, the reason for every escalation recorded
- [ ] Timeouts per step and per run; clean shutdown on Ctrl-C
- [ ] Cache key from inputs, step configuration, template version, model and parameters
- [ ] Resume of interrupted runs; `--no-cache` to force recomputation
- [ ] `continue_on_error`: failed items do not stop the other branches
- [ ] Run state in an embedded, pure-Go database

**Done when:** a run over 1,000 documents that is killed halfway repeats no finished work after a restart, and invalid outputs are retried and escalated exactly as configured.

### `v0.1.0-beta.1` — Control & cloud

- [ ] Native Anthropic adapter: messages, streaming, tool use, prompt caching, extended thinking, vision
- [ ] Ready-made profiles for OpenAI-compatible cloud providers (OpenAI, OpenRouter, Mistral, Groq and others)
- [ ] `allow_remote` per pipeline and per step, denied by default
- [ ] Check before every run that lists all steps which may leave the machine
- [ ] Budgets for tokens, cost in USD, wall time and number of steps, enforced across retries and escalations
- [ ] Bundled cost table per model, overridable in the configuration
- [ ] `plan` command: show the execution plan and a cost estimate without running anything
- [ ] Prompt template file format: typed inputs, output schema, version (`name@version`)
- [ ] Per-model template variants with pattern matching on model names
- [ ] Restricted template function set
- [ ] `templates list` and `templates render`

**Done when:** a pipeline with a remote escalation never leaves the machine unless allowed, and stops cleanly when its budget is used up.

### `v0.1.0` — Release

- [ ] Structured logs with `log/slog`
- [ ] OpenTelemetry traces following the GenAI semantic conventions, exported via OTLP
- [ ] Token and cost accounting per step, per run and per backend
- [ ] `inspect`: run report for humans and as JSON (durations, tokens, cost, retries, escalations, local vs. remote)
- [ ] `backends list` and `backends check`
- [ ] `init`: scaffold a new pipeline project
- [ ] Shell completion
- [ ] Record / replay backend and golden tests for all examples
- [ ] Docs: quickstart with Ollama in five minutes, concepts, pipeline reference generated from the JSON Schema
- [ ] Backend guides: Ollama, llama.cpp, vLLM, whisper.cpp, OpenAI, Anthropic
- [ ] Examples: invoice extraction, meeting audio to minutes, video digest, image tagging, document classification with escalation
- [ ] Install script, Homebrew tap and container image

**Done when:** a new user installs the binary, completes the quickstart and runs an example without reading any source code.

**Not in `v0.1`:** server, web UI, process supervision, image generation, agents.

## Milestone 2 — Server, Web UI & templates (`v0.2`)

*Goal: run pipelines as a service, see what happens inside them and find the right prompt for each model.*

### 2.1 Server & API
- [ ] `serve` command
- [ ] REST API for pipelines, runs, artifacts, backends and templates
- [ ] OpenAPI specification and a generated Go client
- [ ] Server-Sent Events for run and step lifecycle, logs and streamed tokens
- [ ] Persistent job queue that survives restarts; cancel and retry runs
- [ ] Retention policy for old runs and artifacts
- [ ] Binds to `127.0.0.1` by default; token authentication required when exposed; optional TLS

### 2.2 Process supervision
- [ ] Managed backends: command, arguments, environment and port in the configuration
- [ ] Start on demand, stop after an idle timeout
- [ ] Health checks and restart with backoff
- [ ] Capture of backend logs
- [ ] Presets for llama-server and the whisper.cpp server

### 2.3 Web UI foundation
- [ ] Design document for the frontend stack
- [ ] Build that produces static assets embedded into the binary with `embed.FS`
- [ ] Layout, navigation, light and dark theme, login

### 2.4 Web UI views
- [ ] Dashboard: running and recent runs, backend health, spend
- [ ] Run list with filters
- [ ] Run detail: live DAG, step timeline, logs, retries and escalations
- [ ] Remote steps clearly marked, with their cost
- [ ] Artifact viewers: text, JSON tree, image, audio with transcript, video with keyframes
- [ ] Backend view: status, loaded models, resource usage
- [ ] Start a run from a form generated from the pipeline's inputs, including file upload

### 2.5 Template library & evals
- [ ] Template browser and editor with live rendering
- [ ] Test case format: example inputs and expected outputs
- [ ] `test` command
- [ ] Scorers: schema validity, exact match, field match, regular expressions, numeric tolerance, optional model-as-judge
- [ ] Model comparison matrix in the CLI and the UI
- [ ] Eval history and regression warnings when a template changes

### 2.6 Backends & retrieval
- [ ] Native Gemini adapter
- [ ] Batched embeddings
- [ ] Embedded, pure-Go vector store
- [ ] Steps: index, retrieve, rerank
- [ ] Persistent collections across runs

### 2.7 Replay
- [ ] Record mode for real runs
- [ ] Replay a run from recorded model responses
- [ ] Diff two runs step by step

**Done when:** you start a run in the browser, follow it live, inspect every artifact and compare one template across three models without touching the CLI.

**Not in `v0.2`:** visual editing, cross-backend GPU scheduling.

## Milestone 3 — Visual editor & GPU scheduler (`v0.3`)

*Goal: build pipelines by clicking, and let the harness manage scarce GPU memory across all backends.*

### 3.1 Visual pipeline editor
- [ ] Design document: mapping between graph and file, keeping comments and formatting intact
- [ ] Node editor with typed ports (text, image, audio, video, JSON, collections)
- [ ] Connection validation based on port types
- [ ] Step palette with search, fed by all registered step types and templates
- [ ] Inspector panel generated from each step's configuration schema
- [ ] Inline template editing
- [ ] Validation errors shown on the affected nodes
- [ ] Undo / redo and automatic layout
- [ ] Diff against the saved file; saving writes clean, readable YAML
- [ ] Run from the editor and watch progress on the same graph

### 3.2 Resource model
- [ ] GPU detection and memory reporting for NVIDIA, AMD and Apple Silicon
- [ ] Resource declarations per model: estimated memory, load time
- [ ] Estimates from model size and quantization, refined by measurements on first load

### 3.3 Scheduler
- [ ] Global queue across all runs
- [ ] Placement of models onto GPUs
- [ ] Load and unload through managed backends and backend APIs
- [ ] Cooperation with backends that manage their own models (e.g. Ollama keep-alive, llama-swap)
- [ ] Phase grouping: all work for one model before switching to the next
- [ ] Priorities and fair sharing between concurrent runs
- [ ] Protection against thrashing (hysteresis, minimum residency)
- [ ] CPU fallback policy
- [ ] Scheduler view in the UI: which model ran on which GPU when

### 3.4 Containers
- [ ] Optional Docker / Podman launcher for managed backends, with GPU passthrough

**Done when:** a pipeline that needs a speech model, a vision model and an LLM runs on a single 24 GB GPU without running out of memory, with fewer model switches than a naive order.

## Milestone 4 — Modalities, agents & extensions (`v0.4`)

*Goal: cover image and speech generation, add agentic steps and open the harness for extensions.*

### 4.1 Image generation
- [ ] `GenerateImage` capability
- [ ] stable-diffusion.cpp and OpenAI-compatible image endpoints
- [ ] Parameters: size, steps, seed, negative prompt; image-to-image and inpainting
- [ ] ComfyUI adapter: import a workflow, map its inputs and outputs to ports, follow progress

### 4.2 Speech
- [ ] `Speak` capability: Kokoro, Piper and OpenAI-compatible speech endpoints
- [ ] Voices and output formats
- [ ] Audio steps: concatenate, normalize, convert

### 4.3 Documents
- [ ] Page rendering for PDFs through an external tool
- [ ] Vision OCR step for scanned documents
- [ ] Layout-aware extraction of text and tables

### 4.4 Agents & tools
- [ ] Agent step: tool-calling loop with limits on steps, time, tokens and cost
- [ ] Tools from other steps, from templates, from MCP servers (stdio and HTTP) and built-in tools
- [ ] Tool policies per tool: allow, deny or ask
- [ ] Approvals in the web UI and the CLI for tools marked as "ask"
- [ ] Parallel tool calls and sub-agents
- [ ] Conversation state and context compaction
- [ ] Repair of malformed tool calls from small models

### 4.5 Extensibility
- [ ] Stability levels for the public Go API (stable, experimental)
- [ ] Builder for custom binaries with third-party modules compiled in
- [ ] Out-of-process extensions over gRPC with handshake and versioning
- [ ] Sandboxed WebAssembly steps on a pure-Go runtime
- [ ] Extension SDK and starter templates

### 4.6 Triggers & integrations
- [ ] Triggers: folder watch, schedule, incoming webhook
- [ ] Outgoing events and webhooks

**Done when:** an agent step uses tools from an MCP server under a policy with human approval, and a third-party step is built into a custom binary without forking the project.

## Milestone 5 — Community library & security (`v0.5`)

*Goal: share pipelines and templates, and install those of others without fear.*

### 5.1 Bundles
- [ ] Bundle format: pipeline, templates, schemas and a manifest
- [ ] Versions, checksums and optional signatures

### 5.2 Distribution
- [ ] `pull` and `publish` from git repositories
- [ ] Community index of bundles
- [ ] Version pinning with a lock file; `update` command

### 5.3 Permissions
- [ ] Manifest declares remote providers, subprocesses, file paths and network access
- [ ] Permissions shown and confirmed on installation and whenever they change
- [ ] Permissions enforced at runtime

### 5.4 Sandboxing
- [ ] Subprocess steps with restricted file paths and a scrubbed environment
- [ ] Optional network isolation and resource limits, where the platform allows it

### 5.5 Secrets
- [ ] OS keychain integration and secret references in the configuration
- [ ] Redaction of secrets in logs, traces and the UI

### 5.6 Documentation & community
- [ ] Documentation site with cookbook
- [ ] Compatibility matrix: which backend and model supports which capability
- [ ] Showcase of community pipelines

**Done when:** you install a community bundle, see exactly what it is allowed to do, run it, and it cannot do more.

## Milestone 6 — Stable release (`v1.0`)

*Goal: something you can rely on for years.*

### Stability
- [ ] Pipeline format `v1` frozen, with a `migrate` command for earlier versions
- [ ] Go API `v1` under semantic versioning, with a deprecation policy
- [ ] Versioned HTTP API `v1`
- [ ] Compatibility tests across versions

### Security
- [ ] Published threat model
- [ ] Fuzzing of parsers, templates and API inputs
- [ ] External security review

### Performance & reliability
- [ ] Published benchmarks: overhead per step, throughput, memory, scheduler efficiency
- [ ] Performance regression tracking in CI
- [ ] Fault tests: crashing backends, full disks, killed processes
- [ ] Long-running soak tests

### Distribution
- [ ] Homebrew, Scoop / winget, deb / rpm repositories, container images, Nix
- [ ] Upgrade guide and long-term support policy

## Across all milestones

These run alongside every milestone instead of waiting for one:

- **Documentation:** every feature ships with documentation and an example.
- **Testing:** unit tests, integration tests against real local backends in CI, record / replay for deterministic tests.
- **Security:** no secrets in pipeline files, deny by default, review of every new dependency.
- **Performance:** large artifacts are streamed, never loaded into memory as a whole; memory use stays bounded.
- **Compatibility:** the backend compatibility list is kept up to date as backends evolve.
- **Community:** `good first issue`s in every milestone, release notes for every release.

## Beyond 1.0

- Realtime voice pipelines (speech-to-text → LLM → text-to-speech with low latency)
- Distributed workers: spread one pipeline across several machines and GPUs in a homelab
- Expose pipelines as an OpenAI-compatible endpoint or as an MCP server
- Multi-user setups with roles and per-user budgets
