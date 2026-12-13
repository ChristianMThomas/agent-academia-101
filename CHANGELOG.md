# Changelog

All notable changes to Agent Academia 101. Versions follow [Semantic Versioning](https://semver.org).

## [1.0.0] - 2026-12-13

### Added
- First public release on GitHub, under the MIT license.

## [1.0.0-rc.1] - 2026-12-13

### Added
- `/layout-remix` pattern library: save a layout as a named pattern (`save`), reuse it in any project (`use`), and `list` or `remove` patterns. Personal library in `~/.claude/agent-academia/patterns/` (location configurable), team library in `.agent-academia/patterns/`.
- Full README rewrite: quick start, a sample session, grouped skill tables, optional tools, author section.
- README Workflows section: step-by-step everyday runs of `/start`, `/pre-ship` and `/layout-remix`.
- README reordered for newcomers: the essentials and a "three commands you'll use most" table up top, reference material under "Going deeper".

## [0.9.0] - 2026-12-13

### Added
- `/layout-remix`: study a site's layout, write `LAYOUT-STUDY.md` with design lessons, and rebuild the structure with your own brand, content and open-license fonts. Ownership check, no rebuilding of real login or payment pages, accessibility built in, and a distinctness check against the source.

## [0.8.0] - 2026-12-13

### Changed
- `/start` welcomes first-time users, explains how to switch to Opus in plain steps, and never blocks on the model: routing adapts to Opus, Fable, Sonnet or Haiku as the lead.

## [0.7.0] - 2026-12-13

### Added
- `gatekeeper` agent (Haiku, low effort, no edit tools) runs `/pre-ship`'s mechanical checks so the lead only judges results.
- Recommended deny rules for destructive commands.

## [0.6.0] - 2026-12-13

### Changed
- `/pre-ship` runs cheapest checks first: preflight, secrets scan of all unpushed commits, tests and build, then a diff-scoped audit.
- `/security-cleanup` gains diff and full modes, real-scanner support (gitleaks, semgrep, osv-scanner) and an accepted-risk baseline.
- `/git-workflow` checks branch and remote, reviews new files before staging, matches the repo's commit style, and never force-pushes or skips hooks.

## [0.5.0] - 2026-12-13

### Changed
- The blueprint is a one-time step per project: the first `/start` creates `AGENT-DESIGN.md` (full design for AI projects, a quick setup scan for others); later runs read it.

## [0.4.0] - 2026-12-13

### Changed
- `/start` routes every session through `/agent-blueprint` session mode (who, context, permissions, checks).

## [0.3.0] - 2026-12-13

### Added
- Agent design skills: `/agent-architecture`, `/retrieval-and-state`, `/tool-design`, `/agent-evals`, and `/agent-blueprint` to run them together.

## [0.2.0] - 2026-12-13

### Added
- `/start` questionnaire with model routing; `builder` (Sonnet) and `scout` (Haiku) agents.

### Changed
- `/compact-opus` rewritten as a work-discipline mode for current Opus models; `/token-reduction` sizes answers to the question and never drops warnings.

## [0.1.0] - 2026-12-13

### Added
- First packaged release: `/start`, `/compact-opus`, `/token-reduction`, `/handoff`, `/receive`, `/handoff-and-receive`, `/git-workflow`, `/security-cleanup`, `/data-structure-optimizer`, and `/pre-ship` (originally `/ship`, in use since June 16, 2026).
