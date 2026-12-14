# Contributing

## Scope

This repository is a local study tool for **ISTQB CTFL v4.0** practice. Contributions should improve one or more of the following:

- correctness
- maintainability
- testability
- sourced question quality
- usability

## Development Priorities

When making changes, prefer this order:

1. correctness
2. testability
3. maintainability
4. UI clarity
5. feature expansion

## Code Standards

- Use **Python** with clear, explicit logic.
- Keep UI concerns in [ISTQBQuizApp.py](ISTQBQuizApp.py).
- Keep CLI presentation concerns in [cli_quiz.py](cli_quiz.py).
- Keep domain logic in [exam_models.py](exam_models.py).
- Keep persistence and exam assembly logic in [exam_storage.py](exam_storage.py).
- Use **Google-style docstrings** for modules, classes, and non-trivial functions.
- Prefer concise, high-signal comments over excessive inline narration.
- Keep the demo page current — when a change alters user-facing behavior and the repository has a `demo.html`, update it in the same change; a demo still showing the old behavior is an incomplete change (`constitution/DOCUMENTATION.md`, "Demo Page").
- Keep the drawings current — every repository carries a patent-style plate (`docs/drawings/plate.svg`) with a numbered key in `docs/drawings/README.md`, and a repository with a physical component also carries a dimensioned drawing set generated from its CAD; when a change alters what they show, update them in the same change (`constitution/DOCUMENTATION.md`, "Drawings").
- Consult and extend the session log — before planning, read the newest rows of `docs/sessions/README.md` and search `docs/sessions/` for earlier sessions on the same topic (`bash constitution/scripts/find_sessions.sh <keyword>`), reading the ones that match; before completing non-trivial work, add this session's summary there (request, context, decisions, discoveries, outcome — a summary, never a transcript, and never a secret) and list it in the index (`constitution/AI_WORKFLOW.md`, "Session Summaries").

## Question Content Rules

- Do not hardcode question content in Python files.
- Add or modify question content in [question_bank.json](question_bank.json).
- Preserve source traceability where possible.
- Do not present unsourced content as official ISTQB material.
- Preserve answer correctness when randomization or structure changes are made.

## Testing Expectations

Requirements and tests should stay traceable. When adding or materially changing behavior, update:

- [SOFTWARE_REQUIREMENTS.md](SOFTWARE_REQUIREMENTS.md)
- [REQUIREMENTS_TRACEABILITY_MATRIX.md](REQUIREMENTS_TRACEABILITY_MATRIX.md)
- [TEST_PLAN.md](TEST_PLAN.md) if the verification approach changes

If you change logic in:

- `exam_models.py`
- `exam_storage.py`
- scoring
- history behavior
- CLI command/review behavior
- question assembly
- merge-toolkit behavior

you should update or add unit tests in [test_istqb_quiz_app.py](test_istqb_quiz_app.py).

## Verification Checklist

Before considering work complete, run:

```powershell
python -m unittest -v
python -m py_compile ISTQBQuizApp.py cli_quiz.py exam_models.py exam_storage.py test_istqb_quiz_app.py merge_scaffold.py ui_layout.py
```

## Copilot Review Workflow

For meaningful repository changes, use the repo-scoped review workflow by default:

1. start with the `automagic` agent or `/automagic` prompt
2. let it pull in the required specialist reviewers
3. address the required docs/tests/traceability updates before considering the change complete

For UI-heavy or behavior-sensitive changes, the gate should additionally use:

- enable the workspace MCP servers in `.vscode/mcp.json`
- use the specialist reviewer agents in `.github/agents/`
- use the reusable skills in `.github/skills/`
- include the docs, test, and CVE reviewers when the change affects those surfaces
- keep `.github/dependabot.yml` aligned with the third-party ecosystems the repo actually uses

See [COPILOT_REVIEW_STACK.md](COPILOT_REVIEW_STACK.md) for the recommended workflow.

## Suggested Contribution Areas

- expand question metadata with topic and learning objective fields
- improve study analytics or weak-area review modes
- add import tooling for source-backed question expansion
- strengthen the reusable merge toolkit for future projects
- further decompose the Tkinter UI into smaller view/controller units
- improve history exploration and filtering

## Pull Request Guidance

If this repo is moved into a normal Git workflow, a good change should include:

- a clear problem statement
- a short implementation summary
- notes on tests run
- screenshots for meaningful UI changes
- confirmation that the repository change gate workflow was run
