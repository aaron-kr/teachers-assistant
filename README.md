# Teacher's Assistant (TA) for Claude Code

A repository that turns [Claude Code](https://claude.com/claude-code) into a teaching assistant: it knows your courses, your grading rules and your weekly routine, and helps you keep gradebooks current, grade at term end, and answer grade complaints fairly.

It is **not** an app. It is instructions (`CLAUDE.md`), your settings (`config/`), the things you have taught it (`knowledge/`), checklists and a few skills. Everything is plain text in git, so you can read it, change it and undo it.

## Why

Teachers repeat the same work every term and forget rules that come up once a year (make-up tests, grade floors, curve limits). A TA that reads your own written rules gives the same answer in December as it did in June.

## Start (15 minutes)

1. **Use this template** on GitHub → create a **private** repository (your copy will hold your rules; it must never hold student data, but your rules are still yours).
2. Clone it and open the folder in Claude Code.
3. Run `/ta-setup`. It interviews you (schools, courses, grading rules, where your files live) and writes `config/`.
4. Turn on the privacy hook once: `git config core.hooksPath .githooks`
5. Next Saturday, run `/saturday`.

Use only `/saturday` for your first term. Add the rest when you need them.

## What is inside

| Path | What |
|---|---|
| `CLAUDE.md` | Who the TA is and the hard rules (privacy first) |
| `config/` | `teacher.yml`, `storage.yml`, one file per term in `terms/` (examples included) |
| `knowledge/` | Your rules and habits, one topic per file, with an `INDEX.md` |
| `checklists/` | Term start, every Saturday, term end |
| `.claude/skills/` | `/saturday`, `/complaint`, `/term-end`, `/ta-setup` |
| `SOURCES.example.md` | Copy to `SOURCES.md`: where each shared fact lives and every place it is copied |
| `logs/` | Exceptions and session notes: what happened and which rule applied, never who |
| `.githooks/pre-commit` | Blocks commits that look like student data |

## How it grows

- Anything you explain to the TA twice → a file in `knowledge/`.
- Anything you do twice → a line in a checklist, then a skill.
- End of each term: ask the TA to turn the term's log into updated knowledge.

## Privacy

Student data stays on your computer, in your own class folders. The TA reads it there and never copies it into this repository, commits, issues or any online service. See rule 1 in `CLAUDE.md`.

## Keeping your copy up to date

Your copy can pull improvements from this template:

```bash
git remote add template https://github.com/aaron-kr/teachers-assistant.git
git fetch template && git merge template/main --allow-unrelated-histories
```

Template files are generic; your own files (`config/*.yml`, `knowledge/*.md`, `logs/`) are not touched by the template, so merges stay small.
