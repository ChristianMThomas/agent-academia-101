---
name: start
description: Session kickoff that works for first-timers. Welcomes new users, explains in plain steps how to switch to Opus (or carries on with their current model and adjusts the routing), runs a short questionnaire, checks for the project's AGENT-DESIGN.md blueprint (creating it once, reading it every time after), routes the work across the lead model, builder, scout and gatekeeper, sets effort, and turns on compact-opus and token-reduction. Use /start at the beginning of a working session, optionally with the task, e.g. /start fix the login redirect bug.
---

# Start a session

The session's main model is the lead (ideally Opus): it plans, decides, reviews, and does the hard work itself. Routine work goes to subagents on cheaper models, so the user's limits last longer without the work getting worse. `/start` works out the split before any work begins, using the same four questions you'd ask when designing any agent system, applied to this session's work.

If this session was already primed by `/start`, say "Session already primed" with the current plan in one line, and stop.

## Step 1: Welcome and model check

### First run only: welcome

If there's no `AGENT-DESIGN.md` at the repo root, this is the user's first `/start` in this project, and they may be new to Claude Code. Open with two lines, then continue:

```
Welcome to Agent Academia. I'll ask four quick questions, set up this project once, then split the work
so the hard parts get the strongest model and routine parts run on cheaper ones to save your usage.
```

### Check the model

`/model` is a built-in command, so only the user can switch models. Check the active model.

**On Opus:** continue to Step 2.

**Not on Opus:** don't stop, and don't assume the user knows how to switch. Say this, in plain words:

```
You're on <model>. This pack works best with Opus leading the session. To switch:

  1. Type  /model opus  and press Enter.
  2. Run  /start  again.

Want Opus every time? Type  /model  on its own, pick Opus from the list, and press Enter.
That saves it as your default. You can also launch with  claude --model opus .

Or say "continue" and I'll work with <model> and adjust who does what.
```

If they ask you to make Opus the default **for this project only** (for example, so teammates get it too), offer to add `"model": "opus"` to `.claude/settings.json`, showing them the change first. Only edit the file after a yes.

If they say continue (or just answer the questionnaire), carry on with the current model as the lead. Step 4 adjusts the routing for it, and the plan shows which model is leading. Never block the session over the model.

Use the alias `opus`, never a version number, so this skill never goes stale.

## Step 2: Questionnaire

If the user gave a task with `/start` (for example `/start fix the login redirect bug`), work out what you can from it and only ask what's still unknown.

Ask with the AskUserQuestion tool in a single call if it's available; otherwise ask in plain text as one short numbered list. Skip any question the user has already answered.

1. **What are we working on?**
   - Build a feature
   - Fix a bug or error
   - Plan or design something
   - Small changes (copy, styles, config, docs)
2. **How big is it?**
   - Quick: one or two files, minutes
   - Medium: a feature across several files
   - Large or unclear: many files, or we don't know yet
3. **Does it touch anything sensitive?**
   - Yes: auth, payments, user data, security, or production config
   - No: normal app code
   - Throwaway: a prototype or experiment
4. **How do you want answers?**
   - Terse: I know what I'm doing
   - Normal
   - Teach me as we go

Also note, without asking, whether the work is **building or changing an AI feature** (an agent, assistant, chatbot, RAG, or LLM call). You can usually tell from the task and the repo.

## Step 3: Check for the blueprint (one-time setup)

Every project gets a blueprint once. After that, `/start` only reads it.

Look for `AGENT-DESIGN.md` at the repo root.

**Found:** read its Summary, Session Routing, Build Order, and Open Questions. Then:
- If nothing in it blocks today's task, report `Blueprint found (<date of last change>). Green light.` and move on.
- If an open question blocks the task, list it and ask the user to resolve it before going further.
- If today's task changes the AI system itself (a new agent, a new tool, a new data source, a change to what "correct" means), say which section is now out of date and offer to update just that section with its skill (`/agent-architecture`, `/retrieval-and-state`, `/tool-design`, or `/agent-evals`). Don't re-run the whole blueprint.

**Not found:** this is the first `/start` in this project. Tell the user in one line that you're running the one-time blueprint, then invoke `agent-blueprint`:
- **AI project** (the repo or the task involves agents, an assistant, a chatbot, RAG, or LLM calls): **design** mode if little exists yet, **audit** mode if the AI code is already there. This is the full four-part design and includes the interview.
- **Any other project:** **setup** mode. A quick repo scan that writes only the Session Routing section. No interview unless something can't be found.

When it finishes, continue with Step 4 in the same session.

## Step 4: Route today's work

Invoke `agent-blueprint` in **session** mode with the task and the questionnaire answers. It uses the blueprint's Session Routing section to return a short plan:

1. **Who:** each piece of the task and who does it (the lead, `builder`, `scout`, or an `opus` subagent when the lead isn't Opus).
2. **Context:** what each worker's brief must include and where progress is tracked.
3. **Permissions:** what each worker may touch, and what stays with Opus.
4. **Checks:** how each piece is verified, and the final gate.

If the blueprint has a Build Order and today's task is part of it, route in that order.

## Step 5: How delegation works

When the plan sends work to `builder` or `scout`:

1. **Opus writes the brief** from the plan's context and permissions. Subagents start with no memory of this conversation, so the brief must stand alone: the goal, the exact files, constraints, what not to touch, and the check that defines done.
2. **The subagent does the work** and reports what it changed and how it verified it.
3. **Opus reviews before anything is reported as done.** Read the diff, run the check, and fix or send back anything that's off. The user hears from Opus, not from the subagent.

If the pack's agents aren't installed, start a general-purpose subagent with the model alias instead (`sonnet` for builder work, `haiku` for scout work).

If something turns out harder or more sensitive than planned, move it up to Opus and tell the user in one line.

## Step 6: Set the modes

- Turn on `compact-opus` (always).
- Turn on `token-reduction` at the level that matches Q4: Terse → `max`, Normal → `standard`, Teach me → `off`.

## Step 7: Show the plan and stop

Print one block, then wait:

```
Session primed:

  Task          <one-line summary>
  Blueprint     <found, green light | created today (setup | design | audit) | found, <section> needs an update>
  Lead          <active model> (main session)<, routing adjusted: not on Opus>

  Who           <piece → Opus | builder (Sonnet) | scout (Haiku)>, one line each
  Context       <what briefs include; where progress is tracked>
  Permissions   <what workers may touch; what stays with Opus>
  Checks        <how each piece is verified; final gate>

  Effort        run /effort <level>   (currently: <level, if known>)
  Modes         compact-opus ✓   token-reduction <max | standard | off>

Say go, or change anything above.
```

Effort is a setting only the user can change in the main session, so recommend it here rather than assume it. The `builder` and `scout` agents set their own effort.

## Rules

- **No task work in the /start turn.** The one-time blueprint is the only thing `/start` builds itself. After that, show the plan and start the task when the user says go.
- **The blueprint runs once per project.** Never re-run the full blueprint from `/start`. Updates go section by section, through the individual skills, when the user agrees.
- **Don't re-run the questionnaire mid-session** unless the user asks or switches to a clearly different task; then run `/start` again for the new task.
- **Never switch the main model yourself.** Only the user can run `/model`. Explain how, then work with whatever they choose.
