---
name: layout-remix
description: Learn how a website's layout works, then rebuild that structure in your own project with your own brand, content and fonts. Studies the page at every screen size, writes LAYOUT-STUDY.md explaining why the layout works, builds an original, accessible version in your stack, and saves layouts as named, reusable patterns. Use /layout-remix <url>, /layout-remix <url> --study to only learn, /layout-remix use <pattern> to rebuild from a saved pattern, or /layout-remix list. Also use when the user wants a site "like" another one, asks for one of their saved patterns, wants to study or reverse-engineer a layout, or wants to migrate a site they own.
argument-hint: "<url> [--study] | use <pattern> | save <name> | list | remove <name>"
---

# Layout Remix

Take the **structure** of a site you admire (its grid, spacing rhythm, section flow, responsive behavior and interaction patterns) and rebuild it with **your identity**: your brand, your words, your images, open-license fonts. The result should feel organized like the reference and look like you.

Two outputs:
- `LAYOUT-STUDY.md`: what the layout does and why it works. With `--study`, stop here.
- Working, accessible pages in the user's existing project and stack.

Read [the study guide](references/study-guide.md) before Phase 1 and [the restyle guide](references/restyle-guide.md) before Phase 2. For `save`, `use`, `list` and `remove`, read [the pattern library guide](references/pattern-library.md).

**Using a saved pattern?** (`/layout-remix use <name>`, or "use my story-scroll pattern"): find it in the pattern library, skip Phases 0 and 1, and start at Phase 2 with the saved pattern in place of a fresh study.

## Phase 0: Scope and ownership

Settle these before opening the page. Ask only what you can't infer.

1. **Whose site is it?**
   - **The user's own** (they say so and it matches their project or domain): *own-site mode*. Their content and assets may be reused, for example to migrate from WordPress or Webflow. Still check font licenses.
   - **Someone else's:** *remix mode*. Only structure and behavior carry over. Content, images, logos, icons, brand colors and fonts don't.
2. **Is the page off-limits?** Never rebuild login, sign-up, checkout, payment or account pages of a real organization, or anything meant to be mistaken for the original. Offer a generic, clearly fictional version of the pattern instead. Pages behind a login, and anything that requires getting past bot protection, are out of scope.
3. **Terms of service.** If the site's terms or `robots.txt` forbid automated access, tell the user and let them decide before continuing.
4. **Where does it go?** Use the user's existing project, its framework, styling approach and conventions (from `AGENT-DESIGN.md` Session Routing, `CLAUDE.md` and the package manifest). Don't impose a new stack. In an empty folder, ask; suggest Next.js with Tailwind if they have no preference.
5. **Which pages?** Default to the one URL given. Several URLs from one site share components; map each to a local route.

## Phase 1: Study the layout

Follow the study guide. In short: look at the page at several widths, scroll all of it, try every control, and work out the **rule** behind each change, not just its appearance at one size.

Capture with whatever browser tool the session has (Claude in Chrome, a Playwright or Chrome DevTools MCP, or the built-in browser). Without a browser, fetched HTML can still give the section structure, but say plainly that the visual study is limited.

Write `LAYOUT-STUDY.md` (in `docs/` if the repo has one, otherwise the root) with the section map, layout rules, responsive behavior, interaction inventory and **design lessons**: why this layout works. Explain the lessons so a beginner learns something.

In remix mode, the study records structure and measurements only. Note that a hero headline exists and roughly how long it runs, not what it says. Don't download the source's assets.

**`--study`:** stop after this phase and summarize the three most useful lessons.

## Phase 2: Restyle brief

Follow the restyle guide to settle the new identity before any code:

- **Brand tokens:** from the project's existing design system, Tailwind config or CSS variables if it has them. Otherwise ask a few short questions (name, what it is, three words for the feel, a color they like) and generate an accessible palette, an open-license type pairing, radius, shadow and motion style.
- **Content:** the user's real copy, or a draft written for their product and marked for review. Never the source's words.
- **Images:** the user's own, properly licensed ones, or neutral placeholders sized to the layout.

Show the brief in a few lines and get a yes. This is the moment to adjust direction cheaply.

## Phase 3: Build

1. **Foundations first:** tokens, fonts, page width, and the shared components (nav, buttons, cards, footer) with every state: hover, focus, active, open, and each breakpoint.
2. **Then sections,** each built from the study's rules and the restyle brief. Independent sections can be built in parallel.
3. **Recreate behavior by its driver.** A scroll-driven reveal stays scroll-driven; a hover effect stays a hover effect. Use the brief's motion style, and respect `prefers-reduced-motion`.
4. **Accessible by default,** whatever the source did: landmarks and heading order, AA contrast, visible focus, alt text, keyboard-operable controls, tap targets of at least 44px on mobile.

**Who does what:** `scout` (Haiku) does the capture passes and measurements; the lead writes the study's rules and lessons and the restyle brief; `builder` (Sonnet) builds sections from a brief containing the study excerpt, tokens, destination file and finish line; `gatekeeper` runs the checks. Brand and design judgment stays with the lead.

## Phase 4: Verify

1. **Structure check (should match the reference):** compare the reference and the rebuild at the same widths and scroll positions. Section order, grid behavior, breakpoint changes and interactions should line up. Fix the most visible structural differences first.
2. **Identity check (should not match, remix mode):**
   - No sentence of the source's copy in the build. Have `gatekeeper` compare the source page's text with the built pages and flag any run of 8 or more matching words.
   - No asset URLs or files from the source domain, and no logos.
   - A different palette and type than the source.
3. **Quality check:** `gatekeeper` runs the project's build, lint and type check, plus an accessibility scanner if one is installed (don't install without asking). The lead checks mobile overflow, focus states and reduced motion by hand.

Done means all three checks have run. Name anything that differs or wasn't checked instead of calling the result finished.

## Deliver

Report in a few lines: the routes built and how to run them, where `LAYOUT-STUDY.md` is, the three most useful design lessons, the checks that ran, and any gaps. Then offer to **save it as a pattern** with a suggested name and tags, so it can be reused later without studying the site again (see the pattern library guide).

## Rules

- **Structure, not identity.** In remix mode, never carry over the source's copy, images, logos, icons, brand colors or licensed fonts.
- **No look-alikes of real organizations,** and never their login, payment or account flows.
- **Fit the user's project.** Their stack, conventions and design system come first.
- **Accessible output always,** even when the reference isn't.
- **Patterns keep structure only.** A saved pattern holds the study and the user's own reusable code, never the reference's content or assets.
