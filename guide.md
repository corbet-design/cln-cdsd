# How to describe a deck

## 1. What decks decide, and the border

`cdsd` decides how a slide deck looks, reads and paces itself: its essence, delivery mode, canvas, ground polarity, visual composition, text density, slide furniture and slide kinds.

| Neighbour | What stays there | How `cdsd` meets it |
|---|---|---|
| `cdsb` brand | brand logo, name and core brand colours/type | `cdsd` decides where and when the mark sits (`mark-placement`) |
| `cdsl` looks | colour roles, font families, spacing tokens, corners | `look` references a `cdsl` entry; `polarity` picks or overrides its `polarity` |
| `cdst` tone | writing voice, `grammatical-voice`, `heading-case`, lexicon | paired in a style; `cdsd` owns `title-role` and slide line limits |
| `cdsp` pages | books, letters, reports, prose `measure`, print flow | never mixed with slides |
| `cdso` outlines | sequence of beats, `aim`, `progression`, `flow`, `unit`, part `mode` | `cdso` orders the talk; `cdsd` sets slide visuals and `max-text-run` |
| `cdsk` keynotes | staged performance over time (`story + deck + motion + sound`) | `cdsk` directs the stage; `cdsd` sets the deck inside it |
| `cdsg` / `cdsi` / `cdsm` | chart/diagram style, picture style, transition/reveal motion | `cdsd` sets `media-fit` and incremental `stepping`, not drawing or motion curves |

## 2. Where to start

Fill in group 1 (`essence`: `character`, `signature`, `never`) and you already have a usable entry. When refining into exact controls, start with these five:

1. **`delivery`**: `performed`, `shared`, `read` or `glance` (live backdrop vs standalone reading pack).
2. **`aspect`**: `16:9`, `4:3`, `a4`, `letter`, `1:1`, `4:5`, `9:16` or `fluid` (cards expand to fit content; when `fluid`, omit or `clear` height-relative `margin-y`, `min-body-size` and `overflow`).
3. **`look`**: the `cdsl` visual base.
4. **`title-role`**: `action` (sentence assertion), `topic` (noun label), `cue` (2–5 words) or `none`.
5. **`max-lines`**: cue or list lines per slide (`0` for wordless visual slides, `5` for 5/5/5, `12+` for a read-alone pack).

## 3. How to describe one well

Under a squint test (blurring a slide until no word is legible), two decks with identical dimensions and colours separate at once by five traits: `polarity` and `whitespace`, `title-to-body` scale jump, `accent-use` restraint, `media-fit`, and the `title-role` / `list-style` silhouette. Put that one unmistakable trait in `signature`, and list the deck's visual taboos in `never`.

What makers' prompting guides ([`anthropic-prompting`](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) 2026-10-21, [`gemini-prompting`](https://aistudio.google.com/docs/prompting-strategies), [`gemini-image`](https://aistudio.google.com/docs/image-generation) 2026-05-20, [`openai-prompting`](https://developers.openai.com/api/docs/guides/prompt-engineering) 2025-04-14, [`gamma-api`](https://developers.gamma.app/guides/generate-api-parameters-explained)) agree on when describing a deck for generation or review:

- **State what to make, not only what to avoid**: models struggle with bare negations (`"no bullets"`) unless paired with the positive target (`"two-column comparison with a sentence claim"`). Use `never` for hard taboos, and use `signature`, `slide-kinds` and `words.md` to name the positive layout.
- **Name intent and audience**: specify `delivery` (`performed` vs `read` vs `glance`) so content density does not drift into a hybrid slideument.
- **Give concrete caps and one visual example**: pair numeric bounds (`max-lines`, `words-per-line`, `min-body-size`) with one representative slide per key layout in `examples/` (not a full deck). Every `example.toml` note must name the fields in `shows` and what to copy or ignore.
- **Use `words.md` for editorial judgment**: explain what makes a strong action title, when to split a crowded slide instead of shrinking text, or what belongs in speaker notes versus on screen.

## 4. Sublevels and shared entries

- **Sublevels** (`entries/<name>/<sublevel>/entry.toml`) change only situation-specific geometry or tightness: a `story` sublevel sets `aspect = "9:16"`, `margin-y = 14`, `alignment = "top-start"` while keeping `essence`, `look` and `title-role`; a `stage` sublevel tightens `delivery = "performed"`, `max-lines = 3` and `chrome = []`.
- **Shared entries** (`shared/<name>/entry.toml`) hold cross-cutting modifiers combined via `+`: `read-alone` (`delivery = "read"`, `source-line` + `takeaway`), `no-chrome` (`chrome = []`, `mark-placement = "none"`), or `handout` (`aspect = "a4"`, `polarity = "light"`).

## 5. Mixing

Mixing two or three deck entries creates a new entry in `cdse` with `from = [...]`. Never average templates blindly into a "Franken-deck" of mixed title coordinates, competing masters or half-read/half-performed "slideuments":

