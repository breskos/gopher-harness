# Security

## Supported versions

gopher-harness has not been released yet. Once it has, security fixes go into the latest minor version before 1.0, released as a patch (for example v0.2.1 after v0.2.0). Upgrade to the latest release to get them.

## Reporting a vulnerability

Please do not open a public issue for a vulnerability. Report it privately through the [Security tab](https://github.com/breskos/gopher-harness/security) of the repository ("Report a vulnerability"). Say which version and which component is affected, and how to reproduce it; a pipeline file, a request or a few lines of Go that trigger it help most.

You get an answer within a week. Once a fix is released, the advisory names you, unless you prefer not.

## What counts

gopher-harness runs pipelines, starts processes, talks to backends and can send data to cloud providers. A vulnerability is, for example:

- **Data leaving the machine against a policy:** a step that reaches a remote provider although `allow_remote` does not allow it, or a budget that can be exceeded.
- **Escaping a permission:** a pipeline, template or bundle that reads or writes files, starts processes or opens network connections beyond what it declares.
- **Secrets exposed:** API keys or other secrets that appear in logs, traces, run reports, artifacts or the web UI.
- **Server and web UI:** missing or bypassable authentication, cross-site request forgery, or command execution through the API.
- **Untrusted input:** a pipeline file, template, artifact or backend response that makes the harness panic, hang or use memory far beyond its size.

## What does not count

- **What a model says.** A model that follows instructions hidden in its input (prompt injection) or produces wrong output is a limit of the model. It becomes a vulnerability of gopher-harness only when it lets the model get around a policy, a permission or a budget.
- **Backends you configure.** A bug in Ollama, llama.cpp, a cloud API or another backend belongs to that project. Please report it there.
- **Running the server openly without authentication** after explicitly turning authentication off.
