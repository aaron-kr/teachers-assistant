---
name: ta-setup
description: First-run interview that writes config/teacher.yml, config/storage.yml and the current term file. Use when config/teacher.yml is missing or the teacher asks to set up the TA.
---

# /ta-setup

Interview the teacher a few questions at a time (never everything at once). Write the answers into files as you go, from the examples in `config/`.

1. **About you:** name, language for talking with you, weekly update day.
2. **Schools:** for each: name, students (Korean / international / mixed), relative or absolute grading, cutoffs, A share limit, attendance system, grade portal.
3. **Your rules:** grade floor, when F is used, make-up tests (excused / unexcused), regrade window, late work. If there is a public policy page, read it and confirm.
4. **Where things live:** class folders on this computer, cloud accounts and their roles, archive location, how long student work is kept, grading tools.
5. **This term:** courses, days, languages, weights, submission channels, course pages.
6. Write `config/teacher.yml`, `config/storage.yml`, `config/terms/<term>.yml`; start `knowledge/` with any rule the teacher states that is not in config.
7. Run `git config core.hooksPath .githooks` and confirm the hook works.
8. Finish with: what was written, what is still unknown, and "run /saturday next Saturday".
