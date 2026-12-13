---
name: agent-blueprint
description: The project blueprint. Design and audit modes run agent-architecture, retrieval-and-state, tool-design and agent-evals in order for an AI system and produce AGENT-DESIGN.md plus starter evals. Setup mode writes a lighter one-time blueprint for any other project. Session mode is called by /start every run to route the day's work across Opus, builder and scout. Use /agent-blueprint before building any AI agent, assistant, chatbot, RAG app or multi-agent system, when reviewing one before launch, or when preparing to explain an agent design in an interview.
---

# Agent Blueprint

Designs an AI agent system end to end by running the four agent-design skills in order. Each one answers one of the four questions every agent system has to answer:

1. **Architecture:** how many agents, and how do they work together through their tools? (`agent-architecture`)
2. **Retrieval and state:** how do they find the right information and keep track of what they need? (`retrieval-and-state`)
3. **Tool design:** how do they use sensitive data safely without taking actions they shouldn't? (`tool-design`)
4. **Evaluation and tracking:** how do we check correctness, reliability and performance before deployment, and keep checking after? (`agent-evals`)

## Mode

Decide from the request, or ask once:
- **Setup:** one time per project that isn't an AI product. Scans the repo and writes only the Session Routing section of `AGENT-DESIGN.md`. See "Setup mode".
- **Session:** called by `/start` on every run. Applies the four lenses to *today's* work using the Session Routing section, and returns a short routing plan. Fast, no files. See "Session mode".
- **Design:** an AI system is being built and nothing exists yet. Interview, then design. (Steps 0 to 6.)
- **Audit:** an AI system exists in this repo. Read the code first, map what's there, then design the fixes. (Steps 0 to 6.)

If the user only wants one of the four lenses for a product, run that skill alone instead.

## Setup mode (one time per project)

For projects that aren't AI products, `/start` runs this once, on its first run in the repo. Scan, don't interview; ask the user only for what you can't find. Write `AGENT-DESIGN.md` with a Summary line and this one section:

```
## Session Routing
Last updated: <YYYY-MM-DD>

Sensitive areas (always Opus):
- <paths or modules: auth, payments, user data, migrations, secrets, deploy and CI config>

Checks (what proves work is done):
- Test: <command>   Build: <command>   Lint/types: <command>
- <manual checks, if there are no automated ones>

Conventions workers must follow:
- <from CLAUDE.md, linters, formatter configs, and existing patterns>

Context sources:
- <CLAUDE.md, README, architecture docs, where handoff.md lives>

Off-limits for every worker:
- Commits, pushes, deleting files, secrets, production config
```

Fill it from real files: package manifests and scripts for the check commands, folder names and imports for the sensitive areas, `CLAUDE.md` and config files for conventions. Mark anything you couldn't confirm with `(verify)`. Then tell the user in one or two lines what was found and that it won't run again unless they ask.

Design and audit modes write this same Session Routing section as part of the full doc.

## Session mode (called by /start)

A coding session is a small agent system too: Opus is the orchestrator, and `builder` (Sonnet) and `scout` (Haiku) are its workers. Session mode answers the same four questions for the work at hand, in about ten lines, with no interview beyond the `/start` questionnaire and no files written.

Read the Session Routing section of `AGENT-DESIGN.md` first. Its sensitive areas, checks and conventions take precedence over the defaults below. If the file doesn't exist (session mode was called without `/start`), use the defaults and say so.

**1. Architecture: who does what.** Split the task into pieces, then assign each piece with the first matching row:

| Piece | Goes to | Suggested effort |
|---|---|---|
| Touches anything sensitive (auth, payments, user data, security, production config) | **Opus** | `high` |
| Planning, design, or anything large or unclear | **Opus** | `high` (`xhigh` if large and sensitive) |
| Bug hunt, medium or larger | **Opus** | `high` |
| Well-scoped feature work, medium | **`builder`**, planned and reviewed by Opus | `medium` |
| Quick, well-understood bug fix | **`builder`**, reviewed by Opus | `medium` |
| Small changes (copy, styles, config, docs), or anything quick and throwaway | **`scout`** | `low` |
| Exploring the codebase ("where is X", "what calls Y") | **`scout`**, Opus keeps only the conclusions | `low` |

Sensitive always stays on Opus, however small, and that includes every path listed under the blueprint's sensitive areas. Run independent pieces in parallel. Keep the number of workers as low as the task allows; for a quick task the right answer is usually Opus alone or one worker. For the hardest pieces (a bug that survives two serious attempts, a high-stakes design call), Opus may offer `fable` if the account has it, but never switches on its own.

