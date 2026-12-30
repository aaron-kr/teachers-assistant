---
name: saturday
description: Weekly gradebook update and brief. Use every Saturday (or when the teacher says "weekly update", "update the gradebooks", "where are we this week").
---

# /saturday

Follow `checklists/saturday.md` for the current term (`config/terms/`). Work course by course.

1. **Collect.** For each course, bring new submissions into its class folder using the channels in the term file (`submissions:`). Use the tools listed in `config/storage.yml` `tools:` when they exist; otherwise tell the teacher what to download.
2. **Attendance.** Update from the source the teacher names. Apply `knowledge/` attendance rules (week 1, excused, late).
3. **Homework.** Mark each assignment. Before marking anything missing, search the student's whole repo / folder for the file under any folder or name. A file in the wrong place counts, and the teacher is told.
4. **Exceptions.** Every exception goes in the gradebook Notes (who) and `logs/exceptions-<term>.md` (what + rule, no names).
5. **Back up first** if you change a gradebook file (`.backup-before-<date>.xlsx`).
6. **Brief** (one screen, counts only):
   - per course: submissions this week, missing work, students over the absence warning line (counts)
   - next week: lecture topic and anything due (from the course schedule)
   - decisions waiting for the teacher
7. Offer drafts (not sent) for students close to a limit.

Never send anything to students. Never put student data in this repo.
