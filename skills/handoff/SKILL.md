---
name: handoff
description: Write or update handoff.md at the repo root (Goal, Current State, Files, Changes, Failed, Next Step) so a fresh session can resume cold. Use when ending a session, when context is getting heavy, or when the user says handoff, save my place, wrap up, or "I'm about to /clear".
---

# /handoff — Session Handoff

Write or update `handoff.md` at the repo root before ending a session.
Captures exactly what's needed to resume cold — no guessing, no re-deriving context.

## What to write

Produce or overwrite `handoff.md` with these six sections, in order:

### Goal
One or two sentences. What are we building or fixing? Not the task description — the *outcome*.
Example: "Ship a React Native + Expo mobile app with iOS and Android App Store presence."

### Current State
What's the actual state of the code right now? Is a feature half-built? Is a bug partially fixed?
Be specific — "auth works, feed renders but socket disconnects on scroll" is useful. "In progress" is not.

### Files
List every file actively being modified in this session. Use repo-relative paths.
Format:
```
- mobile/app/(tabs)/index.tsx  — feed screen skeleton
- src/api/apiClient.js         — AsyncStorage adapter added
```

### Changes
Bullet list of what was completed or meaningfully changed this session. Commit-message style — present tense, specific.
Example:
```
- Created mobile/ Expo project skeleton
- Wired apiClient.js to AsyncStorage adapter in mobile
- Feed tab renders post cards (no pagination yet)
```

### Failed
What didn't work, and why. This is the most important section — saves the next session from repeating dead ends.
If nothing failed, write "None."
Format: `- [what was tried] — [why it failed / error message]`

### Next Step
The single most important next action. One sentence, specific enough to act on immediately.
Example: "Implement infinite scroll in the feed tab using FlashList — see `mobile/app/(tabs)/index.tsx`."

---

## How to run this skill

1. Gather context from the conversation: what was discussed, built, attempted, broken.
2. Check `git diff --stat` and `git status` to confirm which files were actually touched.
3. Check for any existing `handoff.md` at the repo root — if it exists, update it (don't append, overwrite).
4. Write the file using the six sections above. Be terse but specific — this is a briefing doc, not a diary.
5. Confirm to the user: `handoff.md updated.` — nothing else.

## Rules

- **Overwrite, don't append.** Each session produces one current handoff, not a log.
- **Be honest in Failed.** If something broke and you don't know why, say so. "Unknown — needs investigation" beats silence.
- **Next Step is singular.** If there are multiple next steps, pick the one that unblocks everything else.
- **No prose padding.** Bullet lists only, except Goal and Current State which can be 1-2 sentences.
