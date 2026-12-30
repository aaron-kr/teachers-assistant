---
name: complaint
description: Check one student's grade complaint fairly and draft a reply. Use when a student disputes a score, attendance mark, missing homework or final grade.
---

# /complaint

1. **List the claims** exactly (e.g. "100% homework", "never absent", "my code works").
2. **Re-check each one against evidence**, not memory:
   - tests: re-run or re-mark against the key; name each deduction and the question it comes from
   - homework: search the student's whole repo / folder (subfolders, other file names, empty files) before keeping a missing mark
   - attendance: the school system and the teacher's own sheet; ask the teacher if they disagree
3. **Recalculate** with the gradebook formulas (back up first; note every change in Notes).
4. **Ranks:** compute the student's rank on each part (quizzes, code, test totals, overall) and the cutoff that matters (last A, grade line). Counts of students above, never other students' names.
5. **Decide by the rules** in `config/` and `knowledge/`: grades change only for errors. If the case is not covered, ask the teacher.
6. **Apply the same fix to others** if the error could affect them (same folder, same rule); report counts.
7. **Draft the reply** in the student's language: what was re-checked, each deduction with its reason, what was corrected, the final rank vs the cutoff. Describe the evidence, not the internal process or tools. Polite, short, final.
8. **Log** in `logs/exceptions-<term>.md` (no names).
