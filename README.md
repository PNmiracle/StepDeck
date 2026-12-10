# interactive-step-slides

**English** · [中文](README.zh-CN.md)

A Claude skill that turns slides, a PPT, lecture notes or a paper section into a **click-to-advance HTML deck** for technical and proof-heavy talks:

- every click reveals **one step** on the slide;
- **colour-coded arrows** show which term of which earlier formula each new term comes from, and what was done to it;
- a **presenter view** shows a word-for-word script, one block per click, with every formula spelled out as a spoken “Read:” line.

The whole deck is a single self-contained HTML file (MathJax from a CDN). It needs no build step and no server.

**Live examples**

- Long proof talk (37 slides, arrows, script, Q&A backup): <https://pnmiracle.github.io/ece723-distributed-estimation/converse-slides.html>, with the script on its own page at [converse-script.html](https://pnmiracle.github.io/ece723-distributed-estimation/converse-script.html)
- Paper presentation (figures with highlight boxes, formula table): <https://pnmiracle.github.io/cas746-frank-wolfe/>

Open a deck, press **P** for the presenter view, and press **→** to step through it.

---

## Install

| Where | How |
|---|---|
| Claude Code | Copy this folder to `~/.claude/skills/interactive-step-slides/` (or `.claude/skills/` inside a project). |
| claude.ai | Zip the folder (with `SKILL.md` inside) and upload it as a custom skill in your settings. |

Then ask, for example: *“Turn Section III of this paper into an interactive step deck with a presenter script.”*

`SKILL.md` is the full specification: features, markup, engine pieces, figure recipes, pitfalls and a minimal template. This README distils the two ideas that make the decks work: **the arrows** and **the speakable content**.

---

## 1. The core idea in one picture

```
click k ──► element with data-s="k" appears          (slide)
        ├─► the newest derivation line gets .cur      (slide)
        ├─► arrows: each tagged term ← its source      (slide overlay)
        ├─► rail cards it uses glow                    (slide, right rail)
        └─► script block “Click k” is highlighted      (presenter panel)
```

One counter (`slide`, `step`) drives everything. If you keep **one idea per click** and **one script block per click**, the slide and the speech can never drift apart.

---

## 2. The arrow logic

**Goal.** For every new formula, the audience sees at a glance *which term came from where* and *what happened to it*. Without arrows, a derivation is a wall of symbols.

### 2.1 What is drawn

When a derivation line becomes current:

1. each **tagged term** in it gets a coloured box;
2. a **highlighter connector** (a wide translucent stroke, a thin core and an arrowhead, drawn with `mix-blend-mode: multiply` so it never hides text) runs from the matching term of its **source**: an earlier line on the slide, or a card in the right rail for a result from an earlier slide;
3. under the formula, a row of **pills** in the same colours says what was done, for example `● ÷ d  from (197) above`;
4. terms that cancel are **struck through** in the previous line;
5. the column scrolls so the new formula sits near the top, with its sources still visible above it.

**F** toggles the arrows.

### 2.2 Markup (four attributes and one TeX macro)

| You write | Where | Meaning |
|---|---|---|
| `\class{tX}{…}` | inside the TeX of a line or rail card | tags a term with letter **X** (A–Z). Tags can nest: `\class{tD}{4vq\,\class{tH}{H(T\mid R)}}` |
| `data-srcs="X:REF;;Y:REF/Z"` | `.ln` | where each tag comes from (see 2.3) |
| `data-moves="X:text;;Y:text"` | `.ln` | the pill text: **what was done** to that term |
| `data-cancel="tX"` | `.ln` | strike through those tags in the previous line |
| `data-from="key::role;; …"` | `.ln` | which rail cards are inputs. **Only listed cards can be arrow sources.** |

### 2.3 How a source is resolved

For each tag `X` on the current line:

| `REF` | Source |
|---|---|
| `197` | the line or rail card with equation number 197 |
| `96-102` | a rail-card key (a result from an earlier slide) |
| `^1`, `^2`, … | the 1st, 2nd, … visible line above |
| `-` | a **new term**: box only, no arrow (definitions, assumptions) |
| `REF/Z` | the source term has a **different** letter Z |
| *(no entry)* | fallback: the nearest earlier line with the same letter, then a listed rail card with it |

The fallback is convenient but often wrong. **Give explicit sources.**

### 2.4 Colours

One fixed palette, one colour per letter. The same colour is used in the source, the target, the rail card and the pill:

```
A #c1121f  B #0b4f8a  C #1a7f4b  D #b26a00  E #7b3fa0  F #0f7c86  G #c2185b  H #6d4c41
I #3949ab  J #827717  K #5e35b1  L #00838f  M #ef6c00  Q #455a64  S #ad1457  T #e65100
```

Keep a quantity's letter the same along the whole chain (h_T is always `H`, the surplus is always `S`). Avoid red/green-only distinctions.

### 2.5 Authoring rules

1. **Tag every term that moves.** Starting points get `X:-`.
2. **Point at the term, not the line.** Use `REF/Z` when the letter changes.
3. **Cross-slide sources go through rail cards.** List the key in `data-from`, and tag the same terms in the original formula.
4. **Pills state the logic, not a name:** “insert the bound from (202)”, “÷ md”, “take reciprocals (flips ≤)”, “cross term = 0 by (157)”.
5. **2–5 arrows per line.** If a line needs more, split it.
6. In TeX inside HTML, write `\lt` and `\gt`, never a raw `<` or `>`.

