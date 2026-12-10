# StepDeck · click-by-click talk slides

**English** · [中文](README.zh-CN.md)

## 🚀 Start in one prompt

Repository: **https://github.com/PNmiracle/StepDeck**

Copy this prompt into any AI agent (Claude Code, Claude, Codex, ChatGPT…). It will read the skill, install it, and teach you step by step:

```text
Please read this repository: https://github.com/PNmiracle/StepDeck
(If you can't open links, I'll paste SKILL.md and README.md.)

1. Read SKILL.md and README.md fully and understand what the StepDeck
   (interactive-step-slides) skill does.
2. Install the skill in your current environment:
   - Claude Code: copy it to ~/.claude/skills/interactive-step-slides/
   - Codex: copy it to ~/.codex/skills/interactive-step-slides/ (or .agents/skills/ in a project)
   - If you can't install skills (e.g. a web chat), follow SKILL.md as the specification
     for this conversation; on ChatGPT, also show me how to build a Custom GPT
     with gpt/custom-gpt-instructions.md.
   Then tell me where it is installed and how to check that it works.
3. Teach me to use it step by step, waiting for my OK after each step:
   ① ask for my material (PPT / PDF / notes / paper), which part, the talk length,
     and what the audience already knows;
   ② help me pick the simplest running example;
   ③ build a first click-by-click HTML deck with colour-coded arrows and a script;
   ④ show me how to review it (→ to advance, P for the script, F for arrows)
     and how to ask for changes;
   ⑤ show me how to publish it on GitHub Pages and present with the audience window.
```


StepDeck is an AI skill (internal name `interactive-step-slides`) that **works with both Claude and GPT**. It turns a PPT, lecture notes or a paper section into an HTML deck that **advances one step per click**. It is built for technical and proof-heavy talks.

| Where | How |
|---|---|
| Claude Code / claude.ai | install as a skill (`SKILL.md`) |
| OpenAI Codex (CLI / IDE / ChatGPT desktop app) | install as a skill (the same `SKILL.md`; it follows the open agent skills standard) |
| ChatGPT on the web | create a Custom GPT (`gpt/custom-gpt-instructions.md` + Knowledge files) |

- Each click reveals one step.
- Colour-coded arrows show where every term of a new formula comes from.
- A presenter view shows a word-for-word script that follows your clicks, with every formula spelled out for reading aloud.

The result is a single HTML file. Open it in a browser and present; nothing else to install.

**Live examples** (press **P** for the presenter view, **→** to advance)
- Long proof talk: <https://pnmiracle.github.io/ece723-distributed-estimation/converse-slides.html>
- Paper presentation: <https://pnmiracle.github.io/cas746-frank-wolfe/>

---

## 1. Features

### On the slide (what the audience sees)
| Feature | What it does |
|---|---|
| Step reveal | Each click shows one new element; the newest derivation line is highlighted |
| Colour-coded arrows | Each term of a new formula is boxed and linked, in the same colour, to its source term in an earlier formula. A pill under the formula says what was done (“÷ d”, “insert (202)”), and cancelling terms are struck through |
| Equation cards (right rail) | Earlier results used on this slide; the ones used at this click glow |
| Current-goal box | What this slide proves; turns “✓ reached” when done |
| Line annotations | The current line expands: where it comes from, symbols, plain words, step by step, why it matters |
| Animated figures | Curves draw themselves, bars grow, dots move and merge, all driven by clicks |
| Proof-path strip | A row of pills such as (197) → (198) → … → (220), marking done and current steps |
| Footer bridge | “← from … · next → …” so the audience keeps track |
| Highlighter marks | Key phrases get a yellow highlight as they appear |

