<div align="center">

# Agent Academia 101

### Take your AI coding agent from smart idiot to disciplined engineer.

A Claude Code plugin of 16 skills and 3 agents that give your agent real engineering habits: it plans before it builds, sends each job to the right model, saves its place before context runs out, audits your code before anything leaves your machine, and designs AI systems the way a senior engineer would.

![Version](https://img.shields.io/badge/version-1.0.0-blue) ![License: MIT](https://img.shields.io/badge/license-MIT-yellow) ![Claude Code plugin](https://img.shields.io/badge/Claude_Code-plugin-d97757) ![Skills](https://img.shields.io/badge/skills-16-green) ![Agents](https://img.shields.io/badge/agents-3-green)

Built by **Christian Thomas** · [GitHub](https://github.com/ChristianMThomas) · [Portfolio](https://christianmthomas.github.io/) · [LinkedIn](https://www.linkedin.com/in/christian-thomas-481b53330/)

</div>

---

## Why this exists

Out of the box, an AI coding agent is brilliant and undisciplined. It will happily run your most expensive model on a one-line CSS fix, forget everything when the context fills up, push a leaked API key, and build three agents where one would do.

Agent Academia 101 is the set of habits I wished my agent had while building [Spidr](https://spidrapp.com), a multi-platform social app. Every skill here started as a fix for a real problem, and it's built for every level: small devs, big teams, and people who've never worked with an AI agent before.

## Quick start

New to Claude Code? Three steps:

1. Open a terminal in your project folder and run `claude`.
2. Install the pack (see [Install](#install)).
3. Type `/start` and answer four quick questions.

If you're not on Opus yet, `/start` tells you exactly what to type (`/model opus`), or keeps going with the model you're on and adjusts who does what. The first `/start` in a project sets it up once. After that it takes seconds.

## What a session looks like

```
> /start fix the login redirect bug

Session primed:

  Task          Fix redirect loop after password reset
  Blueprint     found, green light
  Lead          Opus (main session)

  Who           root-cause the bug → Opus · write the regression test → builder (Sonnet)
  Context       builder gets auth/redirect.ts, the failing flow, the test conventions
  Permissions   auth/ stays with Opus; builder edits tests/ only
  Checks        npm test -- auth · final gate /pre-ship

  Effort        run /effort high
  Modes         compact-opus ✓   token-reduction standard

Say go, or change anything above.
```

Hard and sensitive work stays on the strongest model. Routine work goes to cheaper ones. Everything is checked before it's called done.

## The three commands you'll use most

| Command | When | What it does |
|---|---|---|
| `/start` | Every time you sit down to work | Asks four quick questions, then plans who does what so the hard parts get the strongest model |
| `/pre-ship` | When your change is ready to push | Checks for leaked keys, runs your tests, audits what changed, then commits and pushes |
| `/layout-remix <url>` | When you love a site's layout | Learns how it's built, then rebuilds it with your own brand. Save it to reuse later |

Step-by-step walkthroughs of all three are in [Workflows](#workflows).

## Install

**As a plugin (recommended).** In Claude Code:

```
/plugin marketplace add ChristianMThomas/agent-academia-101
/plugin install agent-academia-101@agent-academia-101
```

This installs all 16 skills and all 3 agents. Plugin skills are namespaced, so you can also call them as `/agent-academia-101:pre-ship`.

**Manual.** Copy any folder from `skills/` into your project's `.claude/skills/` (one project) or `~/.claude/skills/` (every project), and the files in `agents/` into `.claude/agents/`. Each skill is a folder with a `SKILL.md`, so you can take only the ones you want.

Optional, but worth two minutes: [Recommended setup](#recommended-setup) blocks destructive commands and lists free tools that make the security checks faster.

---

## Going deeper

*Everything below is reference. You don't need any of it to get started.*

## Workflows

### `/start`: begin every session

**When:** the first thing you type when you sit down to work.

```
/start                       ask me what we're doing
/start fix the login bug     skip the questions it can answer from the task
```

1. **Welcome and model check.** First time in a project, you get a two-line welcome. If you're not on Opus, it tells you exactly what to type (`/model opus`), or you say "continue" and it adapts to the model you're on.
2. **Four quick questions.** What you're working on, how big it is, whether it touches anything sensitive (auth, payments, user data), and how you like your answers.
3. **Blueprint check.** The first `/start` in a project creates `AGENT-DESIGN.md` once: a full design for AI projects, a quick scan of your test commands and sensitive folders for everything else. Every later `/start` just reads it and gives you the green light.
4. **A routed plan.** Who does each piece (the lead model, `builder`, `scout`, or `gatekeeper`), what context and permissions each gets, how each piece is checked, and the effort level to set.
5. **You say go.** Nothing is built until you approve the plan.

**You get:** a plan you can read in ten seconds, the right model on each part of the job, and checks on everything before it's called done.

### `/pre-ship`: push without leaking anything

**When:** your change is ready to leave your machine.

```
/pre-ship          audit just what changed (the everyday run)
/pre-ship full     audit the whole repo
```

1. **Preflight.** Checks you're not about to push straight to `main`, that you're up to date with the remote, and lists exactly what's about to be pushed.
2. **Secrets scan.** Scans your changes *and every local commit you haven't pushed yet*, since a key you added and deleted two commits ago still gets pushed in the history. Caught here, it can be fixed without rotating the key.
3. **Tests and build.** Runs your project's checks. If anything fails, it stops.
4. **Security audit.** Scoped to what changed, widening automatically when you touch dependencies, auth or security settings. Critical issues stop the push; High and Medium ones wait for your call.
5. **Commit and push.** You approve the commit message, then it pushes. On a feature branch, it points you to `/ship` to open the PR.

Every stage is a gate. If one fails, nothing is committed or pushed, and you get one line per reason. `gatekeeper` (Haiku) runs the checks and your session's model only judges the results, so a clean push costs very little.

### `/layout-remix`: learn a layout, make it yours

**When:** you've found a site whose layout you love and want that structure for your own project.

```
/layout-remix https://example.com            study it, then rebuild it as yours
/layout-remix https://example.com --study    just learn from it
/layout-remix save story-scroll              save the layout as a pattern
/layout-remix use story-scroll               rebuild from a saved pattern, any project
/layout-remix list                           see your saved patterns
```

1. **Ownership check.** Is it your site (then your content can come along, as in a migration) or someone else's (then only the structure does)? Login, checkout and account pages of real companies are off-limits.
2. **Study.** It looks at the page at five screen widths plus one wider than the design, scrolls all of it, tries every control, and works out the rule behind each change. Then it writes `LAYOUT-STUDY.md`: the section map, the layout rules, and 3 to 6 design lessons on why it works. With `--study`, it stops here.
3. **Restyle.** It uses your design system if you have one, or asks four quick questions and builds you an accessible palette, open-license fonts and a motion style. The words are yours, or drafted for your product and marked for review.
4. **Build.** Shared pieces first, then each section, in your project's own stack. Accessible by default, even if the original wasn't.
5. **Verify.** The structure should match the reference and the identity shouldn't: no copied sentences, assets, logos, colors or fonts. Then your build and lint run.
6. **Save it.** Name it once, then reuse it in any project months later without studying the site again.

**You get:** working pages that feel organized like the site you admired and look like you, plus a design lesson you can reuse.

## Every skill

### Session setup

| Skill | What it does |
|---|---|
| `/start` | Your session kickoff. Welcomes first-timers, checks the model (and explains how to switch, or adapts), asks four questions, sets the project up once, then routes the work: who does each piece, what context and permissions each gets, how each is checked. |
| `/compact-opus` | *How the work gets done.* Thinking matched to the problem, lean tool use, no scope creep, and a real check before anything is called done. Ships with evals. |
| `/token-reduction` | *How answers are written.* Result first, sized to the question, and it never drops a warning or something it didn't verify. Levels: standard, `max`, `off`. |

### Context continuity

| Skill | What it does |
|---|---|
| `/handoff` | Writes `handoff.md` (Goal, Current State, Files, Changes, Failed, Next Step) so a fresh session can pick up cold. |
| `/receive` | Reads `handoff.md`, briefs you, and starts on the Next Step. |
| `/handoff-and-receive` | Both in one: saves when context is heavy, resumes after `/clear`. |

### Shipping safely

| Skill | What it does |
|---|---|
| `/pre-ship` | The gated release pipeline, cheapest checks first: preflight, a secrets scan of everything about to be pushed (unpushed commits included), your tests and build, a security audit scoped to the change, then commit and push. `/pre-ship full` audits the whole repo. |
| `/security-cleanup` | An 8-category security audit in diff mode (just what changed) or full mode. Uses gitleaks, semgrep and osv-scanner when installed, remembers accepted risks in `.security-baseline.md`, auto-fixes the safe stuff, and never prints a full secret. |
| `/git-workflow` | Safe commit and push. Checks the branch and remote, reviews every new file before staging, writes commits in your repo's style, and never force-pushes or skips hooks. |

### Code quality and front end

| Skill | What it does |
|---|---|
| `/data-structure-optimizer` | Finds data structures that fit their workload badly and recommends better ones with honest Big-O tradeoffs. Java, Python and JS/TS references. |
| `/layout-remix` | Studies a site's layout at every screen size, explains why it works, then rebuilds that structure in *your* project with your own brand, words and open-license fonts. Saves layouts as named patterns you can reuse months later. |

### AI agent design

| Skill | The question it answers |
|---|---|
| `/agent-architecture` | How many agents do you need, and how do they work together through their tools? |
| `/retrieval-and-state` | How do agents find the right information and keep track of what they need? |
| `/tool-design` | How do agents use sensitive data safely without taking actions they shouldn't? |
| `/agent-evals` | How do you check an agent's correctness, reliability and performance before deployment? *(The most important one.)* |
| `/agent-blueprint` | Runs all four in order and writes one `AGENT-DESIGN.md` plus starter evals. Also powers `/start`'s routing, and writes a lighter one-time blueprint for non-AI projects. |

Every agent-design skill ends with a short "Explain it in an interview" answer, because these four questions come up in AI engineering interviews constantly.

## The agents

| Agent | Model | Effort | Job |
|---|---|---|---|
| `builder` | Sonnet | medium | Well-scoped features and fixes the lead has planned and will review |
| `scout` | Haiku | low | Codebase exploration and small, low-risk edits. Never security, auth, payments or user data |
| `gatekeeper` | Haiku | low | Runs checks (git preflight, secret scans, tests, builds, scanners) and reports pass or fail. No edit tools |

The session's main model is the lead, ideally Opus. It plans, judges and reviews; the agents do the volume. On a clean `/pre-ship`, the lead reads one short report while `gatekeeper` does all the running, so your usage goes where the thinking is.

## Highlights

### Pre-ship came first

We were running our own audit-then-push `/ship` by **June 16, 2026**, built to protect Spidr after learning the hard way that deleting a leaked key in a later commit doesn't remove it from git history. Anthropic began rolling out its official `/ship` command in Claude Code on November 23, 2026, about five months later. Ours is now called `/pre-ship`.

![First /ship run in local Claude Code history: June 16, 2026](assets/ship-first-run.png)

*The earliest `/ship` entry in our local Claude Code history (`~/.claude/history.jsonl`). Our `.claude/` folder was gitignored at the time, so there's no public commit for the original file.*

The two don't compete. Anthropic's `/ship` takes a finished change through the pull request. `/pre-ship` runs *before* any of that and asks one question: is anything in here unsafe to push? Run `/pre-ship`, then hand the clean branch to `/ship`.

### Layout remix and your pattern library

See a site with a layout you love? `/layout-remix <url>` learns *how* it's organized (the grid, spacing rhythm, breakpoints and scroll behavior), writes down the design lessons, and rebuilds it as yours. It never copies the original's words, images, logos or fonts, and a final check makes sure none slipped in.

Then save it:

```
/layout-remix save story-scroll
```

Six months later, in a different project:

```
/layout-remix use story-scroll
```

No re-studying the site. Patterns live in `~/.claude/agent-academia/patterns/` (your personal library, created automatically) or `.agent-academia/patterns/` in a repo (shared with your team through git). Want them somewhere else? Say so on your first save and the pack remembers.

### Design AI systems like a senior engineer

Building an AI feature? The first `/start` runs `/agent-blueprint`, which starts from the simplest design that could work and walks through architecture, retrieval, tool safety and evals. You end up with a design doc and a test set before you write the first prompt.

## How it all connects

```
/start ............... welcome -> model check -> questions -> blueprint (once) -> routed plan
/pre-ship ............ preflight -> secrets -> tests/build -> /security-cleanup (diff) -> /git-workflow
/agent-blueprint ..... /agent-architecture -> /retrieval-and-state -> /tool-design -> /agent-evals
/layout-remix ........ study -> restyle -> build -> verify -> save as pattern
/handoff-and-receive . /handoff (save)  or  /receive (resume)
```

A typical day: `/start`, do the work, `/handoff` if context gets heavy, `/pre-ship` when you're ready to push.

## Recommended setup

### Block destructive commands

`gatekeeper` has no edit tools, but any agent with shell access could still run a destructive command, and an agent's instructions aren't a security boundary. Claude Code enforces command-level blocks through deny rules, which apply to your session and every subagent. Add these to `.claude/settings.json`:

```json
{
  "permissions": {
    "deny": [
      "Bash(git push --force *)",
      "Bash(git reset --hard *)",
      "Bash(git clean *)",
      "Bash(rm -rf *)"
    ]
  }
}
```

None of the pack's skills need these commands. If you ever do, run them yourself.

### Optional tools that make it better

| Tool | Used by | Why |
|---|---|---|
| [gitleaks](https://github.com/gitleaks/gitleaks) | `/pre-ship`, `/security-cleanup` | Faster, more accurate secret scanning |
| [semgrep](https://semgrep.dev) | `/security-cleanup` | Finds injection and unsafe patterns |
| [osv-scanner](https://github.com/google/osv-scanner) | `/security-cleanup` | Dependency vulnerabilities across ecosystems |
| A browser tool (Claude in Chrome, or a Playwright or Chrome DevTools MCP) | `/layout-remix` | Needed to study a page visually |

Everything works without them. The skills fall back to slower methods and tell you what they skipped.

## Notes

- `/pre-ship` uses `/security-cleanup` and `/git-workflow`; `/start` uses `/agent-blueprint`, `/compact-opus` and `/token-reduction`. The plugin installs them together.
- `/git-workflow` leaves AI attribution out of commit messages by design. Edit its Rules section if your team wants it.
- Every skill is plain Markdown. Read them, change them, make them yours.

## Credits

`/layout-remix` is inspired by [JCodesMore's AI Website Cloner Template](https://github.com/JCodesMore/ai-website-cloner-template) (MIT). Its observe, build and compare loop and its approach to reading responsive and motion behavior shaped ours. Our skill is written from scratch and aims somewhere different: learning a layout and restyling it as your own, rather than a 1:1 copy.

## Author

**Christian Thomas**, software engineering student at Mercer University and co-founder of Spidr.

[GitHub](https://github.com/ChristianMThomas) · [Portfolio](https://christianmthomas.github.io/) · [LinkedIn](https://www.linkedin.com/in/christian-thomas-481b53330/)

If this pack saves you time, a star on the repo helps other developers find it.

## License

MIT. See [LICENSE](LICENSE). Use it, fork it, change it, ship it; just keep the copyright notice.

