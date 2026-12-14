# GitHub Copilot Instructions

## Repository Context

This project is a **Python/Tkinter desktop quiz simulator** for **ISTQB CTFL v4.0** practice.

Copilot should assume:

- the UI layer lives in `ISTQBQuizApp.py`
- the CLI presentation layer lives in `cli_quiz.py`
- domain logic lives in `exam_models.py`
- persistence and question-bank logic live in `exam_storage.py`
- responsive layout helpers live in `ui_layout.py`
- generic dataset merge tooling lives in `merge_scaffold.py`
- tests use Python `unittest`
- requirements and traceability live in `SOFTWARE_REQUIREMENTS.md`, `REQUIREMENTS_TRACEABILITY_MATRIX.md`, and `TEST_PLAN.md`
- question content belongs in `question_bank.json`, not embedded in Python

## Coding Guidance

- Prefer **small, explicit Python code** over clever abstractions.
- Keep UI concerns separate from scoring, navigation, and persistence logic.
- When adding business rules, implement them in `exam_models.py` first.
- When adding file-backed behavior, implement it in `exam_storage.py`.
- When adding dataset-integration behavior, implement it in `merge_scaffold.py` or a clearly related merge helper module.
- Preserve compatibility with local execution via:

```powershell
python ISTQBQuizApp.py
python cli_quiz.py
```

Preferred sequence for meaningful improvements:

1. inspect current files and docs
2. fix correctness issues
3. improve structure
4. add or update tests
5. update documentation
6. polish UI or developer experience

## Required Review Workflow

For any meaningful repository change, do not rely on memory for the review sequence.

Use the repository change gate:

- default custom agent: `automagic`
- equivalent prompt file: `/automagic`

Treat the following as mandatory for meaningful changes unless the scope is clearly irrelevant:

1. documentation sync review
2. unit/integration test review
3. requirements/traceability review

Also include specialist reviewers when relevant:

- desktop UI changes: visual, accessibility, and Tkinter state reviewers
- workflow changes: system/e2e reviewer
- dependency, workflow, or tooling changes: CVE reviewer
- question-bank or merge changes: provenance reviewer

Do not finish a meaningful change without ensuring the relevant docs, tests, and traceability artifacts have been reviewed and updated.

## Testing Guidance

When generating tests:

- use `unittest`
- test domain logic directly without requiring a live Tkinter window
- cover navigation, restart, scoring, and data validation paths
- cover CLI helper behavior when changing terminal commands or review output
- cover merge normalization and conflict-resolution behavior when editing dataset tooling
- update the requirements traceability matrix when adding or changing requirements or tests

## Documentation Guidance

- Use Google-style docstrings for Python code.
- Use Markdown for repository documentation.
- Keep comments concise and useful.
- Keep architecture, testing, and contribution docs aligned with the current code layout.
- Keep requirements testable and mapped to automated/manual verification.
- Update `README.md` when a change affects project structure, workflows, automation, or contributor experience.
- Keep the demo page current — when a change alters user-facing behavior and the repository has a `demo.html`, update it in the same change; a demo still showing the old behavior is an incomplete change (`constitution/DOCUMENTATION.md`, "Demo Page").
- Keep the drawings current — every repository carries a patent-style plate (`docs/drawings/plate.svg`) with a numbered key in `docs/drawings/README.md`, and a repository with a physical component also carries a dimensioned drawing set generated from its CAD; when a change alters what they show, update them in the same change (`constitution/DOCUMENTATION.md`, "Drawings").
- Consult and extend the session log — before planning, read the newest rows of `docs/sessions/README.md` and search `docs/sessions/` for earlier sessions on the same topic (`bash constitution/scripts/find_sessions.sh <keyword>`), reading the ones that match; before completing non-trivial work, add this session's summary there (request, context, decisions, discoveries, outcome — a summary, never a transcript, and never a secret) and list it in the index (`constitution/AI_WORKFLOW.md`, "Session Summaries").

## Content Guidance

- Do not invent “official” ISTQB questions and present them as sourced unless provenance is known.
- Prefer source-tagged or traceable question content.
- Preserve correct-answer integrity when modifying question structures or randomization logic.
- Do not silently merge conflicting datasets without quarantine or audit behavior.
