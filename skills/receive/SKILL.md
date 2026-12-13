---
name: receive
description: Cold restart from handoff.md. Reads the handoff at the repo root, briefs the user, and starts the Next Step immediately. Use after /clear or when opening a new session on a project that has a handoff.md, or when the user says receive, resume, pick up where we left off.
---

# /receive — Cold Restart from handoff.md

Acts like a fresh session start. Reads `handoff.md` from the repo root and resumes work from there — no prior conversation context assumed.

Use this after a context reset (or when picking up a session cold) to re-orient and immediately start working on the next step.

---

## How to run this skill

### Step 1 — Ensure a clean context

`/clear` is a built-in CLI command and can only be triggered by the user. If this skill is invoked inside a session with substantial prior history, stop and tell the user verbatim:

```
Run /clear first to reset context, then run /receive again.
```

Do not read the file, do not summarize, do not act. Just stop.

Skip this step only if the session is clearly fresh (e.g. one of the first messages, or the user just cleared).

### Step 2 — Read handoff.md

Read `handoff.md` from the repo root using the Read tool. Read it fresh every time — never rely on memory of what it said.

If the file is missing, say exactly: `No handoff.md found — run /handoff first or start a new session.` and stop.

### Step 3 — Briefing

Present the loaded handoff in this exact format, filling in from the file:

```
◆ Handoff received — resuming session

  Goal          [paste Goal value]
  Current State [paste Current State value]

  Active files:
  [paste Files list]

  Done this session:
  [paste Changes list]

  What failed:
  [paste Failed list — or "None"]

  Next step → [paste Next Step value]
```

### Step 4 — Act on Next Step

Immediately start working on the Next Step. Do not ask for confirmation — the handoff is the user's instruction. Treat the file as the single source of truth for what to do next.

After completing the next step (or hitting a blocker), ask: "Should I keep going or do you want to redirect?"

---

## Rules

- Read `handoff.md` fresh — no memory shortcuts.
- Never edit, append to, or overwrite `handoff.md` from this skill. That's `/handoff`'s job.
- If `handoff.md` exists but is malformed or empty, say so and ask the user how to proceed.
- This skill assumes a cold context. If history is heavy, demand `/clear` first (Step 1).