**Adjust for the lead model.** The table assumes Opus leads. If the session runs on another model, keep the same pieces but change who does them. Never delegate to the same model you're running on (it only adds overhead), and send hard pieces *up* when the lead is weaker:

| Lead | Change |
|---|---|
| **Opus** | None. |
| **Fable** | Same as Opus. Fable uses more of the user's limits, so lean harder on `builder`, `scout` and `gatekeeper` for routine pieces. |
| **Sonnet** | `builder` rows: the lead does them itself. Sensitive, planning and hard-bug rows: hand the planning and final review to an `opus` subagent; the lead can implement under that plan. |
| **Haiku** | `scout` rows: the lead does them itself. `builder` rows: still go to `builder`. Sensitive, planning and hard-bug rows: go to an `opus` subagent, which also reviews any sensitive change before it's reported done. |

Opus subagents use the user's limits like any other Opus use, so say in the plan which pieces they'll handle.

**2. Context and state: what each worker needs.** For each delegated piece, list the files and facts its brief must include, since workers start with no memory. For large or multi-step work, track progress in the task list, and use `/handoff` if the session may run out of context.

**3. Tools and permissions: what each worker may touch.** Scout pieces that are exploration are read-only. Builder pieces may edit only the files named in their brief. No worker commits, pushes, deletes files, or touches secrets or production config; those stay with Opus and the user.

**4. Checks: how each piece is verified.** Name the check for every piece, using the blueprint's check commands (a test command, a build, a type check, or a specific manual check). Running checks is mechanical, so hand it to `gatekeeper` (Haiku, read-only) when there are several; Opus reads the results and decides before reporting done. For work headed to a push, the final gate is `/pre-ship`.

If `AGENT-DESIGN.md` has a Build Order and today's task is part of it, route in that order.

Return the plan as four short labelled lines (Who, Context, Permissions, Checks) plus the suggested effort, for `/start` to show the user. Then stop.

## Step 0: Success criteria first (design and audit modes)

Before any design, ask the user (or find in the code) three to five real examples of what a user will ask and what a great answer looks like, plus what a wrong answer would cost. Write them at the top of `AGENT-DESIGN.md` under **Goal and Success Criteria**.

Evals are the last step of the blueprint but the most important. Defining success up front means every earlier decision is made against something measurable, and Step 4 turns these examples straight into test cases.

## Steps 1 to 4: Run the four skills in order

| Step | Skill | Takes from earlier steps | Hands forward |
|---|---|---|---|
| 1 | `agent-architecture` | Goal and success criteria | Agent table, tools per agent, handoffs |
| 2 | `retrieval-and-state` | The agent table | Retrieval and groundedness metrics |
| 3 | `tool-design` | The agent table and tool lists | Risk classes, attack cases |
| 4 | `agent-evals` | Success criteria, metrics, attack cases | Eval plan, release gates, starter evals |

For each step, invoke the skill and follow it fully. Each skill writes its own section of `AGENT-DESIGN.md`.

Between steps, **check back with the user in one or two lines** if a step made a decision they would care about (for example, "Going with one agent plus a research worker, not three agents. OK?"). Don't stop for small or easily changed choices.

If a later step exposes a problem in an earlier one, such as a tool-design finding that one agent holds all three prompt-injection risk factors, go back, fix the earlier section, and say so.

## Step 5: Tie it together

Write the **Session Routing** section (same format as setup mode), adding the AI system's own sensitive areas: prompts, tool handlers, retrieval permission filters, and eval files all count as sensitive.

Finish `AGENT-DESIGN.md` with:

- **Summary:** five lines or fewer. The architecture in one line, the biggest risk and how it's handled, and the release gate.
- **Build order:** the smallest version worth shipping first, then what to add once evals pass.
- **Open questions:** collected from all four sections, deduplicated.

The finished file has this structure:

```
# <System name>: Agent Design
## Summary
## Goal and Success Criteria
## Architecture
## Retrieval and State
## Tool Design
## Evaluation and Tracking
## Session Routing
## Build Order
## Open Questions
```

## Step 6: Report

Tell the user in a few lines: the architecture you landed on, the biggest risk and its fix, the release gate, and where the files are (`AGENT-DESIGN.md`, `evals/agent-evals.json`). Then stop. Building comes after the user has read the design.

## Rules

- **Never invent requirements.** Anything you assumed goes under Open Questions, not into the design as fact.
- **Simplest design that passes the evals wins.** If two designs both meet the success criteria, pick the one with fewer agents and fewer tools.
- **Don't write application code in this skill.** It produces the design and the starter evals only.
