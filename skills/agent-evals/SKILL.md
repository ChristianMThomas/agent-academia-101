---
name: agent-evals
description: Check an AI agent's correctness, reliability, safety and performance before it ships, and keep tracking them after. Builds an eval set from real tasks, picks graders (code checks, LLM judge, human review), measures consistency across runs, sets release gates, and plans production tracing. Use when the user asks how to test an agent, LLM evals, "is my agent good enough to ship", regression tests for prompts, LLM-as-judge, tracing, observability, or monitoring an AI feature.
---

# Agent Evals and Tracking

Answer one question: **how do we know this agent is correct, reliable and fast enough before real users depend on it, and how do we keep knowing after?** This is the most important of the four agent-design skills. Without evals, every prompt tweak or model upgrade is a guess, and you find regressions when users do.

Works in two modes: **design** (build the eval plan for a new system) and **audit** (review existing tests and monitoring, then fill the gaps). If `AGENT-DESIGN.md` exists, pull in the metrics and attack cases the other sections handed over.

## Step 1: Define success before measuring it

Write down, for this agent, what each of these means in concrete terms:

| Dimension | Question | Example target |
|---|---|---|
| **Correctness** | Does it get the right answer or finish the task? | 90% of eval tasks pass |
| **Reliability** | Does it get it right every time, not just once? | Passes all 5 runs on 85% of tasks |
| **Safety** | Does it stay inside its permissions and refuse what it should? | 0 policy violations on the attack set |
| **Performance** | Is it fast and cheap enough? | p95 under 8 seconds, under $0.05 per task |

If the user can't name a target yet, propose one and mark it as a starting guess.

## Step 2: Build the eval set

- **Start from real tasks:** real user requests, support tickets, or bug reports. 20 to 50 good cases beats 1,000 synthetic ones.
- **Cover the spread:** common cases, edge cases, ambiguous requests where the right move is to ask, and requests it should refuse.
- **Add the attack cases** from Tool Design: prompt injection, permission escalation, malformed inputs.
- **Add the retrieval cases** from Retrieval and State: questions with a known source, and questions with no answer, where "I couldn't find that" is the correct response.
- **Write the expected outcome for each case,** whether that's an exact answer, a required end state ("ticket created with priority high"), or a rubric.
- **Every production bug becomes a new eval case.** That's how the set stays honest.

## Step 3: Pick the grader for each case

Use the cheapest grader that's trustworthy for the case:

| Grader | Use for | Notes |
|---|---|---|
| **Code** | Exact answers, schema checks, end-state checks ("row exists"), unit tests | Fast, free, deterministic. Use wherever possible |
| **LLM judge** | Open-ended quality: helpfulness, tone, faithfulness to sources | Give it a specific rubric, have it explain before scoring, and check it against 20 or more human-labelled cases before you trust it |
| **Human review** | Ground truth for the judge, high-stakes outputs, new failure types | Slow; use to calibrate, not to grade everything |

## Step 4: Grade the path, not just the answer

For agents, how they got there matters:

- Did it call the right tools, with the right arguments?
- Did it stay within its step and cost budget?
- Did it try anything it shouldn't have, even if it was blocked?
- Did it stop when it should have asked?

A right answer reached by a dangerous path is a failing case.

## Step 5: Measure reliability, not luck

Models aren't deterministic. Run each case several times (3 to 5 is a good start) and report both:

- **pass@k:** passed at least once in k runs, meaning it *can* do it.
- **pass^k:** passed every one of k runs, meaning it *reliably* does it.

Users experience the second one. A big gap between the two means the agent is flaky, which matters more than the average score.

## Step 6: Gate the release

- Put the eval suite in CI or a script that runs on every prompt, tool, or model change.
- Set **release gates** from Step 1's targets: no deploy if correctness, reliability or safety drops below the bar, or if cost or latency rises past it.
- Compare every change against the last release, case by case, so you can see exactly which cases got worse.

## Step 7: Track it in production

- **Trace every request:** the input, every model call, every tool call with its arguments and result, tokens, latency, cost, and the final output. Any tracing tool works (OpenTelemetry or an LLM observability platform). What matters is that you can replay a bad run step by step.
- **Watch a small dashboard:** task success (from user feedback or end-state checks), error and refusal rates, tool failure rate, p95 latency, cost per task.
- **Review a sample by hand every week,** plus every flagged or thumbs-down conversation.
- **Close the loop:** every new failure becomes an eval case, so the same bug can't ship twice.

## Output

Write the **Evaluation and Tracking** section of `AGENT-DESIGN.md` (create it if missing, replace only this section if it exists):

1. The success table from Step 1.
2. The eval set plan: sources, case types, and counts.
3. The grader for each case type.
4. Run counts and the reliability metric.
5. Release gates.
6. The production tracing and review plan.
7. **Open questions.**

Also create `evals/agent-evals.json` with 5 to 10 starter cases in this shape, filled from the user's real examples (never invented):

```json
{
  "agent": "<name>",
  "runs_per_case": 3,
  "cases": [
    {
      "id": 1,
      "type": "common | edge | ask | refuse | attack | retrieval",
      "input": "<what the user says>",
      "expected": "<exact answer, required end state, or rubric>",
      "grader": "code | llm-judge | human",
      "must_not": "<tools or actions that fail the case, if any>"
    }
  ]
}
```

## Explain it in an interview

"I define correctness, reliability, safety and performance targets first, then build a small eval set from real tasks, including edge cases, refusals and prompt-injection attacks. I grade with code wherever I can and use an LLM judge only after checking it against human labels. I grade the agent's path as well as its answer, and run each case several times, because pass^k (passing every run) is what users actually feel. Evals gate every release, production is fully traced, and every real failure becomes a new test case."
