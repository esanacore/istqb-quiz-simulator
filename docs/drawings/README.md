# Drawings

The ISTQB Quiz Simulator's plate: the main parts of the simulator and how one practice exam moves through them, drawn in the manner of an antique patent drawing. The standard is in `constitution/DOCUMENTATION.md`, "Drawings". For the precise picture, see `ARCHITECTURE.md`.

![Plate: a practice exam travelling from the question bank, through the desktop window or the terminal, to the scored review and the history](plate.svg)

A decorative plate. It is not a patent or a patent application.

## Key

One row per reference numeral on the plate. Numerals go up in twos so a part can be added later without renumbering.

| No. | Part |
| --- | --- |
| 10 | The question bank: 96 sourced questions, each with four options, an explanation, and its source (`question_bank.json`) |
| 12 | Exam assembly: draws 40 questions at random and shuffles each one's answer order (`build_exam_questions` in `exam_storage.py`) |
| 14 | The exam session: one attempt's questions, answers, marks for review, and place (`ExamSession` in `exam_models.py`) |
| 16 | The desktop window, with its question map down the side (`ISTQBQuizApp.py`, `ui_layout.py`) |
| 18 | The clock: sixty minutes, and the exam is handed in when it runs out (`update_timer` in `ISTQBQuizApp.py`) |
| 20 | The terminal: the same exam taken from the command line (`cli_quiz.py`) |
| 22 | The submission gate: asks before accepting an exam with unanswered or marked questions |
| 24 | The balance: the score weighed against the pass mark (`ExamResult` in `exam_models.py`) |
| 26 | The results review: score, pass or fail, and every question's explanation and source |
| 28 | The history: past attempts kept in a local file made at run time (`exam_history.json`, written by `exam_storage.py`) |

Left off the plate: the dataset merge toolkit (`merge_scaffold.py`), history export, the browser demo (`demo.html`), and the review agents and skills under `.github/`.

## How it is made

`plate.svg` is drawn by hand as SVG: there is no generator in this repository. It loads no external fonts, images, or scripts. When a part the plate shows is added, removed, or renamed, edit the figure and the key in the same change.

```bash
bash constitution/scripts/check_drawings.sh .
```
