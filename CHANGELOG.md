# Changelog

All notable user-facing changes to this project should be documented in this file.

This project follows semantic versioning.

## Unreleased

### Added

- **Guides filled in**: `docs/SETUP.md`, `docs/COMMAND_REFERENCE.md`, `docs/OPERATIONS.md`, `docs/TROUBLESHOOTING.md` and `docs/ARCHITECTURE.md` describe this project instead of carrying the template text. `docs/TEST_PLAN.md` points to the root test plan, and `docs/SESSION_PLAN.md` is added.
- **Plate added**: `docs/drawings/plate.svg` draws the simulator's main parts on one page in the manner of an antique patent drawing, with a numbered key in `docs/drawings/README.md` and a link from `README.md`; the "keep the drawings current" rule was added to every agent instruction file (Engineering Constitution 1.57.0, ADR-0008).
- **Demo page published**: `.github/workflows/demo-pages.yml` publishes `demo.html` (and nothing else from the repository) to GitHub Pages at https://esanacore.github.io/istqb-quiz-simulator/ whenever the page changes; the README links the live copy.
- Added Engineering Constitution integration through the `constitution/` submodule.
- Added repository-level `TODO.md`, `CHANGELOG.md`, `CLAUDE.md`, `COPILOT_INSTRUCTIONS.md`, and `docs/adr/`.
- Added exam-history export to JSON/CSV in both desktop history dialog and CLI commands.
- Added `demo.html`, a self-contained browser demo that re-creates the desktop exam flow (question map, mark for review, submit confirmation, scored review with explanations and sources, session-only history) using 12 questions copied from `question_bank.json`, with simulated parts labeled; linked from `README.md`.
- Added the "keep the demo page current" rule to every agent instruction file.

### Changed

- Consolidated existing backlog guidance into the Engineering Constitution TODO format.

### Fixed

### Removed

### Security

- Added secret-shaped file patterns (`.env`, keys, `credentials.json`, `.netrc`, Terraform state) to `.gitignore`.

## 0.1.0 - Initial Public Baseline

### Added

- Added ISTQB CTFL v4.0 desktop quiz simulator baseline.
- Added randomized 40-question exam attempts.
- Added sourced practice-question bank built from official sample materials.
- Added shuffled answer choices per attempt while preserving correctness.
- Added question navigator with direct jumping and state visibility.
- Added mark-for-review workflow.
- Added persistent attempt history with newest-first display, selective deletion, and clear-all controls.
- Added post-exam scoring, explanations, and source metadata review.
- Added terminal-first CLI exam flow with per-question review navigation.
- Added project documentation: `README.md`, `ARCHITECTURE.md`, `TESTING.md`, `TEST_PLAN.md`, `SOFTWARE_REQUIREMENTS.md`, `REQUIREMENTS_TRACEABILITY_MATRIX.md`, `CONTRIBUTING.md`, `AGENTS.md`, and `.github/copilot-instructions.md`.
- Added reusable project-improvement and dataset-integration toolkit documentation.
- Added merge scaffold and dataset merge configuration template.

### Changed

- Split UI, domain, and storage responsibilities into separate modules.
- Added Google-style docstrings across Python modules.

### Fixed

### Removed

### Security