### 2.6 Engine (copy from the reference deck's source)

`tagsIn()` finds `mjx-container g.tX` groups → `kv()` parses `X:…;;Y:…` → `drawFlows()` draws boxes, connectors, cancels and pills → `scheduleFlows()` runs ~900 ms after a click, once MathJax and transitions settle. Redraw on scroll, resize and `mjx-ready`. `derivTarget()` computes the scroll position; `keepHdr()` keeps the formula header in view. Every delayed pass checks a **click token**, so a stale timer cannot draw an old click's arrows.

### 2.7 Verify headlessly

Step through every click. For every tag on the current line, resolve `data-srcs` as the engine does, and assert that the source element exists **and contains the source tag** (`NO-SRC` / `NO-TAG` are bugs). List lines with no arrows: only definitions and assumptions should remain.

---

## 3. The speakable content

**Goal.** The speaker never improvises the words for a formula. Everything that is meant to be **said** is written down and synced to the clicks; everything meant to be **seen** stays on the slide.

### 3.1 Five kinds of spoken text

| Kind | Where it lives | Shown | Purpose |
|---|---|---|---|
| **Click script** | `SCRIPT[i].s[k]` | presenter panel, block “Click k” | the exact words for click k |
| **Formula reading** | `»…«` inside the script | blue **Read:** line | how to say the formula aloud |
| **Transition** | `SCRIPT[i].n` | dashed box at the end | the question the next slide answers |
| **Footer bridge** | `SCRIPT[i].b = ["← from …", "next → …"]` | slide footer (audience sees it) | where this came from, where it goes |
| **Stress marks** | `SHILITE[i] = ["phrase", …]` | highlighted in the script | the 2–5 phrases to emphasise |

Plus `aside.notes` (key **N**): a short cue sheet, not the script.

### 3.2 The one hard rule

```js
SCRIPT[i].s.length === slides[i].max + 1   // “On entering” + one block per click
```

If this breaks, every later block drifts one click off. Check it for every slide after any edit. `data-only` values count toward `max`.

### 3.3 How to write a click block

Each block follows the same pattern:

1. **Where to look:** “On the right is our scenario.”
2. **The formula, read aloud:** `»the error is at least d over m times one plus s«`
3. **One sentence of intuition:** “A bit can't carry more than the data behind it.”

```js
{ s: [
    "Start from what we already know.",                              // on entering
    "Eight processors times 256 flips is **2048** flips.",           // click 1
    "So »error is at least d over m times one plus s plus«. …"       // click 2
  ],
  n: "Why only 1280? First, how good is one processor on its own?",
  b: ["← from Referee vs recipe", "next → One processor's precision"] }
```

### 3.4 Readings: say every symbol

`tr J_{T,R}(θ) ≤ 4vq H_θ(T|R) + 2b²K_B` is read as *“the trace of J sub T comma R at theta is at most four v q times H sub theta of T given R, plus two b squared K sub B.”* Readings for derivation lines can also live in a `READ["slide.line"]` table, which is shown under each formula.

### 3.5 Writing style that worked in a real talk

- Spoken English, short sentences, one idea per click.
- **Start from the simplest special case** (e.g. a biased coin) with concrete numbers, and keep it on screen.
- Use **everyday analogies** for the key moves: a speed limit vs a car (converse vs achievability), coarse vs fine positioning (address vs votes), a free gift (handing shared data to the decoder), a budget, a tug of war, four walls (a max of lower bounds).
- Do not read long formulas in full on derivation slides. Say what the step does, then give one number from the running example.
- End each slide with the question the next one answers.
- Keep a **Q&A backup** chapter (`data-plan="0"`): one question per click, each answer with the example's numbers.

### 3.6 Presenting

- **P**: presenter view. The slide shrinks to the left and the script is on the right; drag the divider to resize it.
- **Audience window**: a slides-only second window, synced through `postMessage` + `BroadcastChannel`. Present from the downloaded file, because artifact viewers block `window.open`.
- **G**: section and slide menu. **1–9**: jump to chapter n. **A**: expand all annotations.

---

## 4. Workflow (short)

1. Read the source fully; list the theorem chain and every numbered equation.
2. Mark what the audience already knows (cite only) versus what is new (derive).
3. Plan one slide per logical move; `data-plan` seconds add up to the talk length.
4. Build slides as steps (`data-s`), tag terms, write `data-srcs` / `data-moves`.
5. Add at least one click-driven figure per slide.
6. Write `SCRIPT` (exactly `max+1` blocks), readings, transitions and bridges.
7. Verify headlessly: page errors, script lengths, arrow sources, audience sync, jumps.
8. Deliver the HTML file and a hosted link. MathJax needs internet.

## 5. Pitfalls

- **Per-line tables keyed by slide index** (`READ["12.3"]`, `STEPS`) must be shifted when you insert slides; otherwise readings appear on the wrong slide.
- Use `.railfig>svg`, not `.railfig svg`: MathJax output is itself an `<svg>`.
- Use raw strings for TeX in Python (`\tfrac` becomes TAB + `frac`).
- Collapse hidden annotations with `max-height`, not `display:none`, so MathJax can typeset them.

## Files

| File | Content |
|---|---|
| `SKILL.md` | the full skill: features, markup, engine pieces, figure recipes, pitfalls, template |
| `README.md` / `README.zh-CN.md` | this guide |
