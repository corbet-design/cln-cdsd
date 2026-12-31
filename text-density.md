# How much text a slide carries: the rules of thumb

Context for anything that writes or checks slides. These are outside rules of thumb, recorded so that a generator knows them and knows where they stop. They are not our rules: nothing here is adopted until the project owner says so (see "Not decided" at the end).

Source: "What is the 5/5/5 Rule in PowerPoint: Tips for Audience Engagement", Decksy AI blog, by Julia Hartwell, dated 2026-07-17, https://decksyai.com/blog/the-5-5-5-rule-in-powerpoint/ . The wording below is our restatement, not the article's. The publisher sells a deck generator; its product claims are left out.

## The 5/5/5 rule

Three limits, each on a different level:

| Level | Limit | What it is for |
|---|---|---|
| line | at most 5 words | cut filler; the line is a cue, the speaker gives the context |
| slide | at most 5 lines of text | each line is a cue, not a paragraph |
| run of slides | at most 5 text slides in a row | after five, something that is not text (picture, chart, video); a sixth in a row is a sign that the content should be merged or restructured |

The article's example for the first limit: "Our company has seen significant growth in the third quarter" becomes "Q3 revenue increased 40%." The shorter line is not only shorter, it carries the number.

The third limit is the unusual one: it is a rule about the sequence, not about one slide. A checker that looks at slides one by one cannot see it.

## The neighbouring rules

| Rule | Limits | The article places it with |
|---|---|---|
| 5/5/5 | 5 words a line, 5 lines a slide, 5 text slides in a row | business presentations, pitches, general informative decks |
| 6x6 | 6 words a line, 6 lines a slide | standard business presentations |
| 7x7 | 7 words a line, 7 lines a slide | university work, technical topics |
| 10/20/30 (attributed to Guy Kawasaki) | 10 slides, 20 minutes, type no smaller than 30 points | investor pitches |

They measure different things. 5/5/5, 6x6 and 7x7 limit the density of one slide; 10/20/30 limits the length of the whole talk and the size of the type. They can be combined.

## What the article claims for it

Stated as the article's claims, not checked by us:

- less text keeps attention on the speaker and lowers the load on the listener;
- sparse slides look intended;
- the speaker is freer to adapt the words to the room;
- it refers to limits of short-term memory without naming a study.

## Where it does not fit

The article itself calls it "more of a guide than a mandate" and lists where it fails:

- data-heavy reports (financial reviews, technical evaluations);
- technical documentation, step-by-step instructions, complex diagrams;
- handouts and anything meant as reference: these should be complete, not condensed;
- regulatory and contractual material, where wording must be exact;
- in-depth case studies, academic talks with methods and citations.

And the mistakes when applying it:

- cutting so far that the line turns ambiguous: if five words cannot carry the meaning, change the wording or use more words;
- treating every slide the same: title, agenda and closing slides follow other rules;
- answering every problem with more bullets: a list of cues with no picture is still a wall of text;
- uneven type sizes and spacing, which undo the gain of the short text.

## How this meets our kinds of decks

The rule assumes one situation: a speaker talks and the slide stands behind them. Whether a deck is *performed* or *read* decides whether the rule applies at all.

| Kind | Who carries the words | The rule |
|---|---|---|
| a keynote, a talk on stage (`cdsk`) | the speaker | applies, and usually stricter: one statement or one picture per slide |
| a presented business deck | speaker and slide share | applies as a guide |
| a deck that is sent and read without its author (consulting reports, board papers, handouts) | the slide alone | does not apply: such a slide needs a full-sentence title that states the finding and enough on the page to stand alone |
| a short for social media made from a deck | the slide alone, for seconds | stricter than 5/5/5 |

So one deck's content may need two densities: the performed version and the version that is read. That is a reason to keep the statement of a slide apart from the amount of text shown.

The third limit (five text slides in a row) is the only one that needs the rhythm of a deck: it belongs with outlines (`cdso`) and stories (`cdss`) as much as with the look.

## Not decided

- Whether any of these limits becomes a field (`form.toml`), a check (`cdsq`), or a shared note, and with which numbers per kind of deck.
- Whether the slide tool warns about density, and whether it does so per slide and per run.
- What counts as a "text slide" and as a "line" when text sits freely on a slide and not in a list.
