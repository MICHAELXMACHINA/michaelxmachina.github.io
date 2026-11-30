---
title: michaelXmachina — design system
created: 2026-09-01_05-11 WEST
provider: claude-code
psid: 7c96f5cc-5521-4c11-8d35-dd76d491a9f2
model: claude-opus-5
tags: [mxm-site, design-system, tokens]
---

# michaelXmachina — design system

## Current direction, 2026-09-30 05:17 WEST

Codex worker `01a0f07b-d185-7651-954b-48d956bc152f`, parent `01a0f04a-ec53-7b00-91e5-fa68140faedc`. Effective model `gpt-6-astra`, reasoning `xhigh`, witnessed in this exact session's `session_meta` and `turn_context` before substantive work. Original document authorship is retained above.

Michael's September 30 request for an ambitious portfolio and CV supersedes the earlier "quiet editorial" constraint. The current direction is an editorial studio portfolio with large typography and actual client work. Design should help a reviewer identify the client, Michael's contribution and the evidence quickly.

| Element | Current implementation |
|---|---|
| Type | Archivo 500 for display; Work Sans for body. Hero `clamp(3.5rem, 7.85vw, 7.1rem)`, up to 8rem on very wide screens. Case titles 2.4-4rem. Body 1rem with 1.6 line height. |
| Dark palette | Ground `#11140f`, raised `#1b2018`, headings `#f1f1e7`, body `#c8cec0`, secondary `#a7b09d`, lines `#394232`, accent `#d7ef9b`. |
| Light project panel | Matter uses `#e9ecdf` with dark `#20291c` headings and `#34402d` body. |
| Layout | Maximum 1280px; 3rem desktop gutters per side, 1.5rem below 1000px, 1.25rem below 640px. Four linked project previews become two columns on phones. |
| Work order | Astroscale, Matter Venture Partners, Everyday Dose, Ursa Major, then Meritech, OfferFit, Merlyn Mind, Veryfi and Civic. |
| Evidence | Existing screenshots retain their natural aspect ratios in featured projects. My-role labels and collaborator credits sit with the work. Company fundraising news is omitted. |
| Interaction | Sticky native navigation, project anchors, native service disclosures and image hover movement. No page JavaScript. Reduced motion disables smooth scrolling and transitions. |
| Services | Directly after the hero thumbnails and before Selected Projects, per Michael's 2026-10-10 request. Hero CTAs, eyebrow lines, closing section and footer removed the same day; the nav email link is the only contact path and stays visible on phones. |
| CV | Archivo/Work Sans, white print pages, terracotta `#a74832`, 40pt name, 18pt Symantic heading, 10.5pt body. A single main reading order with explicit two-page pagination. |

The portfolio carries imagery. The CV carries selectable text and linked evidence. Avoid decorative AI images, implied authorship of collaborators' visual design, fabricated outcome metrics and keyword stuffing. This is not a new brand-name decision; Symantic Studio remains the source spelling.

Browser acceptance belongs to the parent because this worker could not connect to a browser. PDF visual inspection and extraction checks are complete. See `work/PROGRESS.md` and the CV README for the current verification state.

## Historical design specification, September 1-21

The following preserves the previous direction and measurements. Its color, type, layout and motion specifications are superseded by the current section above.

Extracted from the built `/work` page, not invented. Every value below is what actually
ships. When this file and the CSS disagree, the CSS is wrong — fix it here first, then there.

Purpose: stop re-deciding the same things each session. Without a fixed target, output drifts
toward the generic average every time (see `design-research.md` §1).

---

## Named direction

**Quiet editorial, near-black, type-led.** Not a tech-agency page and not a design portfolio.
The work is shown at full width and the writing around it stays small and calm. Confidence
comes from restraint and scale contrast, never from ornament.

What this direction forbids: gradients, glassmorphism, rounded cards with soft shadows, icon
rows, uppercase letterspaced micro-labels, three-up feature grids, emoji.

## Color

| Token | Value | Use |
|---|---|---|
| `--paper` | `#070707` | Page ground |
| `--raised` | `#0b0b0a` | Section band — one step up, deliberately barely visible |
| `--ink` | `#eceae4` | Headings, client names, anything that must read first |
| `--body` | `#c5c3bc` | Body copy |
| `--dim` | `#a3a19a` | Notes, credits, component lists |
| `--line` | `#343430` | Hairlines and borders |

Warm-neutral, not blue-black. No accent color: the client logos and screenshots supply all
the color on the page, so the chrome stays out of their way. If an accent is ever added it
should be a single hue used once, not a palette.

## Type

Two families. Contrast comes from **weight and width**, not from serif-vs-sans — a serif
(Instrument Serif) was tried in v1 and rejected as too curvy and tall.

- `--display` — **Archivo** 500/600, tight tracking (`-0.02em` to `-0.035em`). Headings only.
- `--sans` — **Work Sans** 400 body, 500 for emphasis. Readability takes priority over a thin texture.

### Scale (all fluid)

| Element | Size |
|---|---|
| `h1` | `clamp(2.3rem, 6.4vw, 4.5rem)` |
| Section head `h2` | `clamp(1.7rem, 4vw, 2.6rem)` |
| Column head `h2` | `clamp(1.6rem, 3.4vw, 2.3rem)` |
| Lead case `h3` | `clamp(1.6rem, 3.4vw, 2.4rem)` |
| Case `h3` | `clamp(1.35rem, 2.6vw, 1.8rem)` |
| Lede / clarify | `clamp(1.05rem, 1.6vw, 1.22rem)` |
| Body | `1.02rem` / line-height `1.6` |
| Notes, credits | `0.93rem` / line-height `1.9` |
| Component lists | `0.9rem` / line-height `1.85` |

