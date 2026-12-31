# cdsd: design, decks

**How slide decks look, read and pace themselves.**

| | |
|---|---|
| Family | design (`cds`, content design system): what is made to last and what generators draw from |
| Letter | `d`, decks |
| Belongs here | deck designs: essence, delivery mode, canvas, polarity, composition, density, slide furniture and slide kinds |
| Serves | decks (`cgsd`, the typed-text editor core) and keynotes (`cdsk`) |
| Does not belong here | books and documents (`cdsp`, pages); talk structure and beat order (`cdso`, outlines); staged timing and effects (`cdsk`, keynotes; `cdsm`, motion); visual tokens (`cdsl`, looks); writing voice and `heading-case` (`cdst`, tone); generated decks (`cgs`) |

## Layout

| Path | Holds |
|---|---|
| [form.toml](form.toml) | what can be decided |
| [guide.md](guide.md) | how to describe one well, mix entries, coordinate neighbours, and trace sources |
| [entries/](entries/) | one folder per entry (`entry.toml`, `words.md`, `examples/`, sublevels) |
| [shared/](shared/) | descriptions combined with any entry (`a + b`) |
| [text-density.md](text-density.md) | outside rules of thumb on slide text density (5/5/5, 6x6, 7x7, 10/20/30) |

The family layout and loop are in `cds/docs/CONCEPT.md`, `cds/docs/LAYOUT.md` and `cds/docs/LOOP.md`.

`cds check .` checks this repository; `cds` comes from <https://git.corbet.ch/corbet-design/cln-cds>.
