# MathArena Exam Packs (draft v1)

Upload this whole folder to Git, e.g. `ExamPacks/` next to `ApptitudeTest/`.
The app will read `exams.json` first, then the bank files it lists.

## How it is organised
- Shared question banks (one file each): english, quant, verbal, analytical, gk, math, physics, chemistry, biology, cs.
- `exams.json` describes the 14 exams. Each exam lists sections; each section points to a bank (optionally a topic filter) and a weight. Every exam draws from a pool of at least 500 distinct questions (see `pool` in exams.json).
- Question schema: `{id, topic, difficulty 1-3, q, options[4], answer (0-based), explain}`.

## Bank sizes
english 964, quant 925, analytical 554, gk 648, verbal 269, math/physics/chemistry/biology/cs 260 each.

## Honest notes
- All questions are original practice items, not past papers and not copied from any exam body.
- Many maths/reasoning answers are computed by code; wording and facts still deserve a teacher's spot-check.
- Exam formats change (digital SAT, shortened GRE, GMAT Focus, MDCAT/NET syllabi). Treat each pack as practice, not an exact replica; check the official syllabus.
- GK contains no current affairs. Some facts (e.g. population rankings) can change.
- The app is not affiliated with any exam body.
