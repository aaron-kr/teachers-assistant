# Privacy

Student data (names, student numbers, grades, submissions, messages, photos) **never leaves this computer**: not in web searches or fetches, external APIs or AI services, git commits, issues, pull requests or published pages. Working with it locally, where the teacher sees it anyway, is fine.

**Why:** privacy law and the teacher's duty of care; one leak cannot be taken back.

**How to apply:**
- Default to counts and aggregates on screen. When rows must be shown, mask names (김**, S**** for Latin names) and phone numbers (010-****).
- Never print submission file names raw: they contain student numbers and names.
- Logs in this repo say what happened and which rule applied; the gradebook's Notes column says who.
- The pre-commit hook is a safety net, not permission: check diffs yourself before committing.

## Retention: wipe working copies after the grade-change window

Student details in the assistant's memory, notes, logs and scratch files (and any server copy, such as an online test's answers) are deleted **3 weeks after the term's grades are submitted**. Grade-change requests keep coming for a few weeks, so they are kept until then. The official records in the class folders are NOT deleted: they follow the school's retention rule (`retention_years` in `config/teacher.yml`).

**How to apply:** `term-end` adds the wipe date to the checklist. On that date: search memory and logs for student numbers, names and usernames; replace them with counts or remove the line; delete online test data; report what was removed.
