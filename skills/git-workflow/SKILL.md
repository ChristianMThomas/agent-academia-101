---
name: git-workflow
description: Safe commit-and-push for the current branch. Checks the branch and remote first, reviews exactly what will be staged, drafts a commit message in the repo's own style, gets the user's approval, commits, and pushes without ever force-pushing or skipping hooks. Use when the user says commit, push, or git workflow, or wants to push non-release work without a security audit. Called by /pre-ship as its final stage.
---

# Git Workflow

Commit and push the current branch safely. Each step catches a common way a push goes wrong: the wrong branch, a stale branch, a junk or secret file staged by accident, or a broken commit hook.

When `/pre-ship` calls this skill, it has already done Step 1 and the secrets check. Skip straight to Step 2.

## Step 1: Check where you are

Run these together:

```bash
git status --short --branch
git fetch --quiet
git rev-list --left-right --count @{u}...HEAD   # behind / ahead; fails if no upstream yet
```

- **Protected branch** (`main`, `master`, `production`, `release/*`, or any branch the repo's docs say is protected): stop and ask, `You're on <branch>. Push straight to it, or create a branch first?` If they want a branch, suggest a name from the change (`fix/login-redirect`) and run `git switch -c <name>`.
- **Behind the remote:** stop and ask, `<branch> is <N> commits behind origin. Pull with rebase first?` On yes, run `git pull --rebase`. If that conflicts, stop, list the conflicting files, and let the user decide. Never resolve conflicts on your own.
- **Nothing to commit and nothing to push:** say so and stop.
- **Nothing to commit, but commits waiting to be pushed:** skip to Step 6.

## Step 2: Review what will be staged

Before staging anything, list the changes, and read new untracked files' names carefully (`git status --short` shows them as `??`). Stop and ask about any of these:

- **Secret-looking files:** `.env*`, `*.pem`, `*.key`, `id_rsa*`, `credentials*`, `*.p12`, service-account JSON.
- **Files that belong in `.gitignore`:** `node_modules/`, build output (`dist/`, `build/`, `.next/`, `target/`), logs, OS files (`.DS_Store`, `Thumbs.db`), editor folders.
- **Large or binary files:** anything over about 5 MB, or archives, videos, or databases that don't look intentional.

For each one, offer to add it to `.gitignore` instead of committing it. If everything looks clean, run `git add .` (which respects `.gitignore`).

If the changes clearly cover two or more unrelated things (say, a bug fix and a dependency upgrade), offer to split them into separate commits with `git add <paths>` per commit. Don't split unless the user agrees.

## Step 3: Draft the commit message

Run `git diff --cached --stat` and read the diff, then `git log --oneline -10` to see how this repo writes commit messages. Match that style. If the repo uses Conventional Commits (`feat:`, `fix:`), use them; otherwise:

- **Subject:** 72 characters or fewer, present tense, says what changed (`Fix login redirect after password reset`).
- **Body:** 1 to 3 sentences on why, and anything a reviewer should know. Skip the body for trivial changes.
- **No AI attribution:** no `Co-Authored-By` trailer and no mention of Claude, unless the user turns this rule off.

## Step 4: Get approval

Show the user the files being committed (one line each from `--stat`) and the drafted message, then ask for approval or edits. Don't commit until they say yes.

## Step 5: Commit

```bash
git commit -m "<subject>" -m "<body>"
```

If a pre-commit hook fails, read its output, fix the cause, re-stage, and commit again as a new commit. Never use `--no-verify`, and don't `--amend` unless the user asks.

## Step 6: Push

- If the branch has an upstream: `git push`.
- If not: `git push --set-upstream origin <branch>`.
- If the push is rejected because the remote moved, go back to the "Behind the remote" step in Step 1. Never force-push unless the user explicitly asks; if they do, use `git push --force-with-lease`, never `--force`.

Report in one or two lines: the short hash, the subject, and where it was pushed. If this is a feature branch, mention that `/ship` (Claude Code's built-in command) can open the pull request and handle review from here.

## Rules

- **Never stage blind.** Every new untracked file gets looked at before `git add .`.
- **Never force-push, skip hooks, or amend** without the user explicitly asking.
- **Never delete files** (`rm`, `git rm`) without describing exactly what will be deleted and getting a yes.
- **Never add AI attribution** to commits unless the user turns this rule off.