The h1-to-body jump is roughly **4.4×** at desktop. Keep large jumps; adjacent sizes read as
indecision.

## Layout

- Text column: `--max` **1080px**, gutter `2.5rem`, via `.wrap`.
- Breakpoints: **520** (component lists to one column), **640** (Also grid to one column),
  **700** (lead case stops bleeding), **800** (Brand/Content stack).
- `html, body { overflow-x: clip }` — `clip`, never `hidden`, so body never becomes a scroll
  container and `position: sticky` keeps working.
- Full-bleed pattern: `width: 100vw; margin-left: calc(50% - 50vw)`, reverted below 700px.

## Motion

Content is always fully opaque. A short entrance translation adds restraint without
risking faint copy when a browser suspends its animation clock.

- Entrance: `translateY(12px)` to zero, `.55s ease`, existing stagger where present.
- IntersectionObserver: threshold `0.08`, rootMargin `0px 0px -8% 0px`, unobserve after firing.
- A 2s timeout settles any elements the observer missed. No JS leaves content visible.
- `prefers-reduced-motion` disables translation in CSS and short-circuits the observer.
- Marquee: existing algorithm preserved, `0.45px` per frame, pauses on hover/focus/scroll.
- Hover fades: `.25s ease` on logos only.
- Services expand through native `details` / `summary`, on user action, with no animation
  dependency. Keyboard activation and no-JS operation are native browser behavior.

The previous opacity reveal is superseded by Michael’s September 21 readability request.

## Images

- Screenshots: full container width, natural height. **Never** `object-fit: cover` in a fixed
  ratio box — it crops headlines — and never `contain`, which letterboxes. Let the image be
  its own height.
- Compress to under ~200KB, ~1600–1800px wide, JPEG q72–80.
- Client logos: forced white via `filter: brightness(0) invert(1)` at `0.62` opacity, `1` on
  hover. Uniform white is a decision, not a limitation — two logos (Meritech, Braze) ship
  dark-only, so it is also what keeps them visible.
- Logo heights are **hand-tuned per mark** (15–42px), because the aspect ratios run 2:1 to
  11:1. A single fixed height would make the wide wordmarks enormous.

## Accessibility floors

- Touch targets **≥44px**. Icon-only links get `min-height: 44px` via flex, which grows the
  hit area without resizing the mark.
- Every image carries real `alt`; duplicated marquee rows are `aria-hidden` with `tabindex="-1"`.
- No horizontal page scroll at any width. Verified at 375 / 768 / 1440.

## Writing rules

Learned the hard way on this page — these are content rules, and they were the difference
between the first draft and the current one.

- **Present, don't argue.** State what the work was. No invented conceptual framing
  ("the problem" / "the move"), no thesis dressed up as insight.
- **No hedging or explanatory prose** telling the reader what the page is doing.
- **Title Case** for anything that is not a sentence.
- **Facts only.** Funding figures and dates get a source link. Adjacency is never causation:
  say when a round closed, never imply the work caused it.
- **Unknowns stay marked**, never filled with a plausible guess.
- Agent-written lines get flagged for M, never passed off as his voice.
- **No arrow glyphs on outbound links** (no ↗, ↘, →). Michael, 30 Nov 2026: "i hate the arrow for clickouts." Plain link text only.

## Process

1. Fix the direction before writing code. Ambiguity collapses toward the generic mean.
2. Make a coherent, reviewable pass. Keep historical snapshots; create a new variant only when a comparison is needed.
3. Verify by measurement, not by screenshot alone — and know the artifacts: a hidden browser
   pane suspends `requestAnimationFrame` and reports `clientWidth: 0`, so motion cannot be
   observed and computed styles freeze mid-transition. Emulate a viewport to force real layout.
4. Read the page as a stranger would before calling it done.

## Revision — 2026-09-21, Michael’s visual review

Provider: codex; PSID: 01a0c4df-7da9-7c61-9d4f-d655c4b7a0d7 (environment-witnessed).
Effective model and reasoning: unknown; no exact runtime witness available.
Timestamp: 2026-09-21 17:52 WEST.

Michael reopened the header and service layout, requested stronger text contrast,
and supplied the project copy. The earlier no-header decision is superseded:
**Symantic Studio** is now the header identity. Preserve the quiet editorial direction,
Archivo, image proportions, and existing marquee algorithm.

- Body and secondary text use the revised color tokens above, with body weight 400.
- Header: identity at left; Work and Brand Strategy / Content section navigation.
- Services: two native disclosure panels, closed initially; users choose when to expand.
  No scroll-triggered expansion or layout shifts as someone reads.
- Projects: image, then a two-column caption separating identity/role from description,
  credit, case-study link and dated news. One column on small screens.
- Content stays visible; replace opacity-based reveals with an optional short entrance
  translation so a suspended animation cannot make the text faint.
- Existing versions remain historical comparisons; no new variant is needed for this pass.
- Landing page remains unchanged at Michael’s explicit request.


## Publication refinement, 2026-09-30 04:51 WEST

Codex `01a0f04a-ec53-7b00-91e5-fa68140faedc`, gpt-6.1-sol/high, exact runtime witness. Michael authorized editorial/aesthetic discernment and publication. The quiet near-black Archivo/Work Sans direction stays in force. Header navigation now includes Services, Work and CV. The hero adds a restrained Michael Ketigian byline and text links for projects/contact. The footer adds professional contact and a CV download. Homepage content remains unchanged under his prior specific decision. Case descriptions are concise factual statements; corporate superlatives and unsubstantiated beverage-health claims are removed. The headline's purpose-driven positioning is retained as an editorial choice for review tomorrow. Public CV uses the related paper/terracotta design; sources remain privately editable.
