# Troubleshooting Log

Problems I hit while building this project, with the cause and fix.
Format: symptom, cause, fix, lesson.

## 1. Git push failed: password authentication not supported
- Date: 2026-11-06
- Symptom: `git push` returned "Invalid username or token. Password
  authentication is not supported for Git operations."
- Cause: GitHub no longer accepts account passwords for HTTPS Git
  operations.
- Fix: logged in with the GitHub CLI (`gh auth login`, browser flow).
- Lesson: use CLI or token-based login, and never store secrets in the repo.

## 2. `apt install gh` failed: Unable to locate package
- Date: 2026-11-06
- Symptom: "Unable to locate package gh" on Ubuntu (WSL).
- Cause: `gh` is not in the default Ubuntu package lists.
- Fix: added GitHub's official apt repository, then installed `gh`.
- Verified: `gh --version` printed a version number.
- Lesson: check the vendor's install docs when a package isn't found.

## 3. Git: local main and origin/main diverged
- Date: 2026-11-18
- Symptom: `git status` said "have diverged, 1 and 1 different commits each"
- Checked: `git log main..origin/main` and `git log origin/main..main`
  to see which commits differed
- Cause: the AWS setup commit was made while on main, then a branch was
  created at that point; meanwhile GitHub's main moved ahead through a
  merged PR
- Fix: confirmed the commit was safe on a pushed branch, then ran
  `git reset --hard origin/main`
- Lesson: run `git branch` before committing; use read-only checks
  before any `reset --hard`

## 4. Git clone failed on a new computer: Permission denied (publickey)
- Date: 2026-11-19
- Symptom: `git clone git@github.com:...` returned "Permission denied (publickey)."
- Cause: I used the SSH address, but this computer had no SSH key
  added to GitHub.
- Fix: logged in with `gh auth login` (HTTPS) and cloned with the HTTPS address.
- Lesson: pick one auth method per machine. HTTPS plus `gh` is simplest.

## 5. Near-miss: edited files while on main
- Date: 2026-11-19
- Found: `git branch` showed `* main` before I had committed.
- Fix: `git checkout -b docs/readme-file-tree` (uncommitted changes
  carry over to the new branch).
- Lesson: run `git branch` before `git add`.

## 6. Git push failed: src refspec does not match any
- Date: 2026-12-02
- Symptom: `git push -u origin docs/troubleshooting.md` returned
  "error: src refspec docs/troubleshooting.md does not match any"
- Cause: I typed the file name where Git expects a branch name.
- Fix: ran `git push -u origin docs/troubleshooting` (the branch name).
- Lesson: `git branch` shows the branch name; copy it exactly.

## 7. Stale AWS access key found
- See the finding in [aws-setup.md](aws-setup.md).
