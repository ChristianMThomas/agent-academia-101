# Study guide: how to read a layout

The goal is to understand the system behind the page, not to photograph it. One screenshot shows what the page looks like at one size; the rule tells you what it does at every size.

## 1. Look at it like a visitor first

Before measuring anything, scroll the whole page slowly at desktop width and again on a phone width. Note your first impression in one line: what you noticed first, what you understood within five seconds, where your eye went next. That's the hierarchy the layout is built to create, and it's the most important thing to keep.

## 2. Sweep the widths

Capture at **375, 768, 1024, 1280 and 1920** pixels wide, plus one width beyond the design's maximum (max-width limits only show up there). Then drag the width slowly between them and note where the layout changes. Between each pair of captures, record:

- columns per section, and how they stack or reflow
- what hides, collapses into a menu, or changes order
- where text wrapping changes the height of a section
- whether images re-crop or swap

A desktop screenshot scaled down is not a mobile study.

## 3. Measure the system, not the pixels

Use the browser's computed styles (or the DOM) for real values instead of estimating from screenshots. Record each as a **relationship** so it transfers to a new design:

| What | Record as | Example |
|---|---|---|
| Page width | max content width, side gutters per breakpoint | 1200 max, 24 / 48 gutters |
| Grid | columns, gap, how sections use them | 12 columns, 24 gap; features span 4 each |
| Spacing rhythm | the scale the page actually uses | 8-based: 8, 16, 24, 48, 96; sections 96 desktop / 64 mobile |
| Type scale | sizes as ratios, line heights, measure | about 1.25 ratio; body 18/1.6; 60 to 75 characters per line |
| Hierarchy | what's biggest, boldest and highest contrast in each section | one primary action per section |
| Layering | sticky or fixed elements, overlaps, z-order | nav sticks after 80px; hero image bleeds under the nav |

Measure the type with the page's real fonts loaded; wrapping and spacing look wrong if a fallback font is showing.

## 4. Find the driver behind every change

For each thing that moves or changes, find what causes it, because rebuilding it with the wrong cause gives a different experience:

| Driver | How to tell | Typical rebuild |
|---|---|---|
| **Scroll position** | Changes as you scroll and reverses when you scroll back | Intersection Observer, or scroll progress mapped to CSS variables |
| **Pinned scroll scene** | Content stays fixed while you scroll through several steps | Sticky container with a scroll distance and progress value |
| **Click or tap** | Changes only when activated; keyboard should work too | State plus a transition |
| **Hover** | Changes on pointer over; needs a touch fallback | CSS hover, with tap behavior on touch |
| **Time** | Changes on its own: carousels, looping media, typing effects | CSS animation or timers, with pause controls |

Scroll with a real wheel or touch input where you can. Scripted scrolling can skip smooth-scroll libraries and give you the wrong picture. Check for page-wide behavior too: smooth scrolling, scroll snapping, page transitions, custom cursors.

## 5. Try every state

Open menus, switch tabs, expand accordions, step carousels to both ends, hover cards and buttons, focus links with the keyboard, and submit a form empty to see its error states (never submit real data). Record trigger → result for each.

## 6. Write LAYOUT-STUDY.md

```
# Layout study: <site name or "reference site"> (<URL>)
Studied: <date>   Mode: remix | own-site

## First impression
<one or two lines: what the layout makes you notice, in what order>

## Section map
1. <Section type, e.g. "Hero: split, text left, visual right"> (purpose: <what it does for the visitor>)
...

## Layout rules
<page width, grid, spacing rhythm, type scale, layering, as relationships>

## Responsive behavior
<per breakpoint: what reflows, hides, reorders, or crops>

## Interactions
| Element | Driver | Behavior |

## Design lessons
3 to 6 lessons, each: the rule, why it works, how to reuse it.
e.g. "One action per section. Every section ends in a single primary button,
so the visitor never has to choose. Reuse: give each section one job."

## Out of scope
<anything not studied or not rebuilt, and why>
```

In remix mode, describe content by type and length only ("three short benefit cards, about 12 words each"), never by its wording.
