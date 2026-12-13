---
name: agent-architecture
description: Decide how many AI agents a system needs, what each one does, which tools each gets, and how they hand work to each other. Starts from the simplest design that could work and only adds agents when there's a measurable reason. Use when designing or reviewing an AI agent, chatbot, assistant, copilot, or multi-agent system, or when the user asks "how many agents do I need", "should this be multi-agent", "orchestrator", "subagents", or "agent architecture".
---

# Agent Architecture

Answer two questions: **how many agents does this need, and how do they work together through the tools they're given?** The most common mistake is building more agent than the problem needs. Every extra agent multiplies cost, latency and places for things to go wrong, so complexity has to earn its place.

Works in two modes:
- **Design:** a new system. Interview the user, then propose an architecture.
- **Audit:** an existing system. Read the code, map what's there, then recommend changes.

## Step 1: Pin down the job

Before any architecture, get answers to these (ask the user what you can't find in the code):

1. What does a user ask for, and what does a good result look like? Get two or three real examples.
2. Is the path to the answer **predictable** (same steps every time) or **open-ended** (steps depend on what's found along the way)?
3. What does a wrong answer cost? (An annoyed user, lost money, a security incident.)
4. How fast does it need to answer, and what can each request cost?

## Step 2: Climb the ladder, one rung at a time

Start at the bottom. Move up only when the rung below fails on a real example, and write down why.

| Rung | What it is | Use when |
|---|---|---|
| 1. Single LLM call | One prompt, maybe with retrieved context | The task is one step: classify, summarize, extract, answer from given docs |
| 2. Workflow | Fixed steps written in code: a **chain** (A then B then C), **routing** (classify, then send to the right handler), or **parallel** (run pieces at once, then combine) | The steps are predictable. You get reliability and easy debugging |
| 3. Single agent | One model in a loop, choosing tools until the job is done | The steps depend on what it finds, but one context window can hold the work |
| 4. Multi-agent | An **orchestrator** that plans and hands pieces to **workers**, or a **generator plus evaluator** pair that critiques and revises | The work splits into independent parallel pieces, the pieces need different permissions, or one context window can't hold it all |

Good reasons to go multi-agent: the work splits into independent parts that run in parallel, different parts need different permissions, or each part needs a clean context. Bad reasons: "it sounds more advanced", or one agent per job title.

## Step 3: Define every agent

For each agent, fill in one row:

| Agent | Job (one sentence) | Model | Tools | Can it change things? | Reports to |
|---|---|---|---|---|---|

Rules:
- **One clear job per agent.** If its job needs "and" twice, split it or cut scope.
- **Least privilege.** Give each agent only the tools its job needs. A research worker doesn't get the database write tool.
- **Match the model to the job.** Strongest model for planning and judgment, smaller and cheaper models for well-defined, high-volume steps.

## Step 4: Define the handoffs

Most multi-agent failures happen at handoffs, not inside agents. For each handoff, specify:

- **Input contract:** exactly what the worker receives. Workers start with no memory, so the brief must stand alone: goal, scope, constraints, what "done" means.
- **Output contract:** a fixed shape (ideally a schema) that the receiver can check.
- **Failure path:** what happens when a worker fails, times out, or returns junk: retry, fall back, or escalate to a human.
- **Stop conditions:** a maximum number of steps, tool calls, tokens, or time for every loop, so nothing runs forever.

## Step 5: Place the humans

Mark every point where a person approves, reviews, or can step in. Anything irreversible (sending, paying, deleting, publishing) needs one unless there's a strong, written reason.

## Output

Write the **Architecture** section of `AGENT-DESIGN.md` at the repo root (create it if missing, replace only this section if it exists):

1. The chosen rung and the reason the rung below isn't enough.
2. A Mermaid diagram of agents, tools and handoffs.
3. The agent table from Step 3.
4. The handoff contracts from Step 4.
5. Human checkpoints.
6. **Open questions:** anything unconfirmed. Don't invent answers.

In audit mode, add **Findings**: what the current code does, where it's over- or under-built, and the smallest change that fixes each issue.

## Explain it in an interview

"I start with the simplest thing that works: one call, then a fixed workflow, then a single agent, and only go multi-agent when the work splits into parallel parts, needs different permissions, or won't fit one context. Each agent gets one job and only the tools that job needs, and I spend most of my design time on the handoffs, because that's where multi-agent systems break."
