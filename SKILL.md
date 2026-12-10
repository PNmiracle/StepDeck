---
name: interactive-step-slides
description: "Turn slides, a PPT, lecture notes or a paper section into a click-to-advance interactive HTML deck with color-coded term arrows between formulas, animated right-rail figures, and a click-synced presenter script."
---

# Interactive step slides with a click-synced presenter script

Use this when the user wants a deck (often a math or technical proof talk) where **every click reveals one step on the slide and highlights the matching verbatim script line** for the speaker, with **many figures and animations**, and a script that only the speaker sees.

## What the finished deck does

1. **One idea per click.** Each slide has steps 0…max. Every element tagged `data-s="k"` appears at click k; the newest derivation line is tinted. → / Space / click advances; ← / right-click goes back; Home / End jump.
2. **Click-synced verbatim script (presenter view, key P).** The slide shrinks to the left; on the right the full spoken script for the slide is listed as blocks “On entering the slide”, “Click 1”, “Click 2”… The block for the current click is highlighted and auto-centred. Each block names the equation numbers that appear at that click.
3. **Formula readings.** Inside the script, every formula has a blue **Read:** line spelling out how to say it aloud.
4. **Transitions.** Each slide's script ends with a dashed “Transition → next slide” sentence. The slide footer (visible to the audience) shows “← from (eq) … next → step”.
5. **Audience window.** “Audience window” opens a second window (`#audience`) that shows only the slides: no script, notes, or controls. Both windows stay in sync through `postMessage` + `BroadcastChannel`, and keys pressed in either window drive both.
6. **Derivation lines.** Each line shows its equation number at the right, a “↓ how this line follows” caption, and chips for every earlier equation it uses.
7. **Equation ledger (right rail).** Cards for the cited equations, with number, name, source section and formula. The cards used by the current click glow red; unused ones are faded. Tags: “last class ✓”, “stated last class”, “new”.
8. **Per-line annotations.** The current line expands a box: *How it comes* (the derivation reason) and *Symbols* (meaning of each important symbol). Key A / “Labels” expands all annotations at once.
9. **Proof-path strip.** On main-proof slides, a row of pills (e.g. (197) → (198) → … → (220)) marks what is done and where we are.
10. **Many figures and animations, all driven by clicks.** Curves draw themselves, regions grow, dots move and merge, bars grow and re-split, highlights switch on, bits pop in on entry. There is a small figure panel in the rail of derivation slides.
11. **Sections and progress.** Section label colours (blue for setup sections, red for the main result) and a segmented progress bar. **No timer.**
12. **Chapter jumps.** A slide with `data-chap="Name"` starts a chapter. **G** or the “Sections” button opens a menu of chapters and slides (current one highlighted); **1–9** jump to chapter n; clicking a progress-bar segment jumps to that slide; any element with `data-jump="slideId"` (e.g. Roadmap items) jumps on click. The counter and presenter header show the chapter name. Jumps from the audience window are forwarded to the presenter, so both stay in sync.
13. **Resizable presenter panel.** In presenter view, drag the bar on the left edge of the script panel to make the slide (what the audience sees) larger or smaller (18–70% of the window). Double-click the bar to reset to 38%. The width is remembered in `localStorage`; the slide refits and arrows redraw while dragging, and dragging never advances a slide.
14. **Why it matters.** An annotation box can also show *Why it matters* (`data-why`) above *How it comes* and *Symbols*.
15. **Highlighter marks.** Key phrases on a slide (`window.HILITE[slide]`) get a yellow highlighter stroke that wipes in when the element carrying them is revealed. Key phrases in the speaker script (`window.SHILITE[slide]`) are marked in the presenter panel, strong in the current click block and faded in the others, so the speaker sees at a glance what to stress.

## Quick reference: controls

| Key / control | Action |
|---|---|
| → · Space · Enter · click on slide | next step |
| ← · Backspace · right-click | previous step |
| Home / End | first / last slide |
| **G** or “Sections” (always visible) | chapter and slide menu; Esc closes |
| **1–9** | jump to chapter n |
| click the progress bar / a `data-jump` element | jump to that slide |
| **P** | presenter view (click-synced script with “Read:” lines, highlighted key phrases and transitions) |
| drag the presenter divider · double-click it | resize the script panel · reset |
| “Audience window” | slides-only second window for the projector, kept in sync |
| **F** / “Arrows” | toggle the colour-coded term arrows |
| **A** / “Labels” | expand every annotation |
| **N** / “Notes” | short speaker cue |

