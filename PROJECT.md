# Project Status

Shared status file. Every agent records its result here after finishing its work.

## Current phase
Phase 0 complete. Next: Phase 1 (parallel analysis agents).

## Repository
https://github.com/Esmail0karimi/Mytradingview

## Folder layout
- `docs/` - features.md, data-sources.md, design-tokens.json, architecture.md, qa-report.md
- `src/` - application code
- `screenshots/` - reference images and test results

## Phase checklist
- [x] Phase 0: repository initialized, folder structure created, PROJECT.md fixed (it was a directory, now a file)
- [ ] Phase 1: UI Explorer, Network Analyst, Style Designer (parallel)
- [ ] Phase 2: Architect collects outputs and writes the technical plan
- [ ] Phase 3: user approval of the architecture (STOP until approved)
- [ ] Phase 4: build loop (one feature branch per module, max 3 bug-fix rounds)
- [ ] Phase 5: Documenter writes README
- [ ] Phase 6: final report

## Agents
| # | Agent | Output | Status |
|---|-------|--------|--------|
| 1 | UI Explorer | docs/features.md, screenshots/ | pending |
| 2 | Network Analyst | docs/data-sources.md | pending |
| 3 | Style Designer | docs/design-tokens.json | pending |
| 4 | Architect | docs/architecture.md | pending |
| 5 | Programmer | src/ | pending |
| 6 | Visual Tester | docs/qa-report.md | pending |
| 7 | Documenter | README.md | pending |

## Git rules
- `main` stays healthy.
- Each module is built on its own branch (e.g. `feature/chart`) and merged to `main` only after the test passes.
- One commit with a clear message after each phase or module.
- No implementation work starts until the user approves the architecture.
