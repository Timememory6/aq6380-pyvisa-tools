# AI Coding Instructions

Use these instructions with the repository's existing documentation. `CONTRIBUTING.md`, `SECURITY.md`, relevant files under `docs/`, and existing tests take precedence over duplicated guidance here.

## Before changing code

- Confirm the repository, current branch, HEAD, and working-tree status. Do not edit `main` directly.
- Read the relevant existing docs, tests, and contribution/security guidance before changing behavior.
- Keep changes focused on the bounded issue or task. Do not include unrelated refactors.

## Workflow

- Use: bounded issue/task -> dedicated branch -> focused changes -> tests -> pull request.
- Add a regression test for bug fixes when the behavior is testable without live hardware.
- Hand off work through commits and the pull request, not through uncommitted local state.

## Compatibility and instrument behavior

- Treat public API compatibility as a constraint. Do not silently break exported methods, signatures, or documented behavior.
- When instrument-command behavior changes, update the corresponding tests and user-facing documentation.
- Keep examples separate from library-core behavior; example-specific shortcuts are not substitutes for reusable library code.

## Testing

- Follow the existing test framework and style.
- Default tests/CI must not require live instrument hardware.
- Prioritize regression coverage for SCPI formatting, response parsing, and instrument-state/reset behavior when those areas change.

## Repository hygiene

- Follow `SECURITY.md` for sensitive information. Never commit credentials or private VISA/network configuration.
- Do not commit generated files, caches, or other disposable local artifacts.
