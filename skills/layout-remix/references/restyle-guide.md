# Restyle guide: make it yours

The rebuild keeps the reference's structure and changes everything a visitor would recognize it by. If someone who knows the reference site sees yours, they might think "similar layout", never "same site".

## 1. Brand tokens

**If the project already has a design system** (Tailwind theme, CSS variables, a tokens file, a component library), use it. Only fill gaps.

**If not,** ask up to four short questions in one go:
1. The product or brand name.
2. What it is, in one sentence.
3. Three words for how it should feel (for example: calm, precise, premium).
4. A color they like, or "surprise me".

Then generate:

- **Palette:** one primary, one accent, neutrals from near-white to near-black, plus success, warning and error. Prefer `oklch` values where the stack supports them, since they're easier to keep consistent in lightness. Check every text and background pair for WCAG AA contrast (4.5:1 for body text, 3:1 for large text and UI elements).
- **Type:** a pairing from open-license fonts (Google Fonts or Fontsource), self-hosted where the stack allows. Match the *role* of the reference's fonts (for example, a geometric sans for headings), not the font itself. Keep the reference's type *scale* ratios from the study.
- **Shape and depth:** corner radius, border and shadow style that fit the three feel words.
- **Motion personality:** durations and easing (snappy: 150 to 200ms ease-out; smooth: 300 to 500ms ease-in-out), always with a reduced-motion fallback.

Write the tokens where the project expects them: its Tailwind theme, CSS variables, or tokens file.

## 2. Content

- **User's own copy first.** Ask if they have it.
- **Otherwise draft it** for their product, matching each section's *length and job* from the study (a 6 to 10 word headline, three short benefits). Mark drafted copy clearly (a `TODO: review copy` comment, or a list in the delivery report) so it doesn't ship unreviewed.
- **Never adapt the source's wording.** Rewording someone else's sentences still carries their expression. Start from what the user's product does.

## 3. Images, icons and media

- The user's own images and logo first.
- Otherwise, neutral placeholders at the right aspect ratios, or simple generated shapes or SVG patterns in the new palette.
- Icons from an open-source set the project already uses, or Lucide, Heroicons or Phosphor.
- Never the source's images, icons, logos, illustrations, or video.

## 4. Distinctness checklist (remix mode)

Run this before calling the restyle done:

- [ ] Different primary and accent colors from the reference
- [ ] Different fonts (open-license, matched by role, not by name)
- [ ] No run of 8 or more words matching the reference's copy
- [ ] No files, URLs, logos, icons or illustrations from the reference
- [ ] Brand name and product are the user's own
- [ ] Nothing that suggests affiliation with the reference (no "official", no similar name, no similar logo)

## 5. Own-site mode

When the user owns the reference site, keep their copy, images and logo; that's the point of a migration. Still:

- Check that the fonts are licensed for the new setup (web licenses are often per domain), and switch to open-license equivalents if unsure.
- Fix what the original got wrong: contrast, heading order, alt text, focus states.
- Keep the old URLs working, or list the redirects needed.
