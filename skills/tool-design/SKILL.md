---
name: tool-design
description: Design the tools AI agents use so they're easy for the model to use correctly and safe around sensitive data and risky actions. Covers tool interfaces, least privilege, approval gates, secrets, PII, prompt injection, rate limits and audit logs. Use when building or reviewing agent tools, MCP servers, function calling, or when the user asks how to let an agent touch user data, payments, email or production safely, or how to stop an agent from doing things it shouldn't.
---

# Tool Design

Answer two questions: **how do agents use tools well, and how do we let them near sensitive data without letting them take actions they shouldn't?**

The core rule: **the prompt is not a security boundary.** A model can be talked into anything by a clever message, a poisoned web page, or its own mistake. Every limit that matters is enforced in code, outside the model.

Works in two modes: **design** (interview, then propose) and **audit** (read the tool definitions and handlers, then recommend changes). If `AGENT-DESIGN.md` already has an agent table, design per agent from it.

## Part 1: Tools the model can use well

- **Build for the task, not the API.** One `schedule_meeting(attendees, duration, window)` tool beats `list_calendars`, `get_events` and `create_event` that the model has to chain correctly. Fewer, higher-level tools means fewer wrong turns.
- **Name and describe like you're onboarding a new teammate.** Say what it does, when to use it, when not to, and what comes back. Group related tools with a shared prefix (`billing_`, `crm_`).
- **Type every parameter** and validate it in the handler. Prefer enums and IDs over free text.
- **Return what the agent needs, not everything.** Trim fields, paginate long lists, truncate with a note saying so. Use human-readable values over opaque IDs where you can.
- **Write errors that teach.** "No customer with email x. Search by name with `crm_search` instead" gets the agent unstuck; `400 Bad Request` doesn't.

## Part 2: Classify every tool by risk

| Class | Examples | Default guardrail |
|---|---|---|
| **Read, public** | Docs search, weather | None beyond rate limits |
| **Read, sensitive** | User records, messages, files | Scoped to the end user's permissions; return the minimum fields |
| **Write, reversible** | Draft, label, create ticket | Allowed; logged |
| **Write, irreversible or external** | Send email, pay, delete, deploy, post publicly | **Human approval** in the app, outside the model, or a hard policy in code |

Fill in this inventory for the system:

| Tool | Agent(s) | Class | Guardrail | Enforced where |
|---|---|---|---|---|

## Part 3: Enforce it in code

1. **Least privilege per agent.** An agent only receives the tools its job needs. A tool it doesn't have can't be misused.
2. **Act as the user, not as a superuser.** Tool handlers check the end user's permissions on every call. The agent never holds an admin key.
3. **Secrets never enter the context.** The tool handler holds the credentials. The model sees a tool called `send_invoice`, never the API key behind it.
4. **Minimize sensitive data.** Return only the fields the task needs; mask or redact the rest (`****1234`). Don't log raw PII.
5. **Approval gates live in the app.** The model can propose an irreversible action; the code pauses for a person to confirm and shows exactly what will happen.
6. **Limits on everything:** rate limits, spend caps, max recipients, max rows changed, timeouts, and a step budget per task.
7. **Dry-run mode** for risky tools, so you can test the agent without real side effects.
8. **Audit log** every tool call: who, which agent, inputs, outputs, result. You can't investigate what you didn't record.

## Part 4: Defend against prompt injection

Anything the agent reads from outside (web pages, emails, documents, other users' messages, tool output) can contain instructions. Treat all of it as data, never as commands.

The dangerous combination is an agent that has **all three** of these:
1. Access to private data
2. Exposure to untrusted content
3. A way to send data out (email, web requests, posting, writing links)

If one agent has all three, an attacker can plant instructions that leak your data. Break the triangle: split the work so no single agent holds all three, or put a human approval on the outbound step.

## Output

Write the **Tool Design** section of `AGENT-DESIGN.md` (create it if missing, replace only this section if it exists):

1. The tool inventory with risk class, guardrail, and where it's enforced.
2. Which agents hold all three injection risk factors, and how the triangle is broken.
3. Where secrets live and how handlers authorize requests.
4. Approval points and limits.
5. **Attack cases to hand to evals:** prompt injection, permission escalation, oversized or malformed inputs.
6. **Open questions.**

In audit mode, list each finding with the tool, the risk, and the fix, most severe first.

## Explain it in an interview

"I design tools around tasks, with clear descriptions, typed parameters and errors that tell the agent what to do next. For safety, the prompt isn't a security boundary, so everything that matters is in code: least privilege per agent, handlers that check the end user's permissions, secrets kept out of the context, human approval on anything irreversible, limits, and audit logs. For prompt injection, I make sure no single agent has private data, untrusted input and a way to send data out all at once."