Two tested reference decks: the ECE 723 converse deck (https://pnmiracle.github.io/ece723-distributed-estimation/converse-slides.html) for long proofs, and the CAS 746 paper talk (https://pnmiracle.github.io/cas746-frank-wolfe/) for a paper presentation: figures from the paper with highlight boxes, a one-row-per-click formula table with an explanation box, a step-by-step geometric figure for a definition (the Frank–Wolfe gap), term arrows from rail cards, highlighter marks on slides and script, and the resizable presenter panel.

## Workflow

1. **Read the source fully** (PPT text, PDF pages, notes, prior-class transcript). List the theorem chain and every displayed equation with its number.
2. **Decide what the audience already knows.** If there is a transcript of the previous talk, mark results already proved (cite only, tag “last class ✓”), results only stated (explain the idea), and new material (derive). Put the time into the new material and the key insight.
3. **Plan the proof path and the time.** One slide per logical move. Total `data-plan` seconds = the talk length (e.g. 1200 for 20 min); the plan only sizes the progress bar. Add an opening “bridge” slide (what we reuse / what is new) and a closing “in three steps” summary. Move optional material to a “Backup” slide with `data-plan="0"`. Give the first slide of each part `data-chap="Part name"` and an `id`, so the Sections menu, number keys and Roadmap links (`data-jump`) can reach it; the Backup slide gets its own chapter.
4. **Write each slide as steps.** Every derivation line has `data-s`, `data-eq`, `data-uses`, `data-via`, `data-why`, `data-how`, `data-sym`. Start each derivation from the cited inputs, never from mid-air. End boxed results with class `box`.
5. **Add at least one animated figure per slide** (see the figure recipes). Typical set for a proof talk:
   - a mechanism picture of the setting
   - a geometric picture of the key lemma
   - a merge/move animation for any re-counting argument
   - a stacked bar for any “sum of contributions” identity
   - a two-curve crossing for the “ceiling vs floor” argument
   - a monotone-curve-under-a-level-line plot for inversions
   - a region map for case splits
   - growing bars for a max of several bounds
6. **Write the script** in `window.SCRIPT`: one string per click, **exactly `max+1` strings per slide**. Wrap every formula reading in `»…«`. Add the transition `n` and the footer bridge `b`.
7. **Fill the registry** `window.EQS` with every equation that appears in a rail or a chip.
8. **Verify headlessly** (playwright + Chrome, if available):
   - Press → through the whole deck, collect `pageerror`s, and screenshot the figure slides after the transitions finish (≈1.5 s).
   - Check that `slides[i].max+1 === SCRIPT[i].s.length` for every slide.
   - Test the audience sync: open the presenter page, trigger `#baw`, press keys in both windows, compare `#ctr`. One key in the audience window must advance exactly one step.
   - Test the jumps: press G and click a slide, press a number key, click a progress-bar segment and a `data-jump` element, and compare `#ctr` each time.
   - Check that every `HILITE` phrase produced a `mark.hi` on its slide and every `SHILITE` phrase occurs in that slide's script (exact text); a typo silently drops the highlight.
9. **Deliver.**
   - Publish the page as an artifact for preview and sharing.
   - Also send the .html file: the artifact viewer usually blocks the second window, so presenting with an audience window needs the downloaded file opened in Chrome.
   - Say that MathJax needs internet.
   - Ask the user to click through once on the presenting machine.

## Markup reference

| Attribute / class | Where | Effect |
|---|---|---|
| `data-s="k"` | any element (HTML or SVG) | hidden until click k; the newest gets `.cur` |
| `data-on="k"` | any element | gets class `.on` from click k (drives highlights and motion) |
| `.ln` + `data-eq` | derivation line | equation number at the right |
| `data-uses="a,b"` | `.ln` | chips + rail cards a, b glow at this click |
| `data-via` | `.ln` | “↓ …” caption: how this line follows |
| `data-how`, `data-sym` | `.ln` | annotation box; `data-sym="tex::meaning;; tex::meaning"` |
| `.ln.box` | `.ln` | framed key result |
| `.body[data-rail="a,b"]` | slide body | builds the “Equations used” rail from `EQS` |
| `.railfig` | inside `.body` | moved to the top of the rail (small figure) |
| `section[data-trail="x,y"]` | slide | proof-path strip, with x,y as the current pills |
| `.say`, `.note` | blocks | callout and secondary text |
| `section.E` | slide | red section colour (main result) |
| `aside.notes` | slide | short cue (key N); the full script lives in `SCRIPT` |
| `section[data-chap="Name"]` | slide | starts a chapter: Sections menu (G), number keys 1–9, gap in the progress bar |
| `data-jump="slideId"` | any element | click jumps to the slide with that `id` (step 0); e.g. Roadmap items |
| `data-only="k"` or `"j,k"` | any element | gets `.on` only at those clicks (e.g. a highlight box that moves across a figure) |
| `data-why` | `.ln` | “Why it matters” line in the annotation box |
| `window.HILITE={slide:["phrase",…]}` | data script | highlighter marks on the slide (exact text, first occurrence) |
| `window.SHILITE={slide:["phrase",…]}` | data script | marked phrases in that slide's presenter script |

**Script format** (`window.SCRIPT[i]` for slide i):
```js
{ s:["On entering…", "Click 1 … »reading of formula«", …],  // length = max+1
  n:"Transition sentence to the next slide",
  b:["← from (eq or idea)", "next → (step)"] }               // footer bridge
```
**Registry**: `window.EQS = { '197':['Name','Source section',String.raw`tex`], … }`. Optional `window.EQ_OLD / EQ_STATED / EQ_NEW` (arrays of keys) for the tags, `window.TRAIL=[['197','van Trees'],…]`, and `window.EQLABEL={key:'label'}` for non-numeric keys.

## Figure and animation recipes (all click-driven)

- **Self-drawing curve or line:** `<path class="draw" data-on="k" pathLength="1000" …/>`
- **Region or bar grows** from a corner or from the left: `class="grow"` / `class="growx"` with `data-s="k"`
- **Move or merge objects:** `<g class="mv" data-on="k" style="--tx:120px;--ty:-40px">`. Give several copies of one object the same target, so they visibly merge into one.
- **Highlight a group:** CSS such as `.pts.on circle.in{fill:var(--acc)}` with `data-on` on the group
- **Fade an old state and show a new one:** `class="fade" data-on="k"` on the old element, `data-s="k"` on the new one
- **Shift a curve to show a parameter change:** wrap it in `.mv` with `--ty`, and keep a dashed copy at the old position
- **HTML bars:** `.hb` flex children with `growx`; re-split by toggling `flex-basis` on `.on`. `.bars` rows with `--w:60%` grow on reveal.
- **Entry animation** (plays each time the slide opens): `.slide.act .bit{animation:pop .45s var(--d) both}`
- **Compute curve paths in Python**: map data to SVG coordinates, use a `clipPath` for the plot area, and draw at real pixel size (an SVG `width` equal to the viewBox width).
- Keep `@media(prefers-reduced-motion:reduce)` turning motion off.

## Writing rules

- **Script:** spoken English, short sentences.
  - Each click block starts with what to look at, then reads the formula `»…«`, then gives one sentence of intuition.
  - Use “last class” links to reuse known results.
  - Every slide's `n` names the question the next slide answers.
- **Readings:** say every symbol (“the trace of J sub T comma R at theta is at most four v q times H sub theta of T given R”).
- **Slide text:** titles state the point; `data-via` captions say *why* a line follows; `data-how` adds the detailed reason; `data-sym` names each important symbol once.
- Prefer intuition over regularity conditions; show a tiny numeric check where an identity is surprising.
- **Highlights:** 1–4 phrases per slide in `HILITE` and 2–5 per slide in `SHILITE`: the takeaway, the surprising fact, the names the audience must remember (“inductive bias”, “best of all four”, “a guide, not a guarantee”). Never highlight whole sentences; a highlight that covers everything stresses nothing.

## Current feature set (summary of the latest tested deck)

The reference deck https://pnmiracle.github.io/ece723-distributed-estimation/converse-slides.html (and its 40-slide full version https://pnmiracle.github.io/ece723-converse-full/) has everything below. When starting a new deck, copy its `<style>` and engine `<script>` and replace the slides and data; the template at the end of this file is the older minimal engine.

**Layout: left derivation, right rail**
- Stage 1280×720 scaled to fit. Derivation slides use `.body` = left column (`.deriv`, scrolls) + right rail (318 px).
- Right rail, top to bottom: sticky **Current goal** box (target equation, goal sentence, “Then: …”, turns “✓ reached” when the target line appears); the slide's **figure** (`.railfig`); **Inputs used on this slide** cards.
- Rail focus mode: at each click, the cards this line uses glow and move to the top, unused cards collapse, the goal box compacts, and the rail auto-scrolls so all used cards are fully visible (figure first when it changes at this click). Run the scroll three times (60/350/700 ms) with a click token, so stale passes from earlier clicks are ignored; recompute the used cards inside each pass.
- Full-width slides (`.body.full`) for title, roadmap, strategy and summary slides.

**Each derivation line**
- Sticky header `.lhd`: “↓ from (chips…) · caption”, the formula, a small **Read:** line (English reading), and the arrow pills. The equation number sits at the right of the formula, **with a short memorable nickname under it**.
- Formulas wider than the column shrink to fit (`fitMath`, min 50%).
- The current line expands an annotation, in this order:
  1. **Where it comes from**: one row per input, with chip, name, location (“this slide, above” / “slide 9 · III-E” / “cited from the paper” / “standard fact”) and role.
  2. **Symbols in this formula**: every symbol explained even if seen before; 2–4 key symbols first, highlighted.
  3. **In the paper**.
  4. **In plain words**, with the gist highlighted.
  5. **Step by step**, with the last step marked.
  6. **Why it matters**.
- Key terms in the explanations are bold-highlighted by a keyword regex (`hl()`).
- Scrolling: a new formula is placed near the top with its arrow sources still visible above it. The long annotation is never auto-scrolled to, and the header stays visible.

**Colour-coded term arrows**: see the next section.

**Figures and animation (right rail, with legend and one-line caption)**
- One figure per derivation slide where possible, 290×200 viewBox, revealed in sync with the lines (`data-s`, `data-on`, `class="draw"` for self-drawing paths, `growx`/`growy` for bars).
- Library of tested figure types:
  - minimax risk curves with sup dots
  - log-likelihood slopes (the score)
  - bit cells split into localization vs surplus
  - four floors as log-scale bars, with the binding one dashed
  - inputs routed to messages with averaged scores
  - J_Z vs J_T bars
  - stacked chain-rule bar
  - van Trees hyperbola with an impossible region
  - a ceiling bar mapped to a floor point
  - saturating E U curve
  - exponential bit floor
  - entropy-split bar under a budget line
  - widening densities for a block score
  - tilt trade-off curves with the optimum marked
  - p(t) vs surprisal bars with the entropy line
  - conditional-mean shift on a tail event
  - Lemma 2 tail bound min(1, 2^B e^{−x})
  - region map for a case split
  - log₂ n vs a straight line
  - t + ln t monotone curve
  - Lambert W
- Every figure has a legend (coloured line or swatch + label) inside the SVG and a caption saying what to notice.
- When the rail is crowded, figures shrink (`.rail.focus .railfig>svg{max-height:150px}`).
- Left-column figures (rectangle example, stacked bars, merge/move animations) are still allowed on setup slides.

**Navigation and presenting**
- Slide-jump panel: **G** / “Slides (G)” / click the counter, then click a slide, or type a number + Enter, Esc to close.
- Presenter mode (P): per-click verbatim script with `»…«` readings rendered as “Read:”, plus transition and footer bridges. Audience window synced by `postMessage` + `BroadcastChannel`. Presenter titles render the slide's math.
- Resizable presenter panel: a drag handle (`#pvdrag`) on the panel's left edge sets the CSS variable `--pvw` (used by both `#view` and `#pv`), refits the stage and fires `resize` so arrows redraw; double-click resets; the width persists in `localStorage` (wrapped in try/catch).
- Highlighter marks: `wrapPhrases()` wraps the first occurrence of each `HILITE` phrase in a text node (skipping math, SVG, chips, captions and titles) in `<mark class="hi">`; `updMarks()` (called from `render()`) wipes the mark in once its element is visible. `markS()` marks `SHILITE` phrases inside the escaped script HTML (outside tags) in `fmtS()`.
- Proof-path strip (`data-trail`) on main-proof slides.

**Small text**
- All small labels render math: pills, captions, “Where it comes from” rows, rail-card names, goals, nicknames. This is done through `MX()` (see below).

**Long decks / building a full version**
- Generate prerequisite slides from structured data (per line: eq, TeX, caption, sources, reading, steps, srcs, moves), then append the existing slides.
- When a result moves into the same deck, remap cited range keys (e.g. `96-102 → 101`) so provenance says “slide N”.
- Shift per-line keys (`"slide.line"` for readings and steps) and the script array when inserting slides or lines. A helper that inserts a line shifts every later `data-s`/`data-on` on that slide and inserts the script block at the same click.

## Color-coded term arrows between formulas (derivation flow)

Use this on every derivation slide, so the audience sees **which term of which earlier formula** each new term comes from, and **what was done to it**. A worked reference deck that uses all of it: https://pnmiracle.github.io/ece723-distributed-estimation/converse-slides.html (view source; its `<style>` and engine script are the current, tested version of this skill's engine).

### What the audience sees

- When a derivation line becomes current, each **tagged term** gets a coloured box, and a **highlighter connector** (wide translucent stroke + thin core + arrowhead, `mix-blend-mode:multiply`, so it never hides text) is drawn from the matching term of its source: an earlier line on the slide, or a card in the right rail for results from earlier slides.
- One **colour per tag letter**, the same colour in the source and the target, in the rail card and in the pill.
- Under the formula, a row of **pills** in the same colours: `● <what happened to this term> from (eq) above` / `from “<caption>” above` / `from (eq) at right`.
- `data-cancel` **strikes through** terms of the previous line that cancel (e.g. `+½ ln m − ½ ln m`).
- The left column **scrolls so the new formula sits near the top with its source lines still visible above it**; the long annotation is not scrolled to. The formula header stays sticky while the notes scroll.
- Key **F** / “Arrows” toggles the overlay.

### Markup

| Attribute / syntax | Where | Meaning |
|---|---|---|
| `\class{tX}{…}` in the TeX | any formula (line or rail card) | marks a term with tag letter X (A–Z). Nesting is allowed: `\class{tD}{4vq\,\class{tH}{H(T\mid R)}}` |
| `data-srcs="X:REF;;Y:REF/Z"` | `.ln` | where each tag comes from. `REF` = an equation number on this slide (`197`), a rail-card key (`96-102`), `^n` = the n-th visible line above (`^1` = previous line), or `-` = new term (box only, no arrow). `/Z` = the source term has a **different** letter Z. Without an entry the engine uses the nearest earlier line with the same letter, then a rail card with it. |
| `data-moves="X:text;;Y:text"` | `.ln` | the pill text: *what was done* to that term (“insert h_T ≤ d[…]”, “÷ d”, “s ≤ s₊”). Plain text; math in it is auto-rendered (see below). |
| `data-cancel="tX"` or `"k"` | `.ln` | strike through those groups in the previous line (`\class{k}{…}` marks cancelling pieces) |
| `data-from="key::role;; fact:text::role;; asm:…;; def:…;; above:…"` | `.ln` | “Where it comes from” rows + rail cards. **A rail card is an arrow source only if its key is listed here.** |
| `data-via` | `.ln` | short caption above the formula (also used in pills as “from “caption” above”) |
| `TAGN={eq:'nickname'}` | script | a short memorable name printed **under the equation number** (“Score identity”, “½ ln m cancels”, “Fourth floor”) |

### Authoring rules

1. **Tag every term that moves.** For each derivation line, tag each term that came from somewhere and give it a `data-srcs` entry. Starting points (definitions, assumptions, lemma statements) get `X:-` so they are boxed but have no arrow.
2. **Point at the term, not the line.** If the source term has another letter, use `REF/Z`. If it is several lines up, use its equation number, or `^n` for unnumbered lines.
3. **Cross-slide sources go through rail cards.** List the key in `data-from`; the card is built from the same TeX (tags included), so tag terms in the original line too.
4. **Pills say the logic, not the name:** “insert the bound from (202)”, “÷ md”, “take reciprocals (flips ≤)”, “Jensen: E² ≤ E(·²)”, “cross term = 0 by (157)”.
5. **Use 2–5 arrows per line.** Split a line that needs more into two lines.
6. **Colours:** keep a fixed palette `PAL` (16 letters below); avoid red/green-only distinctions; keep letters consistent along a chain (the same quantity keeps its letter).
7. **Never put `<` or `>` raw inside TeX in HTML**: use `\lt`, `\gt` (a raw `<e^{-x}` breaks the DOM).

### Math inside small text (pills, captions, rail cards, goals, nicknames)

Write small text in plain Unicode (`2^B`, `≤`, `ℓᵢ`, `r̄`, `(B+1)²`, `h(Θ)`, `d/(nm)`). The engine runs it through `MX()`, which escapes HTML and wraps math-looking runs in `\( … \)` as TeX (single-letter variables become italic, English words stay text, `(152)`-style references stay text). Call `MX(text)` wherever such text is inserted, and `typeset(el)` after inserting dynamic HTML (the pills are redrawn on scroll, so cache their HTML and re-typeset only when it changes).

### Engine pieces (copy them from the reference deck's source)

- CSS: `svg.flow` overlay (`mix-blend-mode:multiply`, `screen` in dark mode), `.hlw` wide translucent stroke, `.hlc` thin core, `.hlh` arrowhead, `.bx` term boxes, `.fx` strike-through, `.moves` pills, and one rule per letter `.ln.cur g.tX,.ln.src g.tX,.card.use g.tX{fill:…}` using the same `PAL` colours.
- JS:
  - `PAL` maps letters to colours: A #c1121f, B #0b4f8a, C #1a7f4b, D #b26a00, E #7b3fa0, F #0f7c86, G #c2185b, H #6d4c41, I #3949ab, J #827717, K #5e35b1, L #00838f, M #ef6c00, Q #455a64, S #ad1457, T #e65100.
  - `tagsIn(el)` collects `mjx-container g.tX` groups.
  - `kv()` parses `X:…;;Y:…`.
  - `drawFlows(anim)` draws the boxes, connectors, cancels and pills for the current line, resolving `data-srcs` as in the table above.
  - `scheduleFlows()` draws ~900 ms after a click, so MathJax and collapse transitions settle.
  - Listeners redraw on `.deriv`/`.rail` scroll, on resize and on `mjx-ready`.
  - `keepHdr()` nudges the scroll if the pills made the header taller.
  - `derivTarget(sl,c,d)` computes the scroll position that keeps the new formula near the top with its sources above.
  - `MX(text)` and `typeset(el)` handle math in small text.
- Hook: call `scheduleFlows()` at the end of `render()`. In `render()`, after ~380 ms, do `d.scrollTo({top:derivTarget(sl,c,d),behavior:'smooth'})`. Dispatch `mjx-ready` from `MathJax.startup.promise`.

### Verifying the arrows (headless)

For every step, for every tag of the current line: resolve `data-srcs` exactly as the engine does and assert the source element exists **and contains the source tag** (`NO-SRC` / `NO-TAG` are bugs). Also list lines with no arrows at all: only definitions and assumptions should remain. Check that the new formula header is fully visible and its sources are visible above it (far sources are acceptable only when they cannot fit together).

## Pitfalls (learned the hard way)

- **Allowed CDNs and math rendering:**
  - Artifact CSP: scripts only from allowed CDNs.
  - Use MathJax 3 SVG from `cdn.jsdelivr.net/npm/mathjax@3.2.2/es5/tex-svg-full.js`. KaTeX's CSS and fonts from cdnjs are blocked as stylesheets.
  - Configure `displayAlign:'left'`.
- **Order of scripts:** declare `SCRIPT/EQS` before the engine script runs; the engine builds rails and footers at load.
- **Transitions:** `[data-s]` sets `transition:opacity`, which overrides the transform transition of `.grow`. The template's higher-specificity rule `.grow[data-s]` fixes it. Use `transform-box:fill-box` for SVG scaling.
- **Annotations in hidden boxes:** collapse them with `max-height`, not `display:none`, so MathJax typesets them.
- **Building the HTML with Python:** use raw strings for TeX (`\(` warnings, `\x` escape errors).
- **Second window:** the artifact viewer blocks `window.open`. The page shows a message; present from the downloaded file.
- **Script length:** keep `SCRIPT[i].s.length === max+1`, otherwise script blocks drift from the clicks. `data-only` values count toward `max` too.
- **Audience keys:** the audience window must send each key once (to its opener, with BroadcastChannel only as a fallback). Sending on both channels made every audience key advance two steps.
- **Highlight boxes on figure images:** put the image in a `position:relative` wrapper and place `.hl` boxes with percentage `left/top/width/height` plus `data-only`, so they scale with the image.
- **Per-click elements inside SVG figures:** `data-only` only toggles `.on`; add `svg [data-only]{opacity:0}svg [data-only].on{opacity:1}` or they stay visible at every click.
- **Math inside captions and annotations:** every symbol in `data-via`, `data-why`, `data-how`, the meaning half of `data-sym`, `.say`, `.note` and table cells must be wrapped in `\(…\)` (or go through `MX()`). Plain `θ_t` or `‖v−θ‖` shows up as raw text next to typeset formulas. Audit the built HTML for `_`, `^` or `\` outside math delimiters before publishing.
- **Arrows drawn before the layout settles** land in the wrong place (scrolling, expanding annotations, typeset pills). After the first draw, poll the current line's and its sources' positions for ~2 s and redraw (without animation) when they move.
- **Rail next to a large figure:** put the “Equations used” cards (`.card[data-k]`) in the same right column under the figure; `render()` highlights any `.card[data-k]` on the slide, and they work as arrow sources.
- **Explaining a table of formulas:** reveal one row per click and show that row’s meaning / why / example in a fixed box under the table (stacked `data-only` panels).
- **Figure audit:** after building, screenshot every slide at its last click with real MathJax (in a browser with internet). Look for labels crossing shapes, shapes clipped by the viewBox, and figures whose point is unclear without the speaker (add a ghost of the input, e.g. −g dashed behind the LMO output).
- **Raw `<` or `>` in TeX inside HTML** starts a tag and breaks the rest of the slide: write `\lt` / `\gt`.
- **Arrows from the wrong place:** without an explicit `data-srcs`, the nearest earlier term with the same letter wins, which is often not the real source. Give explicit sources, and only let listed inputs (`data-from`) act as rail-card sources; otherwise arrows come from collapsed cards off-screen.
- **MathJax SVG is itself an `<svg>`:** style figures with `.railfig>svg`, not `.railfig svg`, or inline math in captions becomes centred blocks.
- **Python `\t` in TeX strings** (`\tfrac` → TAB + `frac`): always use raw strings.
- **Stale timers:** every delayed scroll or redraw must check a click token, or a previous click's pass overrides the current one.
- **Headless tests without internet:** stub MathJax with a tiny renderer that turns `\class{tX}{…}` into `<g class="tX">`, skips `<script>` text, and tolerates empty `\(\)`.

## Template (tested): copy, then replace the two example slides, `EQS`, `TRAIL` and `SCRIPT`

```html
<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Deck Title</title>
<link href="https://fonts.googleapis.com/css2?family=Literata:opsz,wght@7..72,400;7..72,500;7..72,600&display=swap" rel="stylesheet">
<style>

:root{color-scheme:light dark;
--bg:light-dark(#ffffff,#0f1217);--ink:light-dark(#10131a,#e7e9ee);--mut:light-dark(#5a6170,#9ba3b3);
--rule:light-dark(#dde2ea,#2a313c);--acc:light-dark(#c1121f,#ff6b6b);--pr:light-dark(#0b4f8a,#79b6ff);
--acct:light-dark(#c1121f12,#ff6b6b1f);--prt:light-dark(#0b4f8a10,#79b6ff1a);--card:light-dark(#fbfcfd,#151a21)}
:root[data-theme=light]{color-scheme:light}:root[data-theme=dark]{color-scheme:dark}
*{box-sizing:border-box;min-width:0}
html,body{height:100%}
body{margin:0;background:var(--bg);color:var(--ink);font:21px/1.45 Literata,Georgia,serif;overflow:hidden}
#view{position:fixed;inset:0 0 52px 0;overflow:hidden}
#stage{position:absolute;left:0;top:0;width:1280px;height:720px;transform-origin:0 0;cursor:pointer}
.slide{position:absolute;inset:0;padding:30px 44px 22px;display:none;flex-direction:column}
.slide.act{display:flex}
.hd{display:flex;align-items:baseline;gap:18px;border-bottom:1px solid var(--rule);padding-bottom:10px}
.sec{font-size:16px;font-weight:600;color:var(--pr);white-space:nowrap}
.E .sec{color:var(--acc)}
h1{font-size:50px;line-height:1.05;margin:0;font-weight:600;text-wrap:balance}
h2{font-size:32px;line-height:1.1;margin:0;font-weight:600;text-wrap:balance}
.trail{display:flex;gap:6px;align-items:center;margin:10px 0 2px;font-size:15px;color:var(--mut);flex-wrap:wrap}
.trail span{padding:2px 9px;border:1px solid var(--rule);border-radius:20px;white-space:nowrap}
.trail span.done{color:var(--ink);border-color:var(--mut)}
.trail span.here{color:#fff;background:var(--acc);border-color:var(--acc)}
.trail i{font-style:normal}
.body{flex:1;display:grid;grid-template-columns:minmax(0,1fr) 318px;gap:24px;min-height:0;margin-top:12px}
.body.full{grid-template-columns:minmax(0,1fr)}
.deriv{overflow-y:auto;padding-right:6px;scrollbar-width:thin}
.ln{position:relative;padding:3px 78px 5px 14px;border-radius:8px;margin:2px 0;transition:background .25s}
.ln .via{font-size:15px;color:var(--mut);display:flex;gap:6px;align-items:center;flex-wrap:wrap}
.ln .via b{font-weight:500;color:var(--mut)}
.ln .tag{position:absolute;right:10px;top:50%;transform:translateY(-30%);font-size:18px;color:var(--pr);font-weight:600;white-space:nowrap}
.ln.cur{background:var(--acct)}
.ln.cur .tag{color:var(--acc)}
.ln.box{border:1.5px solid var(--acc)}
.chip{font-size:14px;padding:0 7px;border-radius:12px;background:var(--prt);color:var(--pr);font-weight:600;white-space:nowrap}
.ln.cur .chip{background:var(--acc);color:#fff}
.note{font-size:18px;color:var(--mut);padding:4px 14px}
.note strong{color:var(--ink);font-weight:600}
.say{font-size:20px;padding:8px 14px;margin:6px 0;border-radius:8px;background:var(--prt)}
.E .say{background:var(--acct)}
.rail{border-left:1px solid var(--rule);padding-left:16px;overflow-y:auto;scrollbar-width:thin}
.rail .rh{font-size:14px;color:var(--mut);margin-bottom:8px}
.card{border:1px solid var(--rule);background:var(--card);border-radius:8px;padding:6px 10px 7px;margin-bottom:8px;opacity:.38;transition:all .25s;font-size:15px}
.card.seen{opacity:1}
.card.use{opacity:1;border-color:var(--acc);box-shadow:0 0 0 2px var(--acct);background:var(--acct)}
.card .no{color:var(--pr);font-weight:600}
.card.use .no{color:var(--acc)}
.card .src{float:right;color:var(--mut);font-size:13px}
.card .ct{margin-top:3px;font-size:16px;overflow-x:auto;overflow-y:hidden}
.ann{max-height:0;opacity:0;overflow:hidden;transition:max-height .35s,opacity .3s,margin .3s;border-left:2px solid var(--acc);padding-left:12px;margin-left:4px}
.ln.cur .ann,body.allann .ann{max-height:420px;opacity:1;margin:4px 0 6px 4px}
body.allann .ln:not(.cur) .ann{border-left-color:var(--rule)}
.ann .how{font-size:15.5px;line-height:1.4;margin:0 0 4px}
.ann .how b,.ann .sh{font-weight:600;color:var(--acc);font-size:13px}
.ann .sy{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:2px 18px;font-size:15px;line-height:1.35}
.ann .sy div{display:flex;gap:8px;align-items:baseline}
.ann .sy .t{flex:none;color:var(--pr);min-width:44px}
.ann .sy .d{color:var(--mut)}
.row .ann .sy{grid-template-columns:minmax(0,1fr)}
.tb{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:20px;margin-top:4px}
.tcol{border:1px solid var(--rule);border-radius:10px;padding:10px 14px;background:var(--card)}
.tcol.new{border-color:var(--acc)}
.th{font-size:16px;font-weight:600;color:var(--pr);margin-bottom:6px}.tcol.new .th{color:var(--acc)}
.ti{font-size:16.5px;line-height:1.4;margin:5px 0}.ti .chip{margin-right:4px}
.tcol.new .chip{background:var(--acct);color:var(--acc)}
.mini{border-collapse:collapse;margin:6px 0;font-size:16px}.mini td,.mini th{border:1px solid var(--rule);padding:2px 12px;text-align:center}.mini th{font-weight:500;color:var(--mut)}
.badge{font-size:12px;font-weight:600;padding:1px 6px;border-radius:10px;margin-left:4px;white-space:nowrap}
.badge.old{background:var(--prt);color:var(--pr)}.badge.nw{background:var(--acct);color:var(--acc)}

/* --- figures & motion --- */
.fig2 text{font:14px Literata,serif;fill:var(--mut)}
.fig2 .lbl{font-size:15px;fill:var(--ink)}
.draw{stroke-dasharray:1000;stroke-dashoffset:1000;transition:stroke-dashoffset 1.3s ease-out}
.draw.on{stroke-dashoffset:0}
.grow{transform-box:fill-box;transform-origin:0% 100%;transition:transform .8s cubic-bezier(.2,.7,.2,1),opacity .3s}
.grow.hid{transform:scale(0)}
.growx{transform-box:fill-box;transform-origin:0% 50%;transition:transform .8s cubic-bezier(.2,.7,.2,1),opacity .3s}
.growx.hid{transform:scaleX(0)}
.mv{transition:transform .9s cubic-bezier(.3,.7,.2,1),fill .4s}
.mv.on{transform:translate(var(--tx),var(--ty))}
.fade{transition:opacity .5s}.fade.on{opacity:0}
.pts circle{transition:fill .5s,opacity .5s;fill:var(--mut);opacity:.45}
.pts.on circle.in{fill:var(--acc);opacity:1}
.dot circle{fill:var(--card);stroke:var(--mut);stroke-width:1.5;transition:fill .5s,stroke .5s}
.dot text{font-size:13px;fill:var(--ink)}
.dot.sh.on circle{fill:var(--acct);stroke:var(--acc);stroke-width:2.5}
.dot.pv.on circle{fill:var(--prt);stroke:var(--pr);stroke-width:2.5}
.slide.act .bit{animation:pop .45s var(--d) both}
.slide.act .flash{animation:flash .9s var(--d) both}
@keyframes pop{from{opacity:0;transform:translateY(-8px)}to{opacity:1;transform:none}}
@keyframes flash{0%{fill:transparent}40%{fill:var(--acct)}100%{fill:transparent}}
.railfig{border:1px solid var(--rule);border-radius:8px;padding:8px 10px;margin-bottom:12px;background:var(--card);font-size:14px}
.railfig .cap{font-size:13.5px;color:var(--mut);margin-top:4px;line-height:1.35}
.hb{display:flex;height:30px;border-radius:5px;overflow:hidden;font-size:12.5px;color:#fff;font-weight:600}
.hb>div{display:flex;align-items:center;justify-content:center;white-space:nowrap;overflow:hidden;transition:flex-basis .9s cubic-bezier(.3,.7,.2,1),opacity .4s}
.splitI.on{flex-basis:78%!important}
.cells{display:grid;grid-template-columns:repeat(10,1fr);gap:3px;margin:6px 0}
.cells i{height:24px;border-radius:3px;background:var(--rule);transition:background .4s}
.cells.on i.l{background:var(--mut)}.cells.on i.s{background:var(--acc)}
.bars .tr i{width:0!important;transition:width 1s cubic-bezier(.3,.7,.2,1)}
.bars:not(.hid) .tr i{width:var(--w)!important}
@media(prefers-reduced-motion:reduce){*{animation:none!important}}

/* --- presenter mode --- */
#pv{display:none}
body.presenter #view{right:var(--pvw,38%)}
body.presenter #pv{display:flex;flex-direction:column;position:fixed;top:0;right:0;bottom:52px;width:var(--pvw,38%);border-left:1px solid var(--rule);background:var(--card);z-index:5}
#pvdrag{position:absolute;left:-5px;top:0;bottom:0;width:10px;cursor:col-resize;z-index:7;display:flex;align-items:center;justify-content:center}
#pvdrag::after{content:"";width:4px;height:56px;border-radius:3px;background:var(--rule);transition:background .2s}
#pvdrag:hover::after,body.pvdragging #pvdrag::after{background:var(--acc)}
body.pvdragging{cursor:col-resize;user-select:none}
body.pvdragging #view{pointer-events:none}
.ann .why b{color:var(--pr)}
svg [data-only]{opacity:0;transition:opacity .35s}svg [data-only].on{opacity:1}
:root{--hlc:light-dark(#ffe17a,#6b5200)}
mark.hi{color:inherit;background:linear-gradient(transparent 50%,var(--hlc) 50%) no-repeat 0 0/0% 100%;transition:background-size .7s ease-out .2s;padding:0 1px;border-radius:2px}
mark.hi.on{background-size:100% 100%}
#scr mark{color:inherit;background:var(--hlc);border-radius:3px;padding:0 2px}
#scr .st:not(.now) mark{background:color-mix(in srgb,var(--hlc) 55%,transparent)}
@media(prefers-reduced-motion:reduce){mark.hi{transition:none}}
#pvh{padding:12px 18px 10px;border-bottom:1px solid var(--rule);font-size:15px;color:var(--mut)}
#pvh b{display:block;color:var(--ink);font-size:18px;font-weight:600;margin-top:2px}
#scr{flex:1;overflow-y:auto;padding:10px 14px 40vh;scroll-behavior:smooth}
#scr .st{padding:9px 12px;border-radius:8px;margin:5px 0;font-size:17px;line-height:1.5;opacity:.5;transition:opacity .2s,background .2s}
#scr .st .kk{display:block;font-size:12.5px;font-weight:600;color:var(--mut);margin-bottom:2px}
#scr .st.now{opacity:1;background:var(--acct);box-shadow:inset 3px 0 0 var(--acc)}
#scr .st.now .kk{color:var(--acc)}
#scr .st.done{opacity:.72}
.read{display:block;margin:6px 0;padding:4px 10px;border-left:3px solid var(--pr);background:var(--prt);color:var(--pr);font-style:italic;border-radius:0 6px 6px 0}
.read::before{content:"Read: ";font-style:normal;font-weight:600}
#scr .tr{margin:12px 0 0;padding:9px 12px;border:1.5px dashed var(--acc);border-radius:8px;font-size:16.5px}
#scr .tr::before{content:"Transition → next slide";display:block;font-size:12.5px;font-weight:600;color:var(--acc)}
#scr .eqs{font-size:13.5px;color:var(--mut);margin:2px 12px 8px}
#pvmsg{font-size:13.5px;color:var(--acc);padding:0 16px}
body.audience #hud,body.audience #pv,body.audience #notes,body.audience #toc{display:none!important}
#toc{display:none;position:fixed;left:12px;bottom:60px;width:min(480px,92vw);max-height:72vh;overflow:auto;background:var(--card);border:1px solid var(--rule);border-radius:10px;padding:8px;z-index:9;box-shadow:0 10px 30px #0003;font-size:15px}
#toc.show{display:block}
#toc button{display:block;width:100%;text-align:left;font:inherit;background:none;border:0;color:var(--ink);cursor:pointer;border-radius:6px;padding:3px 8px}
#toc button:hover{background:var(--prt)}
#toc .tch{font-weight:600;color:var(--pr);margin-top:4px;display:flex;gap:8px;align-items:center}
#toc .tch .tk{font-size:12px;min-width:20px;height:20px;border:1px solid var(--rule);border-radius:4px;display:inline-flex;align-items:center;justify-content:center;color:var(--mut);font-weight:500}
#toc .tsl{padding-left:36px;color:var(--mut);font-size:14px}
#toc .tch.now{color:var(--acc)}#toc .tsl.now{color:var(--acc);font-weight:600;background:var(--acct)}
#prog{cursor:pointer}#prog i{cursor:pointer}#prog i.cs{margin-left:3px}
[data-jump]{cursor:pointer}[data-jump]:hover{outline:2px solid var(--pr);outline-offset:2px}
[data-only]{transition:opacity .3s}
.imgw{position:relative;line-height:0}.imgw img{width:100%;height:auto;display:block}
.hl{position:absolute;border:3px solid var(--acc);border-radius:6px;background:var(--acct);opacity:0;transition:opacity .35s;pointer-events:none}.hl.on{opacity:1}
body.audience #view{inset:0}
.bridge{display:flex;justify-content:space-between;gap:16px;font-size:14px;color:var(--mut);border-top:1px solid var(--rule);padding-top:6px;margin-top:8px}
.bridge span{white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.bridge b{font-weight:600;color:var(--pr)}.E .bridge b{color:var(--acc)}
.hid{visibility:hidden;opacity:0}
[data-s]{transition:opacity .3s}
.grow[data-s],.growx[data-s],.hb>div.growx{transition:transform .8s cubic-bezier(.2,.7,.2,1),opacity .3s}
.hb>div.splitI,.hb>div.splitH{transition:flex-basis .9s cubic-bezier(.3,.7,.2,1)}
.k{color:var(--acc);fill:var(--acc)}.p{color:var(--pr);fill:var(--pr)}
mjx-container[display="true"]{margin:2px 0 !important}
mjx-container{color:inherit}
.row{display:flex;gap:22px;align-items:flex-start}
.row>.grow{flex:1}
svg.pic text{font:15px Literata,serif;fill:var(--mut)}
.chain{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:18px;margin-top:26px}
.blk{border:1px solid var(--rule);border-radius:10px;padding:14px 16px;background:var(--card)}
.blk .no{font-size:15px;color:var(--pr);font-weight:600}
.blk.e .no{color:var(--acc)}
.blk h3{margin:2px 0 6px;font-size:22px;font-weight:600}
.blk p{margin:0;font-size:17px;color:var(--mut)}
.arrow{font-size:28px;color:var(--mut);text-align:center}
.grid6{border-collapse:collapse;font-size:18px;margin:6px 0 4px}
.grid6 td,.grid6 th{width:56px;height:40px;text-align:center;border:1px solid var(--rule)}
.grid6 th{font-weight:500;color:var(--mut)}
.grid6 td.on{background:var(--acct);color:var(--acc);font-weight:600}
.grid6 td.pv.on{background:var(--prt);color:var(--pr)}
.grid6 th.on{color:var(--acc)}
.bars{margin:8px 14px}
.bar{display:grid;grid-template-columns:200px minmax(0,1fr) 60px;align-items:center;gap:12px;font-size:17px;margin:5px 0}
.bar .tr{height:20px;background:var(--rule);border-radius:4px;overflow:hidden}
.bar .tr i{display:block;height:100%;background:var(--pr)}
.bar.on .tr i{background:var(--acc)}.bar.on{font-weight:600;color:var(--acc)}
.terms{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:12px;margin:10px 0}
.term{border:1px solid var(--rule);border-radius:8px;padding:8px 10px;font-size:16px;background:var(--card)}
.term .chip{float:right}
.term b{display:block;font-weight:600;margin:4px 0 2px}
.term span.m{color:var(--mut)}
#hud{position:fixed;left:0;right:0;bottom:0;height:52px;display:flex;align-items:center;gap:10px;padding:0 12px;border-top:1px solid var(--rule);font-size:15px;background:var(--bg)}
#hud button{font:inherit;min-width:44px;height:40px;padding:0 12px;border:1px solid var(--rule);border-radius:8px;background:var(--card);color:var(--ink);cursor:pointer}
#hud button:focus-visible{outline:2px solid var(--acc);outline-offset:2px}
#prog{flex:1;height:6px;background:var(--rule);border-radius:3px;overflow:hidden;display:flex}
#prog i{display:block;height:100%}
#clock{font-variant-numeric:tabular-nums;white-space:nowrap}
#clock.late{color:var(--acc)}
#ctr{white-space:nowrap;color:var(--mut)}
#notes{position:fixed;left:0;right:0;bottom:52px;max-height:32vh;overflow:auto;padding:12px 18px;background:var(--card);border-top:1px solid var(--rule);font-size:17px;display:none}
#notes.show{display:block}
aside.notes{display:none}
@media(max-width:600px){#hud .opt{display:none}}
@media(prefers-reduced-motion:reduce){*{transition:none!important}}
</style></head><body>
<div id="view"><div id="stage">

<section class="slide" id="partA" data-chap="Part A" data-plan="60">
  <div class="hd"><span class="sec">Part A · 1 / 2</span><h2>Example derivation</h2></div>
  <div class="body" data-rail="1">
    <div class="railfig"><div class="hb"><div class="growx" data-s="1" style="flex:0 0 40%;background:var(--acc)">part 1</div><div class="growx" data-s="2" style="flex:0 0 60%;background:var(--pr)">part 2</div></div><div class="cap">Bar grows with each click.</div></div>
    <div class="deriv">
      <div class="ln" data-s="1" data-eq="2" data-uses="1" data-via="Start from (1)" data-how="Square both sides." data-sym="x::a real number;; y::its square">\[ y=x^2 \]</div>
      <div class="ln box" data-s="2" data-eq="3" data-via="Differentiate" data-how="Power rule.">\[ y'=2x \]</div>
      <svg class="fig2" viewBox="0 0 300 120" width="300" height="120"><path class="draw" data-on="1" pathLength="1000" d="M10 110 Q150 -90 290 110" fill="none" stroke="var(--acc)" stroke-width="3"/><g class="mv" data-on="2" style="--tx:120px;--ty:0px"><circle cx="30" cy="60" r="8" fill="var(--pr)"/></g></svg>
    </div>
  </div>
  <aside class="notes">Short cue.</aside>
</section>

<section class="slide E" id="partB" data-chap="Part B" data-plan="60" data-trail="3">
  <div class="hd"><span class="sec">Part B</span><h2>Second slide</h2></div>
  <div class="body full"><div class="deriv">
    <div class="say" data-s="1">One idea per click.</div>
  </div></div>
</section>

</div></div>
<div id="notes"></div>
<nav id="toc" aria-label="Sections"></nav>
<aside id="pv" aria-label="Presenter script"><div id="pvh"></div><div id="scr"></div><div id="pvmsg"></div></aside>
<div id="hud">
  <button id="bp" aria-label="Previous step">←</button><button id="bn" aria-label="Next step">→</button>
  <span id="ctr"></span><div id="prog"></div>
  <button id="bg" aria-label="Jump to a section">Sections (G)</button>
  <button id="bpv" aria-label="Toggle presenter mode">Presenter (P)</button>
  <button id="baw" class="opt" aria-label="Open audience window">Audience window</button>
  <button id="ba" class="opt" aria-label="Show all annotations">Labels</button>
  <button id="bt" class="opt" aria-label="Toggle speaker notes">Notes</button>
</div>
<script>
const R0=String.raw;
window.EQS={'1':['Definition','A',R0`x\in\mathbb R`]};
window.EQ_OLD=['1'];
window.TRAIL=[['2','square'],['3','derivative']];
window.SCRIPT=[
 {s:["Intro sentence.","First click. »y equals x squared.«","Second click. »y prime equals two x.«"],n:"Now the second slide.",b:["","Second slide"]},
 {s:["Second slide intro.","One idea."],n:"",b:["Example derivation",""]}
];
</script>
<script>
{
const R=String.raw;
const SC=window.SCRIPT||[];
const EQ=window.EQS||{};
const esc=x=>x.replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;');
const LBL=window.EQLABEL||{};const lab=k=>LBL[k]||'('+k.replace('-','–')+')';
const OLD=new Set(window.EQ_OLD||[]),STATED=new Set(window.EQ_STATED||[]),NEWK=new Set(window.EQ_NEW||[]);
const TRAIL=window.TRAIL||[];
const slides=[...document.querySelectorAll('.slide')];
slides.forEach(x=>{const h=x.querySelector('h1,h2');if(h)h.dataset.tex=h.textContent});
const TITLES=slides.map(x=>{const h=x.querySelector('h1,h2');return h?h.innerHTML.replace(/<br\s*\/?>/gi,' ').replace(/<[^>]+>/g,'').replace(/\s+/g,' ').trim():''});
const stage=document.getElementById('stage'),view=document.getElementById('view');

/* build lines, rails, trails */
for(const sl of slides){
  for(const ln of sl.querySelectorAll('.ln')){
    const uses=(ln.dataset.uses||'').split(',').filter(Boolean);
    const via=document.createElement('div');via.className='via';
    via.innerHTML='<b>↓</b>'+(ln.dataset.via?'<span></span>':'')+uses.map(u=>`<span class="chip" data-k="${u}">${lab(u)}</span>`).join('');
    if(ln.dataset.via) via.querySelector('span').textContent=ln.dataset.via;
    ln.prepend(via);
    if(ln.dataset.how||ln.dataset.sym||ln.dataset.why){
      const a=document.createElement('div');a.className='ann';
      let h='';
      if(ln.dataset.why)h+=`<p class="how why"><b>Why it matters · </b>${esc(ln.dataset.why)}</p>`;
      if(ln.dataset.how)h+=`<p class="how"><b>How it comes · </b>${esc(ln.dataset.how)}</p>`;
      const sy=(ln.dataset.sym||'').split(';;').map(x=>x.trim()).filter(Boolean);
      if(sy.length)h+='<div class="sh">Symbols</div><div class="sy">'+sy.map(x=>{const [t,d]=x.split('::');return `<div><span class="t">\\(${esc(t.trim())}\\)</span><span class="d">${esc((d||'').trim())}</span></div>`}).join('')+'</div>';
      a.innerHTML=h;ln.append(a);
    }
    if(ln.dataset.eq){const t=document.createElement('span');t.className='tag';t.textContent=lab(ln.dataset.eq);ln.append(t)}
  }
  const body=sl.querySelector('.body[data-rail]');
  if(body){
    const rail=document.createElement('aside');rail.className='rail';
    rail.innerHTML='<div class="rh">Equations used</div>'+body.dataset.rail.split(',').map(k=>{const e=EQ[k]||[k,'',''];return `<div class="card" data-k="${k}"><span class="src">${e[1]}</span><span class="no">${lab(k)}</span> ${e[0]}${OLD.has(k)?'<span class="badge old">last class ✓</span>':STATED.has(k)?'<span class="badge old">stated last class</span>':NEWK.has(k)?'<span class="badge nw">new</span>':''}<div class="ct">\\(${e[2]}\\)</div></div>`}).join('');
    body.append(rail);
    const rf=body.querySelector('.railfig');if(rf)rail.insertBefore(rf,rail.firstChild);
  }
  if(sl.dataset.trail){
    const here=sl.dataset.trail.split(',');const last=TRAIL.findIndex(x=>x[0]===here[here.length-1]);
    const tr=document.createElement('div');tr.className='trail';
    tr.innerHTML=TRAIL.map((x,i)=>`<span class="${here.includes(x[0])?'here':i<last?'done':''}">${lab(x[0])} ${x[1]}</span>`).join('<i>→</i>');
    sl.querySelector('.hd').after(tr);
  }
  {const i=slides.indexOf(sl),b=SC[i]&&SC[i].b;if(b&&(b[0]||b[1])){const d=document.createElement('div');d.className='bridge';d.innerHTML=`<span>${b[0]?'← from <b>'+esc(b[0])+'</b>':''}</span><span>${b[1]?'next → <b>'+esc(b[1])+'</b>':''}</span>`;sl.append(d)}}
  sl.max=Math.max(0,...[...sl.querySelectorAll('[data-s],[data-on]')].map(e=>+(e.dataset.s||e.dataset.on)),...[...sl.querySelectorAll('[data-only]')].flatMap(e=>e.dataset.only.split(',').map(Number)));
}

/* progress bar segments */
const total=slides.reduce((a,s)=>a+ +s.dataset.plan,0);
let cum=0;const ends=slides.map(s=>cum+=+s.dataset.plan);
const prog=document.getElementById('prog');
prog.innerHTML=slides.map((s,i)=>`<i style="width:${s.dataset.plan/total*100}%;background:${s.classList.contains('E')?'var(--acc)':'var(--pr)'};opacity:.25"></i>`).join('');

let cur=0,step=0;
const AUD=location.hash==='#audience';if(AUD)document.body.classList.add('audience');
let bc=null;try{bc=new BroadcastChannel('deck:'+document.title)}catch(e){}
let aud=null,remote=false,hasPresenter=false;

function render(){
  slides.forEach((s,i)=>s.classList.toggle('act',i===cur));
  const sl=slides[cur];
  const used=new Set(),seen=new Set();
  for(const e of sl.querySelectorAll('[data-s]')){
    const s=+e.dataset.s;e.classList.toggle('hid',step<s);e.classList.toggle('cur',s===step&&step>0);
  }
  for(const ln of sl.querySelectorAll('.ln:not([data-s])'))ln.classList.toggle('cur',step===0);
  for(const e of sl.querySelectorAll('[data-on]'))e.classList.toggle('on',step>=+e.dataset.on);
  for(const e of sl.querySelectorAll('[data-only]'))e.classList.toggle('on',e.dataset.only.split(',').map(Number).includes(step));
  for(const ln of sl.querySelectorAll('.ln')){
    const s=+(ln.dataset.s||0);const u=(ln.dataset.uses||'').split(',').filter(Boolean);
    if(s<=step)u.forEach(k=>seen.add(k));
    if(s===step)u.forEach(k=>used.add(k));
  }
  for(const c of sl.querySelectorAll('.card')){
    const k=c.dataset.k;const onSlide=[...sl.querySelectorAll('.ln')].some(l=>(l.dataset.uses||'').split(',').includes(k));
    c.classList.toggle('use',used.has(k));c.classList.toggle('seen',seen.has(k)||!onSlide);
  }
  const c=sl.querySelector('.ln.cur');
  setTimeout(()=>{if(c){const d=c.closest('.deriv');if(d){const top=c.offsetTop-d.offsetTop;if(top+c.offsetHeight>d.scrollTop+d.clientHeight||top<d.scrollTop)d.scrollTo({top:Math.max(0,top-d.clientHeight+c.offsetHeight+16),behavior:'smooth'})}}
  else{const d=sl.querySelector('.deriv');if(d&&step===0)d.scrollTop=0}},380);
  document.getElementById('ctr').textContent=`${CH.length>1?CH[chapOf(cur)].t+' · ':''}${cur+1}/${slides.length} · step ${step}/${sl.max}`;
  markToc();
  updMarks();
  [...prog.children].forEach((b,i)=>b.style.opacity=i<cur?.9:i===cur?.6:.2);
  const n=sl.querySelector('aside.notes');document.getElementById('notes').textContent=n?n.textContent:'';
  if(!AUD){try{history.replaceState(null,'','#s'+cur)}catch(e){}}
  pres();
  if(!remote)send({t:'deck',cur,step});
  remote=false;
}
function send(m){if(AUD){try{if(window.opener&&!window.opener.closed){window.opener.postMessage(m,'*');return}}catch(e){}try{bc&&bc.postMessage(m)}catch(e){}return}try{bc&&bc.postMessage(m)}catch(e){}try{if(aud&&!aud.closed)aud.postMessage(m,'*')}catch(e){}try{if(AUD&&window.opener)window.opener.postMessage(m,'*')}catch(e){}}
function fmtS(t){return markS(esc(t).replace(/»(.*?)«/g,'<span class="read">$1</span>'),cur)}
let pvBuilt=-1;
function pres(){
  if(!document.body.classList.contains('presenter'))return;
  const d=SC[cur]||{s:[],n:''};const sl=slides[cur];
  document.getElementById('pvh').innerHTML=`${CH.length>1?esc(CH[chapOf(cur)].t)+' · ':''}Slide ${cur+1} / ${slides.length} · click ${step} of ${sl.max}<b>${esc(sl.querySelector('h1,h2').dataset.tex||sl.querySelector('h1,h2').textContent)}</b>`;
  try{if(window.MathJax&&MathJax.typesetPromise)MathJax.typesetPromise([document.getElementById('pvh')])}catch(e){}
  const scr=document.getElementById('scr');
  if(pvBuilt!==cur){
    scr.innerHTML=d.s.map((t,i)=>{const eqs=[...sl.querySelectorAll('.ln')].filter(l=>+(l.dataset.s||0)===i&&l.dataset.eq).map(l=>'('+l.dataset.eq+')');return `<div class="st" data-i="${i}"><span class="kk">${i===0?'On entering the slide':'Click '+i}${eqs.length?' · shows '+eqs.join(' '):''}</span>${fmtS(t)}</div>`}).join('')+(d.n?`<div class="tr">${fmtS(d.n)}</div>`:'');
    pvBuilt=cur;scr.scrollTop=0;
  }
  scr.querySelectorAll('.st').forEach(e=>{const i=+e.dataset.i;e.classList.toggle('now',i===step);e.classList.toggle('done',i<step)});
  const now=scr.querySelector('.st.now');if(now)now.scrollIntoView({block:'center',behavior:'smooth'});
  else if(step>=d.s.length){const tr=scr.querySelector('.tr');tr&&tr.scrollIntoView({block:'center'})}
}
function onMsg(m){if(!m||typeof m!=='object')return;
  if(m.t==='deck'&&AUD){remote=true;cur=Math.min(m.cur,slides.length-1);step=m.step;render()}
  else if(m.t==='nav'&&!AUD){m.d>0?next():prev()}
  else if(m.t==='hello'&&!AUD){send({t:'deck',cur,step})}
  else if(m.t==='go'&&!AUD){cur=Math.max(0,Math.min(+m.cur,slides.length-1));step=Math.min(+m.step||0,slides[cur].max);render()}}
if(bc)bc.onmessage=e=>onMsg(e.data);
addEventListener('message',e=>onMsg(e.data));
function next(){if(AUD&&hasPresenter){send({t:'nav',d:1});return}if(step<slides[cur].max)step++;else if(cur<slides.length-1){cur++;step=0}render()}
function prev(){if(AUD&&hasPresenter){send({t:'nav',d:-1});return}if(step>0)step--;else if(cur>0){cur--;step=slides[cur].max}render()}

function fit(){const W=view.clientWidth,H=view.clientHeight;const s=Math.min(W/1280,H/720);
  stage.style.transform=`translate(${(W-1280*s)/2}px,${(H-720*s)/2}px) scale(${s})`}
addEventListener('resize',fit);fit();

stage.addEventListener('click',e=>{if(e.target.closest('.deriv')&&getSelection().toString())return;next()});
stage.addEventListener('contextmenu',e=>{e.preventDefault();prev()});
document.getElementById('bn').onclick=next;document.getElementById('bp').onclick=prev;
document.getElementById('bpv').onclick=()=>{document.body.classList.toggle('presenter');pvBuilt=-1;fit();pres()};
document.getElementById('baw').onclick=()=>{
  const msg=document.getElementById('pvmsg');
  try{aud=window.open(location.href.split('#')[0]+'#audience','deck-audience');}catch(e){aud=null}
  if(!aud){msg.textContent='This viewer blocked a second window. Download the HTML file and open it in Chrome, then click Audience window again.';}
  else{msg.textContent='Audience window opened: drag it to the projector and press F11 for full screen. Keep clicking here.';setTimeout(()=>send({t:'deck',cur,step}),600)}
  document.body.classList.add('presenter');pvBuilt=-1;fit();pres();
};document.getElementById('ba').onclick=()=>document.body.classList.toggle('allann');
document.getElementById('bt').onclick=()=>document.getElementById('notes').classList.toggle('show');
addEventListener('keydown',e=>{
  if(['ArrowRight',' ','PageDown','Enter','ArrowDown'].includes(e.key)){e.preventDefault();next()}
  else if(['ArrowLeft','PageUp','Backspace','ArrowUp'].includes(e.key)){e.preventDefault();prev()}
  else if(e.key==='n'||e.key==='N')document.getElementById('notes').classList.toggle('show');
  else if(e.key==='a'||e.key==='A')document.body.classList.toggle('allann');
  else if(e.key==='p'||e.key==='P'){document.getElementById('bpv').click()}
  else if(e.key==='Home'){cur=0;step=0;render()}
  else if(e.key==='End'){cur=slides.length-1;step=slides[cur].max;render()}
});
/* chapters and jumps: data-chap starts a chapter; G or "Sections" opens the menu; 1-9 jump to chapter n; click the progress bar; data-jump="slideId" on any element */
const CH=[];slides.forEach((s,i)=>{if(s.dataset.chap)CH.push({t:s.dataset.chap,i})});
if(!CH.length||CH[0].i!==0)CH.unshift({t:(TITLES[0]||'Start'),i:0});
function chapOf(i){let c=0;CH.forEach((x,k)=>{if(x.i<=i)c=k});return c}
CH.forEach(c=>{if(c.i>0&&prog.children[c.i])prog.children[c.i].classList.add('cs')});
const toc=document.getElementById('toc');
toc.innerHTML=CH.map((c,k)=>{const end=k+1<CH.length?CH[k+1].i:slides.length;
  return `<button class="tch" data-i="${c.i}"><span class="tk">${k<9?k+1:''}</span>${esc(c.t)}</button>`+
  slides.slice(c.i,end).map((s,j)=>`<button class="tsl" data-i="${c.i+j}">${c.i+j+1}. ${esc(TITLES[c.i+j]||'')}</button>`).join('')}).join('');
function markToc(){const ch=chapOf(cur);toc.querySelectorAll('button').forEach(b=>{const i=+b.dataset.i;b.classList.toggle('now',b.classList.contains('tch')?CH[ch].i===i:i===cur)})}
function closeToc(){toc.classList.remove('show')}
function toggleToc(){toc.classList.toggle('show');if(toc.classList.contains('show')){const n=toc.querySelector('.tsl.now');n&&n.scrollIntoView({block:'center'})}}
function go(i,s){i=Math.max(0,Math.min(slides.length-1,i));s=s||0;closeToc();
  if(AUD&&hasPresenter){send({t:'go',cur:i,step:s});return}
  cur=i;step=Math.min(s,slides[i].max);render()}
toc.addEventListener('click',e=>{const b=e.target.closest('button[data-i]');if(b){e.stopPropagation();go(+b.dataset.i,0)}});
prog.addEventListener('click',e=>{const k=[...prog.children].indexOf(e.target);if(k>=0)go(k,0)});
document.getElementById('bg').onclick=e=>{e.stopPropagation();toggleToc()};
document.querySelectorAll('[data-jump]').forEach(el=>el.addEventListener('click',e=>{e.stopPropagation();const k=slides.indexOf(document.getElementById(el.dataset.jump));if(k>=0)go(k,0)}));
addEventListener('keydown',e=>{if(e.metaKey||e.ctrlKey||e.altKey)return;
  if(e.key==='g'||e.key==='G'){e.preventDefault();toggleToc()}
  else if(e.key==='Escape')closeToc();
  else if(/^[1-9]$/.test(e.key)&&CH[+e.key-1]){e.preventDefault();go(CH[+e.key-1].i,0)}});
document.addEventListener('click',e=>{if(toc.classList.contains('show')&&!e.target.closest('#toc,#bg')){closeToc();e.stopPropagation();e.preventDefault()}},true);
/* presenter panel: drag its left edge to resize; double-click to reset; width remembered */
{const pv=document.getElementById('pv');const hd=document.createElement('div');hd.id='pvdrag';hd.title='Drag to resize · double-click to reset';pv.prepend(hd);
 const setW=w=>{w=Math.max(18,Math.min(70,w));document.body.style.setProperty('--pvw',w+'%');try{localStorage.setItem('deck-pvw',w)}catch(e){}fit();setTimeout(()=>dispatchEvent(new Event('resize')),30)};
 try{const w=+localStorage.getItem('deck-pvw');if(w)document.body.style.setProperty('--pvw',w+'%')}catch(e){}
 hd.addEventListener('pointerdown',e=>{e.preventDefault();hd.setPointerCapture(e.pointerId);document.body.classList.add('pvdragging')});
 hd.addEventListener('pointermove',e=>{if(!document.body.classList.contains('pvdragging'))return;setW((innerWidth-e.clientX)/innerWidth*100)});
 const end=()=>document.body.classList.remove('pvdragging');hd.addEventListener('pointerup',end);hd.addEventListener('pointercancel',end);
 hd.addEventListener('dblclick',()=>setW(38));hd.addEventListener('click',e=>e.stopPropagation());}
/* highlighter marks: HILITE[slide] on the slide (wipe-in when revealed), SHILITE[slide] in the presenter script */
function wrapPhrases(root,phrases){if(!phrases||!phrases.length)return;
  const skip=el=>el.closest('svg,mjx-container,script,style,.tag,.chip,.via,h1,h2,mark');
  phrases.forEach(ph=>{const w=document.createTreeWalker(root,NodeFilter.SHOW_TEXT,{acceptNode:n=>n.parentElement&&!skip(n.parentElement)&&n.nodeValue.includes(ph)?1:3});
    const n=w.nextNode();if(!n)return;const i=n.nodeValue.indexOf(ph);const r=document.createRange();r.setStart(n,i);r.setEnd(n,i+ph.length);const m=document.createElement('mark');m.className='hi';try{r.surroundContents(m)}catch(e){}})}
slides.forEach((sl,i)=>wrapPhrases(sl,(window.HILITE||{})[i]));
function updMarks(){const sl=slides[cur];if(!sl)return;sl.querySelectorAll('mark.hi').forEach(m=>{const vis=!m.closest('.hid');if(!vis)m.classList.remove('on');else if(!m.classList.contains('on'))requestAnimationFrame(()=>requestAnimationFrame(()=>m.classList.add('on')))})}
function markS(html,i){const ps=(window.SHILITE||{})[i]||[];if(!ps.length)return html;
  return html.split(/(<[^>]+>)/).map(seg=>seg[0]==='<'?seg:ps.reduce((s,p)=>{const e=esc(p);return s.split(e).join('<mark>'+e+'</mark>')},seg)).join('')}
const h=/^#s(\d+)$/.exec(location.hash);if(h)cur=Math.min(+h[1],slides.length-1);
if(AUD){addEventListener('message',e=>{if(e.data&&e.data.t==='deck')hasPresenter=true});if(bc)bc.addEventListener('message',e=>{if(e.data&&e.data.t==='deck')hasPresenter=true});send({t:'hello'})}
render();
}
</script>
<script>window.MathJax={tex:{inlineMath:[['\\(','\\)']],displayMath:[['\\[','\\]']]},svg:{fontCache:'global',displayAlign:'left',displayIndent:'0.4em'}};</script>
<script src="https://cdn.jsdelivr.net/npm/mathjax@3.2.2/es5/tex-svg-full.js"></script>
</body></html>
```