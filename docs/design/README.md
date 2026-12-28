# Design documents

Changes to the core concepts of gopher-harness are designed in public before code depends on them. A design document describes a problem, the proposed solution and the alternatives, so that everyone can follow and challenge the decision — today and in a year.

## When a design document is needed

- New or changed core concepts: artifacts, messages, capabilities, steps, the pipeline format, policies
- New or changed public APIs: the Go API, the HTTP API, the CLI
- Decisions that are hard to undo: storage formats, security model, extension mechanism

Bug fixes, new backends, new steps within an existing concept and documentation do not need one.

## Process

1. Copy [`0000-template.md`](0000-template.md) to `NNNN-short-title.md`, using the next free number.
2. Fill it in with the status **proposed** and open a pull request. The discussion happens in the pull request.
3. When the maintainers agree, the status changes to **accepted** and the pull request is merged. Implementation starts after that.
4. A design that is not pursued is merged as **declined**, with the reasons, so the discussion is not lost.
5. A later design can replace an accepted one; the old one is then marked **superseded** with a link.

## Index

| # | Title | Status |
|---|---|---|
| — | *No design documents yet. The first ones are listed in [Milestone 0](../../ROADMAP.md#03-design-documents).* | — |
