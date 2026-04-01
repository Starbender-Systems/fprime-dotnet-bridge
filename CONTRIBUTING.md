# Contributing

Thank you for your interest in contributing to `fprime-dotnet-bridge`.

This project accepts public issues and pull requests, but roadmap planning and acceptance are maintainer-curated. Opening an issue or pull request does not guarantee that the work will be accepted into the project roadmap or merged.

## Contribution Model

- Public issue reports and pull requests are welcome
- Project planning, milestone assignment, and issue curation are maintainer-managed
- Only issues explicitly accepted and planned by the maintainer should be treated as committed roadmap work

## Before You Start

- Read [README.md](README.md)
- Read [docs/Architecture.md](docs/Architecture.md)
- Read [docs/Implementation-Roadmap.md](docs/Implementation-Roadmap.md)
- Check for existing issues before opening a new one

## Issue Workflow

Issues are used for bugs, feature proposals, documentation gaps, and implementation questions.

Typical issue states:

- `triage`: newly opened and awaiting maintainer review
- `needs-info`: more information is needed before evaluation
- `accepted`: valid and worth tracking
- `planned`: accepted and placed into implementation planning
- `blocked`: valid, but waiting on another decision or dependency
- `not-planned`: reviewed but not currently intended for implementation

Only maintainer-curated issues should be considered part of the active plan.

## Pull Requests

Please open an issue before starting substantial work unless the change is clearly small and self-contained.

Good pull requests:

- address a specific problem
- match the architecture and roadmap direction
- are scoped narrowly
- include documentation updates when behavior or structure changes
- explain tradeoffs and assumptions

## Development Expectations

- Use repository-relative paths in code and documentation
- Keep `src/bridge-adapter`, `src/dotnet`, and `src/samples` responsibilities separate
- Follow the rules in [AGENTS.md](AGENTS.md)
- Keep task tracker files and implementation documents up to date when doing planned work

## Review and Merge Policy

- All changes to protected branches must go through pull requests
- Protected branches may require code owner approval before merge
- Maintainer review determines whether a pull request is merged, deferred, or closed

## Questions

If you are unsure whether work fits the project direction, open an issue first and describe the use case, expected behavior, and why it belongs in this repository.
