# Revision Practice

Two tabs: **ESAT** and **A-level Physics (AQA 7408)**.

## A-level Physics

- Organised by the AQA specification: every sub-topic gets a red/amber/green rating from recent answers (newer answers weigh more; at least 4 answers before a rating; red < 50%, amber 50–80%). Green needs ≥ 80% on at least 8 different questions; the latest attempts at the last (up to) 6 different exam-level questions must be ≥ 75% right, with at least 4 of them (3 where a topic has only 3); and at least 4 answers in the last 4 weeks, ≥ 75% right. Green also needs a typical (median) time of no more than 2 minutes on those exam-level questions; time per question is recorded in every session. Warm-ups alone reach amber at most, and green fades after 4 weeks without practice. Rules are in `RULE` in `app.js`.
- "Mark as covered in class" focuses *Suggested next* on taught topics; a self-rated confidence sits alongside the score.
- Sections with questions: 3.1 Measurements and their errors, 3.3 Waves, 3.4 Mechanics and materials, 3.5 Electricity (358 questions).
- Questions: `tools/physics_questions.py` (3.4), with `tools/pq_31.py`, `pq_33.py`, `pq_35.py` and `pq_hard.py` (spec in `tools/physics_spec.py`). The build recomputes every numerical answer, checks each wrong option against a named mistake, and writes `physics-questions.js` and `physics-spec.js`. Difficulty ratings (1 warm-up, 2 exam level, 3 challenging) come from an independent review in `tools/physics_difficulty.json`.
- **Clock** setting (both tabs): show the 15-minute countdown, or hide the clock for untimed sessions (no time limit; time taken is still recorded and shown in the results).
- During physics sessions, **Data booklet** opens the constants and equations from the AQA data and formulae booklet (for the sections practised), and **Calculator** opens a small scientific calculator (degrees; `tools.js`). Neither appears in ESAT sessions, which allow neither.
- "Report a problem" on each reviewed question saves a note that is included in the progress export.

```
pip install sympy
python3 tools/physics_questions.py
```

## ESAT

Timed 15-minute ESAT practice sets (10 questions each, the real test's pace of 27 questions in 40 minutes), with worked solutions. Static site on GitHub Pages.

- **Levels**: each module starts with **Foundation** sets (easier than the real test, for building confidence), then **ESAT level** sets pitched at the NSAA/ENGAA Section 1 standard: multi-step questions, answers in symbols, statement combinations and data tables.
- **Sets**: fixed 10-question sets per module. Finishing a set marks it done and records the best score. Use **Mark as done** to set or clear the status by hand.
- **Quick mix**: 10 questions from the chosen modules, starting with ones not yet seen or answered wrongly.
- **Progress**: kept in the browser's localStorage. **Export** and **Import** back it up as JSON.
- Answer options are shuffled for each session.

## Adding questions

Foundation questions live in `tools/questions.py`, ESAT-level ones in `tools/questions_esat.py`. Every question has an independent check in `tools/verify.py`. After editing:

```
pip install sympy
python3 tools/questions.py   # verifies all answers, then writes questions.js
```

The build fails if a keyed answer doesn't match its check, or if a question has no check. A new set is created automatically when questions are added with a new `set` number.