### For the speaker
| Feature | What it does |
|---|---|
| Script (key P) | The slide shrinks to the left; the full script for this slide is on the right, split into “On entering / Click 1 / Click 2…”, and the current block is highlighted and centred |
| Formula readings | Every formula in the script gets a blue **Read:** line saying how to pronounce it |
| Transitions | Each slide's script ends with the question the next slide answers |
| Audience window | A second, slides-only window for the projector, kept in sync |
| Jumps | G opens the section and slide menu; 1–9 jump to chapter n; click the progress bar |
| Resizable panel | Drag the divider to change the slide/script ratio |

### Keys
| Key | Action |
|---|---|
| → / Space / click | next step |
| ← / right-click | previous step |
| P | presenter view |
| G | section / slide menu |
| F | arrows on/off |
| A | expand all annotations |
| N | short cue |
| Home / End | first / last slide |

---

## 2. Complete workflow

```
install → gather material → ask for a first draft → review → revise slide by slide → publish on GitHub Pages → present
```

### Step 1: Install (Claude or GPT)

**A. Claude**
- **Claude Code:** copy the folder to `~/.claude/skills/interactive-step-slides/`, or to `.claude/skills/` in a project.
- **claude.ai:** zip the folder (with `SKILL.md` inside) and upload it as a custom skill in your settings.

**B. OpenAI Codex (CLI, IDE extension, ChatGPT desktop app)**
`SKILL.md` uses the open agent skills format, so Codex reads it as is.
- For yourself: copy to `~/.codex/skills/interactive-step-slides/`
- For one project: copy to `.agents/skills/interactive-step-slides/` in the repository
- Restart Codex, then call it with `$interactive-step-slides`, or just describe the task.
- Paths can change between versions; follow OpenAI's current docs.

**C. ChatGPT on the web (Custom GPT)**
1. ChatGPT → Explore GPTs → Create. Name it StepDeck.
2. Paste everything below the line in `gpt/custom-gpt-instructions.md` into **Instructions**.
3. Upload `SKILL.md` and `template/index.html` as **Knowledge**.
4. Turn on **Code Interpreter** under Capabilities, so it can hand you a downloadable HTML file.
5. Save.

### Step 2: Gather the material
Give the AI as much as you can:
- the source: PPT, PDF, notes, paper;
- which part to present, e.g. “Section III, equations (150)–(230)”;
- the talk length, e.g. 40 minutes;
- **what was covered before** (ideally a transcript of the previous talk), so it knows what to cite and what to derive.

### Step 3: Ask for a first draft
Example:
> Use StepDeck (interactive-step-slides) to turn Section III of this paper into a click-by-click deck with arrows and a word-for-word script. 40 minutes. Start with the simplest Bernoulli example for intuition, then the derivation.

Also say:
- which **running example** to use (the simpler the better, e.g. one coin);
- the script's language and tone;
- whether you want Q&A backup slides.

To build by hand, start from `template/index.html` and replace its two example slides and data.

### Step 4: Review the first draft
1. Open the HTML file in Chrome and click through it with **→**.
2. Press **P** and check that each script block matches what appears on the slide.
3. Check that arrows point to the right sources and formulas render.

### Step 5: Revise slide by slide
Send a screenshot or a description, for example:
- “On slide 7, show the example's numbers on the slide.”
- “Make this script block shorter, with an analogy.”
- “I can't follow this step; split it into two.”

After each change, ask the AI to re-check that every slide's script length matches its clicks.

### Step 6: Publish on GitHub Pages
This gives you a link that opens on any phone or laptop.

1. **Create a repository**, e.g. `my-talk`, Public.
2. **Add the deck.**
   - Name it `index.html` for the shortest link: `https://<user>.github.io/my-talk/`
   - Or keep its name, e.g. `converse-slides.html` → `https://<user>.github.io/my-talk/converse-slides.html`
   - In the browser: repository page → Add file → Upload files → Commit changes
   - From the command line:
     ```bash
     git clone https://github.com/<user>/my-talk
     cd my-talk
     cp ~/Downloads/deck.html index.html
     git add index.html
     git commit -m "Add talk deck"
     git push
     ```
