# Pattern library: save a layout once, reuse it forever

A pattern is a saved layout study plus the reusable code from the user's own rebuild. Months later, "use my story-scroll pattern" rebuilds from it without studying the original site again.

## Where patterns live

Two libraries, checked in this order:

1. **Project library:** `.agent-academia/patterns/` at the repo root. For teams: commit it and everyone on the project shares the same patterns.
2. **Personal library:** the folder named in `~/.claude/agent-academia/config.json`, which defaults to `~/.claude/agent-academia/patterns/`. Every Claude Code user already has `~/.claude/` (Claude Code creates it on first run). On Windows, `~` is the user's home folder, for example `C:\Users\<name>\.claude\agent-academia\patterns\`.

If a folder or the config file doesn't exist yet, create it on the first save. Never ask the user to set anything up first.

### The config file

`~/.claude/agent-academia/config.json`:

```json
{
  "patternsPath": "~/.claude/agent-academia/patterns"
}
```

On the **first save**, tell the user where the personal library will be and offer to change it in one line: `Saving to ~/.claude/agent-academia/patterns (your personal library). Say a different folder if you'd rather.` If they pick another folder, write it to `patternsPath`. Every later save and lookup reads this file, so a custom folder is never lost. If the configured folder has gone missing (for example, a deleted drive), say so and ask whether to recreate it or point somewhere else. Never silently fall back.

## What a pattern contains

```
<library>/
  INDEX.md
  story-scroll/
    PATTERN.md
    code/            (optional)
      ScrollScene.tsx
      useScrollProgress.ts
```

**`PATTERN.md`** is the layout study, plus a header:

```
# story-scroll
Tags: storytelling, pinned-scroll, narrative, landing
Saved: 2026-12-13   Mode: remix | own-site
Reference: <URL> (studied for structure; no content or assets saved)
Stack it was built in: Next.js 16 + Tailwind v4
One line: A pinned scene that advances one story beat per scroll step, then releases into a normal page.
```

followed by the study's section map, layout rules, responsive behavior, interactions and design lessons.

**`code/`** (optional) holds the reusable parts of the user's own rebuild: hooks, layout components and motion helpers, written in their brand-neutral form. Strip brand tokens and copy; keep structure and behavior.

What a pattern **never** contains in remix mode: the reference's copy, images, logos, icons, fonts or brand colors. Those were never collected, and the library stays clean. Own-site patterns may include the user's own content.

**`INDEX.md`** is one line per pattern, kept sorted by name:

```
| Name | Tags | One line | Saved |
|---|---|---|---|
| story-scroll | storytelling, pinned-scroll | Pinned scene, one story beat per scroll step | 2026-12-13 |
```

## Commands

- **Save:** `/layout-remix save <name>` after a run, or say "save this as a pattern". Use a short lowercase-hyphenated name (`story-scroll`, `bento-features`); suggest one from the study if the user doesn't give one, plus 3 to 5 tags. Save to the personal library by default, or to the project library if the user says so ("save it for the team"). If the name already exists, ask whether to overwrite or save it as `<name>-2`. After a run, offer the save once in the delivery report.
- **List:** `/layout-remix list`, or "what patterns do I have". Print both indexes, project first, with the library each came from.
- **Use:** `/layout-remix use <name>`, or "use my story-scroll pattern". Look in the project library, then the personal one. If both have it, use the project's and say so. If there's no exact match, search names, tags and one-liners across both indexes and offer the closest matches. Then skip Phase 1: read `PATTERN.md` in place of a study, adapt any `code/` to the current stack, and continue from Phase 2 (restyle) as normal.
- **Remove:** `/layout-remix remove <name>`, only after the user confirms, and update `INDEX.md`.

## Why files, not a database

A few dozen patterns are easy to search by name and tags, open in any editor, back up, and share through git. If a library grows into the hundreds, semantic search can be added later on top of the same files without changing them.
