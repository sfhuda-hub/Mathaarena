# MathArena Test Prep question files

Original practice questions (intermediate / university-entry level). Version 1.

| File | Subject | Questions |
|---|---|---|
| manifest.json | index of subjects, counts and topics | n/a |
| math.json | Maths | 260 |
| cs.json | Computer Science | 260 |
| physics.json | Physics | 260 |
| chemistry.json | Chemistry | 260 |
| biology.json | Biology | 260 |

## Question format

```json
{
  "id": "PHY-0042",
  "topic": "Mechanics",
  "difficulty": 2,
  "q": "Question text",
  "options": ["A", "B", "C", "D"],
  "answer": 2,
  "explain": "Short worked explanation"
}
```

- `answer` is the zero-based index of the correct option (0 = first option).
- `difficulty`: 1 easy, 2 medium, 3 hard.
- `id` is stable. Do not reuse an id for a different question; add new ids instead.
- When editing, keep exactly 4 distinct options.
- Conventions used: g = 10 m/s² unless stated; Cl = 35.5, Cu = 63.5; molar volume 22.4 L at STP; Avogadro 6.02 × 10²³.
- Bump `version` in `manifest.json` (and the subject file) when content changes so apps refresh their cache.

Review the answers with a subject teacher before publishing to students.
