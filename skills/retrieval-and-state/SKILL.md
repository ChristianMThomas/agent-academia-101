---
name: retrieval-and-state
description: Design how AI agents find the right information (search, RAG, database queries, or just putting it in context) and how they keep track of what they need across a conversation or a long task (context budget, memory, task state, checkpoints). Use when building or reviewing RAG, a knowledge-base bot, agent memory, long-running agents, or when the user asks about retrieval, embeddings, vector databases, context windows, chat history, or "how does the agent remember".
---

# Retrieval and State Management

Answer two questions: **how does each agent find the right information, and how does it keep track of what it needs to finish the job?** An agent with the wrong context gives confident wrong answers. An agent that loses track of state repeats work, contradicts itself, or forgets what the user said.

Works in two modes: **design** (interview, then propose) and **audit** (read the code, map what's there, recommend changes). If `AGENT-DESIGN.md` already has an Architecture section, design per agent from it.

## Part 1: Retrieval

### Step 1: Inventory the knowledge

For each agent, list what it needs to know, with:

| Source | Size | How often it changes | Who may see it | Format |
|---|---|---|---|---|

### Step 2: Pick the simplest way to get it in front of the model

| Approach | Use when | Watch out for |
|---|---|---|
| **Put it in the prompt** | Small, stable, needed every time (rules, a short FAQ, a schema) | Context cost on every call; prompt caching helps |
| **Agentic search** (grep, file reads, search tools) | Code, structured docs, anything with exact names | Slower; needs good tool design |
| **Structured query** (SQL, an API) | Facts with an exact answer: orders, balances, user records | Must enforce permissions in the query layer |
| **RAG** (embeddings plus vector search) | Large piles of unstructured text where people ask in their own words | Chunking, stale indexes, misses on exact terms |

If you use RAG:
- **Chunk on meaning** (sections, paragraphs) with a little overlap, not fixed character counts that cut sentences in half.
- **Store metadata** (source, date, owner, permissions) with each chunk so you can filter and cite.
- **Use hybrid search** (keyword plus vector) so exact names and IDs still match, and **rerank** the top results before they reach the model.
- **Keep the index fresh:** decide how updates and deletions reach it.

### Step 3: Enforce permissions at retrieval time

Filter results by what **the end user** may see before they reach the model. Never retrieve everything and ask the model to hold back. The model will eventually repeat what's in its context.

### Step 4: Ground the answers

- Make the agent cite the source of each claim it pulls from retrieval.
- Tell it to say "I couldn't find that" rather than guess when retrieval comes back empty or weak.

## Part 2: State

### Step 5: Name every kind of state and its home

| State | Example | Where it lives | Source of truth |
|---|---|---|---|
| Conversation | What the user said this session | Message history | The chat log |
| Task | The plan, what's done, what's next | A task file or state object | Code, not the model's memory |
| Long-term memory | User preferences across sessions | A store, written on purpose | The store |
| World | Orders, tickets, files | Your database or APIs | The system itself; re-read, don't cache in the prompt |

The model's context window is a working desk, not a filing cabinet. Anything that has to survive belongs in a real store.

### Step 6: Budget the context window

- **Load just in time:** fetch details when they're needed, not everything up front.
- **Compact long histories:** summarize old turns, keeping decisions, open questions and user constraints, and drop raw tool output once it's been used.
- **Keep notes outside the window:** for long tasks, have the agent maintain a progress file it can re-read (the same idea as `/handoff`).
- **Trim tool output:** return only the fields the agent needs, paginated.

### Step 7: Make long tasks survivable

- **Checkpoint** after each meaningful step so a crash or timeout resumes instead of restarting.
- **Make actions idempotent** (safe to run twice), or record what's already done before retrying, so a retry never double-sends or double-charges.
- **Decide what a new session gets:** a fresh start, a summary, or the full state.

## Output

Write the **Retrieval and State** section of `AGENT-DESIGN.md` (create it if missing, replace only this section if it exists):

1. The knowledge inventory and the retrieval approach per source, with the reason.
2. Where permission filtering happens.
3. The state table from Step 5.
4. The context budget plan and the checkpoint strategy.
5. **Metrics to hand to evals:** retrieval hit rate (does the right source show up in the top results?), groundedness (are answers backed by what was retrieved?), and "I don't know" rate.
6. **Open questions.**

## Explain it in an interview

"I pick the simplest retrieval that fits the data: in the prompt if it's small, search tools for code, SQL for exact facts, and hybrid RAG with reranking for large unstructured text. I filter by the end user's permissions before anything reaches the model. For state, the context window is a working desk, not storage: task state and memory live in real stores, long histories get compacted, and long tasks checkpoint so they can resume."
