---
name: pre-ship
description: Gated release pipeline that runs before anything leaves your machine. Fails fast on the cheapest checks first (repo state, leaked secrets in anything about to be pushed, tests and build), then runs a security audit scoped to what changed, then commits and pushes with /git-workflow. Use /pre-ship when you're ready to push a release, or /pre-ship full for a whole-repo audit. Also use when the user says ship it, release, push safely, or audit then push.
---

# Pre-ship: check, audit, then push

A chained pipeline with a gate after every stage. Stages run cheapest and most decisive first, so a doomed push fails in seconds instead of after a long audit:

| Stage | What | Who runs it | Gate |
|---|---|---|---|
| 0 | Preflight: branch, remote, what's about to be pushed | `gatekeeper` | Wrong branch or behind remote |
| 1 | Secrets scan of everything about to be pushed | `gatekeeper` | Any live secret |
| 2 | Project checks: tests, build, lint | `gatekeeper` | Any failure |
| 3 | Security audit, scoped to the change | `gatekeeper` runs scanners; the lead judges | Critical, or unconfirmed High |
| 4 | Commit and push with `/git-workflow` | The lead, with your approval | You approve the message |

Why this order: a leaked key or a failing test ends the run no matter what the audit says, so there's no point paying for the audit first. And everything happens before the push, because once a secret reaches the remote, deleting it later doesn't remove it from history. It has to be rotated.

If `AGENT-DESIGN.md` has a Session Routing section, use its check commands and sensitive areas throughout.

## Who does the work

Most of pre-ship is mechanical: running git commands, scanners, tests and builds. Paying a large model to watch commands run wastes the user's limits, so the lead (whatever model the session runs on) delegates it:

- **`gatekeeper`** (Haiku, low effort, no edit tools) runs Stages 0 to 2 in **one** call, plus the scanner part of Stage 3. Give it a brief listing the exact commands, the commit range, the changed paths, and which scanners to try. It reports PASS or FAIL per check and never decides anything.
- **The lead** reads the report and makes every judgment call: whether a finding is real, how severe it is, whether a gate blocks. In diff mode it also reads the changed code for the audit categories that need judgment. A clean run costs the lead one short report and a small diff.
- **Fixes:** auth, payments, secrets and other sensitive code stay with the lead. Other fixes can go to `builder`. After any fix, `gatekeeper` re-runs Stages 1 and 2.
- **Commit and push** stay with the lead and wait for the user's approval. `gatekeeper` can't make them.

If the lead is a small model (for example the session runs on Haiku), hand the triage of any High or Critical finding to a subagent on `opus` before reporting it. If the pack's agents aren't installed, use a general-purpose subagent on `haiku` with instructions not to modify anything.

On a clean run, the user sees one summary at the end. Don't relay `gatekeeper`'s step-by-step output.

---

## Stage 0: Preflight

1. `gatekeeper` runs `git status --short --branch` and `git fetch --quiet`, and reports the branch, ahead/behind counts, unpushed commits and changed files.
2. The lead applies `/git-workflow`'s Step 1 checks to that report: protected branch, behind the remote, or nothing to push. Resolve them with the user before going further.
3. Work out **exactly what will be pushed:**
   - uncommitted changes (staged, unstaged, and new untracked files), and
   - every local commit not yet on the remote: `git log @{u}..HEAD` (or `git log HEAD --not --remotes` if the branch has no upstream).
4. Decide the audit scope for Stage 3:
   - **Full** if the user ran `/pre-ship full`, if `.security-baseline.md` has no full audit in the last 30 days (or doesn't exist), or if more than about 50 files changed.
   - **Diff** otherwise.

## Stage 1: Secrets gate

Scan **everything from Stage 0's list**, not just the current files. A key added in one local commit and deleted in the next is still pushed in history.

- `gatekeeper` runs this. If `gitleaks` or `trufflehog` is installed, it runs it on the working tree and on the unpushed commit range. They're faster and more accurate than reading by eye.
- Otherwise, search the diffs (`git diff`, `git diff --cached`, `git log -p @{u}..HEAD`) and untracked files for the patterns in `security-cleanup` category 1.
- Check that `.gitignore` covers `.env*` files before anything is staged.

**Gate:** any plausible live secret → **STOP.** Never print the full value. Then tell the user:
- **Only in uncommitted changes:** remove it (move it to an environment variable) and re-run.
- **In a local, unpushed commit:** it isn't public yet, so the fix is to rewrite those local commits (for example `git reset --soft <last pushed commit>`, remove the secret, and commit again). Explain the steps and get a yes before rewriting anything. Rotating the key is still the safest choice if it was ever shared or synced elsewhere.
- **Already on the remote:** this can't be fixed by a new commit. List it as a manual action: rotate the key at the provider, then purge it from history.

## Stage 2: Checks gate

`gatekeeper` runs the project's checks: the commands from Session Routing, or else the ones in the repo's manifest (`npm test`, `npm run build`, `npm run lint`, `mvn test`, `pytest`, and so on). Run independent checks in parallel.

**Gate:** any failure → **STOP** and show the failing output. Offer to fix it, then re-run `/pre-ship`. If the repo has no automated checks, say so in one line and continue.

## Stage 3: Security audit

Invoke `security-cleanup` with the scope from Stage 0 (`diff` or `full`). Its scanners run through `gatekeeper`; the judgment-heavy categories are the lead's (or `sonnet` analysts in a full audit). It applies `.security-baseline.md`, so findings the user has already accepted don't block the push.

**Gate:**
- **🔴 Critical:** **STOP.** Nothing is committed or pushed.
- **🟡 High / Medium (not in the baseline):** **PAUSE.** `Audit found High/Medium issues (listed above). Fix first, accept into the baseline, or push anyway?` Only continue on an explicit answer.
- **🟢 Low only, or nothing found:** continue without asking.
- **Manual actions outstanding** (key rotation, history purge): list them and ask before continuing.

**If the audit auto-fixed anything,** have `gatekeeper` re-run Stage 1 and Stage 2 on the result before moving on. A security fix that breaks the build shouldn't ship either.

## Stage 4: Commit and push

Invoke `git-workflow` starting at its Step 2 (Stage 0 already covered Step 1). If Stage 3 auto-fixed anything, the commit message mentions it in one clause.

---

## Rules

- **Stages run in order, and a failed gate ends the run.** No "push first, audit later."
- **Never skip Stage 1 or Stage 3.** To push without auditing, the user can call `/git-workflow` directly.
- **Never print a full secret** anywhere: not in reports, commit messages, or summaries.
- **Never rewrite commits, force-push, or delete files** without an explicit yes.
- If the user aborts at the commit message, leave the working tree as it is, fixes included.

## Summary at the end

After a successful push:

```
/pre-ship complete:
  Scope        diff (<N> files, <N> unpushed commits) | full
  Ran on       gatekeeper (checks) + <lead model> (judgment)
  Secrets      ✓ none found
  Checks       ✓ <commands run>
  Audit        <N critical / N high / N medium / N low>   (<N> accepted in baseline)
  Auto-fixes   <N applied, re-checked ✓>
  Commit       <short hash> <subject>
  Push         origin/<branch> ✓
  Next         /ship to open the PR   (feature branches only)
```

If a gate stopped the run:

```
/pre-ship halted at <preflight | secrets | checks | audit>:
  <one line per reason>
  Nothing was committed or pushed. Fix the above and re-run /pre-ship.
```
