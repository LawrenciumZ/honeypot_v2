## Git: local main and origin/main diverged
- Symptom: `git status` said "have diverged, 1 and 1 different commits each"
- Checked: `git log main..origin/main` and `git log origin/main..main` to see which commits differed
- Cause: the AWS setup commit was made while on main, then a branch was created at that point; meanwhile GitHub's main advanced with the merged threat model PR
- Fix: confirmed the commit was safe on a pushed branch, then ran `git reset --hard origin/main`
- Lesson: run `git branch` before committing; use read-only checks before any reset --hard