3. **Turn on Pages:** Settings → Pages → Build and deployment → Source: **Deploy from a branch** → Branch: **main**, folder **/(root)** → Save.
4. **Wait a minute or two**, then refresh Settings → Pages; the URL appears at the top.
5. **To update**, push again; the site refreshes in a minute or two. Force-reload with Cmd+Shift+R (Ctrl+Shift+R on Windows).

You can also export the script as its own page (e.g. `script.html`) in the same repository, for printing and rehearsal.

### Step 7: Present
1. Open the **local** HTML file in Chrome (use the GitHub Pages copy for sharing and preview).
2. Press **P**, click **Audience window**, drag that window to the projector and make it full screen.
3. Press → in the presenter window; the audience window follows.
4. For questions, press **G** and jump to the Q&A backup slides.

---

## 3. Things to watch

### While building
- **Script blocks must equal clicks + 1** (“On entering” plus one per click). If not, every later block is one click off. Check after every edit.
- **One idea per click.** Crowded steps confuse both the slide and the script.
- **Give arrow sources explicitly.** Without them the engine guesses by letter and is often wrong. Use 2–5 arrows per line; split longer lines.
- **After inserting or deleting slides**, shift data keyed by slide index (readings `READ`, steps `STEPS`), or readings land on the wrong slide.
- In TeX inside HTML, write `\lt` and `\gt`, never a raw `<` or `>`.

### On the day
- **MathJax needs internet.** Click through the whole deck on the presenting machine beforehand.
- **Open the audience window from the local file.** Online previewers (e.g. artifact pages) usually block the second window.
- Check that the audience window is full screen on the projector.

### Writing the script
- Start from the **simplest special case**, with concrete numbers, and keep it on screen.
- Use **everyday analogies** for key steps: a speed limit vs a car, coarse vs fine positioning, a free gift, a budget, a tug of war, four walls.
- Don't read long formulas in full on derivation slides. Say what the step does, then give one number from the example.
- Refer to other parts by section (“Section IV”), not by a classmate's or teacher's name.

### GitHub Pages
- The repository must be **Public** (Pages on private repositories needs a paid plan).
- Updates take a minute or two. If you don't see a change, force-reload.
- Share the online copy, but present from the local file; it is safer on bad Wi-Fi.

### Using GPT
- A Custom GPT's Instructions box has a length limit, so the full specification lives in the Knowledge file `SKILL.md` and the instructions keep only the essentials.
- Decks are long. If the output is cut off, ask it to “continue with the rest”, or to write the file with Code Interpreter and give you a download.

---

## 4. How it works (for those editing the engine)

### Marking arrows
| You write | Meaning |
|---|---|
| `\class{tX}{…}` | tags a term with letter X in the TeX |
| `data-srcs="X:197;;Y:^1;;Z:-"` | X comes from (197), Y from the line above, Z is new (box only) |
| `data-moves="X:÷ d"` | the pill text |
| `data-cancel="tX"` | strike X through in the previous line |
| `data-from="96-102::role"` | lets rail card 96-102 be an arrow source |

16 fixed colours, one per letter. A quantity keeps its letter along the whole derivation.

### Writing the script
```js
SCRIPT[i] = {
  s: ["On entering…", "Click 1 … »formula reading«", …],  // length = clicks + 1
  n: "Transition: the question the next slide answers",
  b: ["← from previous step", "next → next step"]        // footer
}
```
Text inside `»…«` is shown as a **Read:** line. List phrases to stress in `SHILITE[i]`.

The full specification is in `SKILL.md`.

---

## Files

| File | Content |
|---|---|
| `SKILL.md` | the full skill: features, markup, engine pieces, figure recipes, pitfalls, template (shared by Claude and Codex) |
| `template/index.html` | a minimal runnable template (two example slides) |
| `gpt/custom-gpt-instructions.md` | instructions for a Custom GPT (paste into ChatGPT's Instructions) |
| `README.md` | English guide (this file) |
| `README.zh-CN.md` | Chinese guide |
