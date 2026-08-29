# Source-Scope AI Instructions

These rules apply under `src/` in addition to the root `AGENTS.md`.

- Do not guess AQ6380 command semantics. Keep SCPI commands, units, timeouts, sweep state, trace selection, and related behavior consistent with existing docs and authoritative instrument specifications.
- Make AUTO versus manual settings explicit. Avoid implementations that accidentally depend on stale instrument state.
- Keep hardware-independent logic unit-testable. Where the existing design permits, preserve a clear boundary between instrument transport and measurement/processing logic.
- Do not silently break public methods, signatures, return shapes, or exported behavior.
- When response parsing changes, add representative response tests covering the changed format or edge case.
- Distinguish live-hardware validation from mock/unit tests; default automated tests must remain hardware-independent.
