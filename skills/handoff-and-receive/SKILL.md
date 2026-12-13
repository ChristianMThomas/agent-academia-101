---
name: handoff-and-receive
description: Two-phase context reset with continuity. If context is heavy, saves a handoff.md and tells the user to /clear; if the session is fresh and handoff.md exists, reads it, briefs the user, and acts on the Next Step. Use when the user wants to reset context without losing their place.
---

# /handoff-and-receive — Context Reset with Continuity

Transfers a session across a context clear. Two phases — the skill detects which one applies.

---

## Phase Detection

Check whether `handoff.md` exists at the repo root AND whether this looks like a fresh session:

- **Phase 1 (SAVE)** — `handoff.md` does not exist, OR the conversation has substantial history. Run when context is getting heavy and you want to reset.
- **Phase 2 (RECEIVE)** — `handoff.md` exists AND this is clearly a fresh/short session (e.g. user just ran `/clear` or this is one of the first messages). Run to re-orient after a context reset.

If ambiguous, ask the user: "Save and reset, or receive from last handoff?"

---

## Phase 1 — SAVE

1. **Run the `/handoff` skill** in full — write or overwrite `handoff.md` with all six sections (Goal, Current State, Files, Changes, Failed, Next Step). Pull context from the full conversation.

2. **Check git state** (`git diff --stat`, `git status`) — include any uncommitted file changes in the Files and Changes sections so the next session knows exactly where the code sits.

3. **Tell the user exactly this** (copy verbatim, nothing else):

```
handoff.md saved.

To continue in a fresh session:
  1. Run /clear   (resets context — do NOT close the tab)
  2. Run /handoff-and-receive   (loads the handoff into the new context)
```

Do not add any other text. Stop there.

---

## Phase 2 — RECEIVE

1. **Read `handoff.md`** from the repo root.

2. **Present a structured briefing** in this exact format — fill in from the file:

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

3. **Immediately act on Next Step** — don't ask for confirmation, just start working on it. The handoff is the user's instruction.

4. After completing the next step (or hitting a blocker), ask: "Should I keep going or do you want to redirect?"

---

## Rules

- Never run both phases in one turn. Save → user clears → receive. That boundary is the whole point.
- Phase 1 never deletes or clears anything itself — `/clear` is a built-in CLI command only the user can run.
- Phase 2 reads the file fresh every time — never rely on memory of what the file said.
- If `handoff.md` is missing during Phase 2, say: "No handoff.md found — start a new session or run /handoff first."
