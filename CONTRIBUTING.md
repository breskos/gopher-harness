# Contributing to gopher-harness

Thanks for your interest in gopher-harness! The project is at its very beginning, which makes this the best time to shape it. Contributions of all kinds are welcome: use cases, design feedback, bug reports, documentation, tests and code.

## Where to start

- **Use cases.** Tell us which pipelines you run or would like to run on your local hardware. They decide what gets built first. Open an issue with the *Use case* template.
- **Design.** The core design is discussed in public before code depends on it. Read the [design documents](docs/design/) and comment on open proposals.
- **Roadmap.** The [roadmap](ROADMAP.md) lists every planned task. Before working on a larger feature, open an issue so we can agree on the approach.
- **First issues.** Issues labeled [`good first issue`](https://github.com/breskos/gopher-harness/labels/good%20first%20issue) are small and well described.

## Scope

gopher-harness is **the control layer above local model backends**: it connects, supervises and schedules backends such as Ollama, llama.cpp, vLLM or whisper.cpp, runs reliable multimodal pipelines on top of them and reaches out to cloud providers only when a policy allows it.

It is deliberately **not** an inference engine. Proposals to run models inside the harness process will likely be declined; proposals to support another backend are very welcome.

## Ground rules

- **No cgo.** Every package builds with `CGO_ENABLED=0` on Linux, macOS and Windows, on amd64 and arm64. Backends and external tools are reached over HTTP or run as subprocesses.
- **Few dependencies.** Prefer the standard library. A new dependency needs a reason in the pull request: what it does, why the standard library is not enough, its license and how well it is maintained.
- **`context.Context` everywhere.** Every operation that can block, call a backend or start a process takes a context as its first argument and honors cancellation and deadlines.
- **Errors, not panics.** Library code returns errors, wraps them with `%w` and never calls `log.Fatal`, `os.Exit` or `panic` on bad input.
- **Small interfaces.** A backend implements only the capabilities it has. Prefer one-method interfaces over large ones.
- **Stream, do not buffer.** Artifacts can be gigabytes of video. Pass `io.Reader`s, not byte slices.
- **Private by default.** Nothing leaves the machine unless a policy allows it. Secrets never end up in pipeline files, logs or traces.
- **Tested.** New code comes with tests. Tests never call real cloud APIs; use the record / replay backend or a local test server.
- **Documented.** Exported identifiers have doc comments. User-visible changes go into [CHANGELOG.md](CHANGELOG.md) under "Unreleased".

## Development

Requires Go 1.26 or newer (the project supports the two most recent Go releases) and, for linting, [golangci-lint](https://golangci-lint.run/) v2.

```bash
make         # vet and test
make test    # all tests
make race    # tests with the race detector
make lint    # golangci-lint
make cover   # coverage report
make cross   # build for all supported platforms without cgo
```

Before pushing, run:

```bash
make vet test lint
```

## Design documents

Changes to the core concepts — artifacts, messages, capabilities, the pipeline format, policies, public APIs — start as a design document in [`docs/design/`](docs/design/). Copy the [template](docs/design/0000-template.md), open a pull request, and the discussion happens there. A design is merged with the status *accepted* once the maintainers agree; only then does implementation start.

Small, local changes do not need a design document.

## Pull requests

1. Fork the repository and create a branch from `main`.
2. Keep the change focused: one feature or fix per pull request.
3. Run `make vet test lint` before pushing.
4. Describe what changed and why, and link the issue.

Branches are named after their purpose, for example `feat/v0.1-artifact-store`, `fix/…` or `docs/…`. Commit messages start with a [gitmoji](https://gitmoji.dev) and say what the change does: `:sparkles:` new feature, `:zap:` performance, `:bug:` fix, `:memo:` documentation, `:white_check_mark:` tests, `:construction_worker:` CI, `:bookmark:` release.

## Code of conduct

Everyone taking part in the project follows the [code of conduct](CODE_OF_CONDUCT.md).

## License

By contributing, you agree that your contributions are licensed under the [Apache License 2.0](LICENSE).