- **Interpolate in between**: `whitespace`, `margin-x`, `margin-y`, `max-lines`, `words-per-line`, `max-text-run`, `body-size`, `min-body-size`, `title-to-body`, and ordered-scale choices (`accent-use`: `focal-only` ↔ `structural` ↔ `expressive`; `slide-focus`: `strict` ↔ `grouped` ↔ `dense`). Set fields (`chrome`, `bare-kinds`, `slide-kinds`) take a deliberate union or subset.
- **Take whole from one**: `delivery` (never split the difference into a slideument), `aspect`, `look` (or mix the `look` first in `cdsl`), `polarity` (unless explicitly choosing `mixed`), `title-role`, `alignment`, `media-fit`, `overflow`, `list-style`, `mark-placement`, `stepping`, `notes`.
- **Essence of the mix**: keep one parent's structural spine, weave the borrowed traits in, write a fresh `character`, invent a single `signature` that names the blended squint-test silhouette, and unite `never`.
- **Single-adjective shifts**: *"warmer"* softens `look` (warm paper ground in `cdsl`), favours framed or split photography (`media-fit`), loosens `list-style` from `ruled-rows` to `plain` or `cards`, and opens `whitespace`. *"Sharper"* or *"more analytical"* locks `title-role = "action"`, `slide-focus = "strict"`, `accent-use = "focal-only"`, and turns on `source-line`.

## 6. Together with others

| Category | Role alongside `cdsd` | Must agree | May contrast on purpose |
|---|---|---|---|
| `cdsb` brand | logo, mark variants and sizing | `mark-placement` honours `clear-space`, `min-size-px`/`min-size-mm`, and `mark-variants` lockup fit; `light`/`dark`/`monochrome` `mark-colour-modes` match `polarity` | `bare-kinds` omits the mark on `non-bare` full-bleed slides |
| `cdsl` looks | colours, fonts, spacing | `polarity` and `look.polarity`; `accent-use = "focal-only"` with `look.accent` | `mixed` decks may invert divider/quote slides against default `look` |
| `cdst` tone | writing voice, `heading-case` | `delivery` and `cdst` sentence length; `title-role = "action"` and `certainty` | dry, spare prose over warm `full-bleed` photography |
| `cdso` outlines | beat order and rhythm | `cdso.aim` and `cdso.unit = "slides"` align with `delivery`; `cdso.flow = "branching"` pairs with `map`/`neighbours` in `chrome` | tight visual slides (`max-text-run`) inside a branching `cdso.flow` |
| `cdsg` graphics, `cdsi` images | charts, diagrams, photos | share `look`; align `cdsd.polarity` with `cdsg.polarity` (`light`/`dark`), `cdsg.canvas-ground` (`look-ground`/`look-surface`/`transparent`), and `cdsi.light-key` / `background` | rich `full-bleed` photos inside restrained monochrome frame chrome |
| `cdsk` keynotes, `cdsm` motion | stage show and transitions | `stepping` and `cdsm` transition/reveal discipline; `delivery` and `cdsk.visual-channel` | still, minimal slides behind an energetic live speaker |

## 7. Sample (invented — never copy into `entries/` or `shared/`)

```toml
# entries/sample/entry.toml  (invented example for illustration only)
contract = 1
about = "Calm consulting-grade deck shared live and kept as a reference."
state = "draft"

[fields]
character = ["calm", "analytical", "structured"]
signature = "Sentence action titles over muted tables with one accent highlight"
never = ["multi-level bullet lists", "shrinking body text silently"]
delivery = "shared"
aspect = "16:9"
look = "sample-look"
polarity = "light"
title-role = "action"
whitespace = 35
margin-x = 4
margin-y = 7
alignment = "by-kind"
media-fit = "framed"
accent-use = "focal-only"
max-lines = 6
words-per-line = 12
max-text-run = 5
slide-focus = "strict"
min-body-size = 2.2
title-to-body = 2.0
overflow = "refuse"
chrome = ["deck-title", "slide-number", "map", "neighbours", "source-line"]
bare-kinds = ["cover", "image"]
mark-placement = "non-bare"
slide-kinds = ["cover", "section", "statement", "bullets", "quote", "two-column", "image", "chart", "table", "code"]
list-style = "ruled-rows"
stepping = "fixed-steps"
notes = "none"
```

## 8. This form follows ...

- **Adopted schemes**: ECMA-376 PresentationML / DrawingML (`sldSz`, `sldMaster`, `sldLayout`, `SlideLayoutValues`, `p:hf`, `a:normAutofit`, `notes`) and OASIS OpenDocument v1.3 (`draw:page`, `style:master-page`, `style:presentation-page-layout`, `presentation:placeholder`); web and AI deck schemas (`Slidev`, `Marpit`, `reveal.js`, `Touying`, `Gamma Generate API`: `aspect`, `polarity`, `margin`, `headerFooter` with first/last hiding, `fluid` cards); and deck craft / evaluation schemes (`Anthropic pptx/SKILL.md`, `PPTAgent` functional schemas, NN/g visual hierarchy, Presentation Zen, Assertion-Evidence, Fowler, Tufte, 5/5/5).
- **Where it departs and why**:
  1. Uses `% of slide height` (`min-body-size`) and `% of slide width/height` (`margin-x`, `margin-y`) instead of fixed points or inches (`OOXML` EMU / `pptxgenjs`) so one entry works across `16:9`, `4:3`, `a4` and `9:16`.
  2. Splits colour and font tokens out to `cdsl` (`look`), prose voice and `heading-case` out to `cdst`, talk sequence out to `cdso`, and transition curves out to `cdsm`, rather than bundling theme palettes and transitions into one deck schema (`OOXML` themes, `Marpit` CSS, `Gamma` `themeId`).
  3. Leaves per-run order parameters (`numCards`, `inputText`, `audience`, `textMode`) to the order or generator rather than the reusable deck style.
  4. Places `essence` (`character`, `signature`, `never`) first so entries stay human-browsable and mixable across categories.
