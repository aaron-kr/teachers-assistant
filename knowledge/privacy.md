# Privacy

Student data (names, student numbers, grades, submissions, messages, photos) **never leaves this computer**: not in web searches or fetches, external APIs or AI services, git commits, issues, pull requests or published pages. Working with it locally, where the teacher sees it anyway, is fine.

**Why:** privacy law and the teacher's duty of care; one leak cannot be taken back.

**How to apply:**
- Default to counts and aggregates on screen. When rows must be shown, mask names (김**, S**** for Latin names) and phone numbers (010-****).
- Never print submission file names raw: they contain student numbers and names.
- Logs in this repo say what happened and which rule applied; the gradebook's Notes column says who.
- The pre-commit hook is a safety net, not permission: check diffs yourself before committing.
