# Mr. J's Math 8 — Claude Code Project Guide

## Project overview
Static GitHub Pages site (`anjohnso-sys/mrj-math8`) of interactive HTML math tools for classroom use.
All tools are self-contained single-file HTML/CSS/JS — no build step, no external dependencies,
works offline once loaded. Sister site to `mrj-math7` (same conventions, same design system).

## Course context
Elk Island Public Schools · Mathematics 8 · 2026-27
Textbook: Math Focus 8 (Nelson). Rational and Irrational Numbers, Linear Equations and
Linear Functions are PILOT units on draft outcomes with no fully aligned textbook chapter.

## Unit numbering
Andrew reordered the course on 2026-10-04 to follow Math Focus 8 chapter order:

| Unit | Title |
|------|-------|
| 1 | Square Roots and the Pythagorean Theorem |
| 2 | Fractions |
| 3 | Proportional Reasoning |
| 4 | Percents |
| 5 | Surface Area and Volume |
| 6 | Integers |
| 7 | Rational and Irrational Numbers (pilot) |
| 8 | Linear Equations and Inequalities (pilot) |
| 9 | Linear Functions and Graphing (pilot) |
| 10 | 3-D Objects and Views |

The site was renumbered to this order on 2026-12-12 (Andrew's decision): index cards follow
this table, Integers widgets moved from `unit2/` to `unit6/`, Fraction Strips from `unit3/` to
`unit2/`. Use this table for every new file. The old paths (`unit2/Unit2_IntegerChips.html`,
`Unit2_MultiplicationGroups.html`, `Unit2_AreaModel.html`, `unit3/Unit3_FractionStrips.html`) are
redirect stubs so links already shared with students keep working; don't delete them.

## File naming convention
```
unit{N}/Unit{N}_{ShortName}.html        ← general tool
unit{N}/Unit{N}_L{NN}_{ShortName}.html  ← lesson-specific tool
numbersense/{ShortName}.html             ← all-year tool on the Number Sense card (same on Math 7, 8, 9)
```
Examples: `unit1/Unit1_SquaresOnTriangles.html`, `unit8/Unit8_L03_SlopeExplorer.html`

## Design system — tool pages (light projector theme)

Adopted 2026-12-12 (Andrew's decision): light pages read better on classroom projectors, which
cannot show true black. Reference implementation: `unit4/Unit4_ReviewPractice.html`.
Older tools still on the dark navy theme are converted one per PR when next touched. Canvas tools
also need their drawing colours remapped in the JavaScript, not just the CSS.

```css
/* Backgrounds */
page bg:          #f4f7fc   /* pale, not pure white: less glare */
card / canvas bg: #ffffff
inset panel:      #eaf0fa   /* answer area, table headers */
header band:      linear-gradient(135deg, #1a3a6b 0%, #2d6be4 100%)  /* same as index.html */

/* Text */
ink (primary):    #13213f   /* 15.9:1 on white */
muted:            #4a5878   /* 7.1:1 */

/* Lines: must stay >= 3:1 so they survive a washed-out projector */
card border:      #6f86b0
input border:     #5b6f96

/* Accents */
blue (headings, buttons, key words): #1f4fbf   /* white text on it 7.2:1 */
blue (lines, fills in drawings):     #2d6be4
purple:            #5b2bb5 text, #7c3aed lines
correct:           #08703f text, #16a34a border, #e3f6ea tint
wrong:             #b3261e text, #dc2626 border, #fde8e6 tint
highlight fill:    #ffd75e with ink text (unknowns, "?" cells)
hint box:          #fff4d6 fill, #a86b00 border, #8a4300 label
Mild / Medium / Spicy: #167a3a / #9a4a00 / #b4183f

/* Font */
'Segoe UI', system-ui, sans-serif   /* no web fonts: tools must work offline */
```

Rules:
- Old gold #F5A623 fails as text on white (about 2:1). Use it only as a fill, never for text or thin lines.
- Every state (right, wrong, selected) changes a thick border, not only a pale tint; projectors wash tints out.
- Type: page title 36px white in the band, section headings 24px, question text 25px, body 20px, nothing below 16px.
- Primary buttons solid blue with white text; secondary buttons white with a 2px border.
- Check new colour pairs for contrast: text 4.5:1 (3:1 if large and bold), lines and borders 3:1.

## Design system — index.html only

```css
page bg:        #f0f4fa   /* light, not dark */
header:         linear-gradient(135deg, #1a3a6b 0%, #2d6be4 100%)
card header:    #1a3a6b
unit badge:     #2d6be4
```

## Canvas conventions
- Canvas background #ffffff, lines and labels in ink #13213f or the accent colours above.
- Standard size: 640×280 (horizontal tools), adjust as needed — larger stages are fine when the
  activity needs a work area (e.g. `Unit1_SquaresOnTriangles.html` uses 1040×640).
- Rendering: `requestAnimationFrame` loop with `dt`-scaled movement
- Input: pointer events (touch-compatible), click-only from UI buttons (no drag from banks)
- Projector-friendly: large labels (≥17px), thick lines (lineWidth ≥ 4), high contrast

## Pedagogy constraints
- **Never display formulas or answers that give away the math** — tools support exploration, not shortcuts
- Tools should work without teacher explanation of the UI (intuitive affordances)
- Designed for classroom projector display — legibility over density

## Review practice apps — standard

Each unit's `Unit{N}_ReviewPractice.html` follows the engine in `unit4/Unit4_ReviewPractice.html`. Every new or
extended review app meets this bar:
- At least 6 question generators per section, with at least 2 at each level (Mild, Medium, Spicy).
- Every generator returns `q`, `hint`, `steps`, and a `trap` that names the likely mistake;
  Medium and Spicy cover at least two predictable wrong answers.
- Each section has a Spicy error-analysis item ("A student says ... Is it right? Fix it").
- Flow stays: wrong answer shows the named mistake plus a hint first, then an optional
  step-by-step walkthrough. Never jump straight to the full solution.
- The checker's generic detectors (`diagnose`) catch switched terms, adding instead of multiplying,
  place-value slips, upside-down answers and rounding; keep them when porting the engine.

## Walkthrough ("Walk me through it") standard

Adopted 2026-12-14 (Andrew's decision). Written for struggling students on a Chromebook or laptop
screen first; phone layout is a nice-to-have and can be traded away for a better desktop view.
Reference implementations: `mrj-math7/unit3/Unit3_ReviewPractice.html` and `mrj-math8/unit4/Unit4_ReviewPractice.html`
(the STEP DIAGRAMS block: copy it whole when building a new review app).

Every generator's `steps` is an array of `st(text, diagram)` objects, never plain strings:
- One action per step. Short sentences. Say which numbers you use and why
  ("Look at the first terms, 12 and 36. They are related terms.").
- Precise vocabulary, never slang: "related terms", "factor", "equivalent ratio", "original", "benchmark",
  not "the complete pair" or "the magic number". Mark a word as `[[related terms]]` (or `[[rate|rates]]`);
  `renderSteps` shows a plain definition from `VOCAB` the first time it appears. Add new words to `VOCAB`.
- A diagram beside every step that has math in it, built from the inline-SVG helpers
  (`sdPair`, `sdCalc`, `sdTape`, `sdLine`/`sdPct`, `sdTable`, `sdCross`, `sdStack`, `sdGrid`, `sdCmp`, `partsTape`).
  No images, no external files.
- One colour meaning everywhere: blue = first related terms, purple = second related terms,
  gold = the unknown, green = the answer, red = a mistake. Factor arrows carry the operation ("× 3", "÷ 4").
- Reuse the shared walkthroughs (`walkMissing`, `walkScale`, `benchSteps`) instead of writing new text
  for the same move.
- The last step states the answer in a sentence. The hint still comes before the walkthrough.
- No em dashes in anything students see.
- Before a PR, run every generator a few hundred times and check that each `A op B = C` in the step text
  is true, that no step text contains `undefined`, `NaN` or `[[`, and that every step has a diagram.

## Adding a new tool — checklist
1. Create `unit{N}/Unit{N}_{ShortName}.html`
2. Add a footer link back to the index:
   ```html
   <p class="foot"><a href="../index.html">&larr; Back to Mr. J's Math 8</a></p>
   ```
3. Open `index.html` and add a link inside the correct unit's `<ul class="resource-list">`:
   ```html
   <li><a href="unit{N}/FileName.html"><span class="icon">EMOJI</span> Title</a></li>
   ```
4. If the unit previously had only `<li><span class="coming-soon">Resources coming soon</span></li>`, remove that line.
5. Open a PR (see Publishing).

## Publishing — how this site gets updated
The GitHub repo is the source of truth. GitHub Pages serves the `main` branch (root folder),
so anything merged to `main` is live for students within a minute or two.

Claude publishes through pull requests:
1. Work on a `claude/...` branch, commit, push.
2. Open a PR into `main` describing what changed and what students will see.
3. Andrew reviews (open the changed page from the PR's branch if needed) and clicks **Merge**.
   Claude never pushes to `main` directly.

Practical rules:
- One PR per widget or per fix, so each can be reviewed and merged on its own.
- Renaming or moving a published file breaks any link Andrew has already shared with students
  (Google Classroom, slides). Ask before renaming; if it must move, keep the old path working.
- Never link a file from `index.html` that is not in the same PR or already on `main`.
- Andrew's local folder (`~/Documents/Claude/mrj-math8`) is an older working copy and can lag
  behind or run ahead of GitHub. Before editing a file, check whether the local copy differs
  from `main` and ask which one is current.
- Manual upload on github.com (*Add file → Upload files*) still works as a fallback. If used,
  drag the folder **contents**, never the `mrj-math8` folder itself, and remember uploads never delete.

At the end of every session, give Andrew the PR link(s) and say what is waiting on his merge.
