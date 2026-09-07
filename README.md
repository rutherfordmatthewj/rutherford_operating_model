# Portfolio Operations Record

**Read this page and you will understand the whole thing.** Everything else in the repository
is reference material for a specific job.

---

## What this is, and why

We produce reporting narrative separately from the record of what actually happened. Someone
writes a deck on a calendar, from a partial view, with an interest in how it lands. The story
and the facts drift apart. That drift is not a mistake anyone makes — it is what the process
is built to produce.

This repository inverts it. **The record comes first, and every report is derived from it.**
A wrong story then shows up as a mismatch instead of hiding.

**The one rule everything rests on:** nothing is written at the presentation layer. If a fact
appears in a report or a deck, it exists in the record first.

---

## How work actually flows

```
   someone sends you something          you decide it is true
   ─────────────────────────────        ─────────────────────
            context/            ───────►      master/
     (their file, untouched)          (our record, our words)
                                              │
                                              │  a spec names which
                                              │  parts to pull
                                              ▼
                                         view-specs/
                                    weekly/ · on-demand/
                                              │
                                              │  build.py, styled
                                              │  by house.css
                                              ▼
                                           output/
                                   (committed, download it)
```

Decks run alongside this, not through it: you author one in `templates/`, review it against a
standard in `audiences/`, and render it with `render.py`.

**Follow one number through the whole thing.** Finance emails a spreadsheet. It lands in
`context/metrics/` dated, exactly as received, and stays there forever as the receipt. Its
numbers are appended to a CSV in `master/metrics/`, which a file in the same folder has
already vouched for. A view spec lists `master/metrics/`. On Friday the build pulls it, styles
it with `house.css`, and writes `output/senior-leadership/index.html`. Someone downloads that
from Bitbucket. The number in it traces back to a file you can still open.

---

## Where things live

| Folder | What it holds | Can you edit it? |
|---|---|---|
| `master/` | The record. Facts we assert and stand behind | **Yes.** This is where you work |
| `context/` | Documents other people gave us, as received | Add files. Never change one |
| `view-specs/` | What each report is made of, and who it's for | Yes |
| `audiences/` | The standard each deck is reviewed against | Yes |
| `templates/` | The house stylesheet and the deck template | Carefully — one change moves everything |
| `output/` | Generated reports | **No.** Only a build writes here |
| `scripts/` | Validate, build, render | No |
| `.claude/` | Agent definitions | Rarely |

**A folder is a statement about what you're allowed to do there.** That's the whole model.

---

## What depends on what

Useful when you want to change something and need to know what moves with it.

| If you change… | What changes | When |
|---|---|---|
| A file in `master/` | Every report whose spec pulls that file | Next build |
| A file in `view-specs/` | Just that one report | Next build |
| `templates/house.css` | **Every** output — decks, PDFs, generated views | Next build or render |
| `templates/deck-template.html` | New decks only. Existing ones already have their copy | Immediately |
| A file in `audiences/` | Nothing is rebuilt. Deck reviews read it live | Next review |
| A file in `.claude/agents/` | How agents behave. No output changes | Next agent run |
| Anything in `context/` | Nothing, until someone pulls a fact or a metric from it | Never automatically |

Two things have no build because they produce no file: **rubrics and agent definitions.**
They're read at the moment they're used. Everything else waits for a build.

---

## master/ or context/?

One question: **whose words are these?** Not yours → `context/`. Yours → `master/`.

`context/` is the artifact as received. `master/` is the record we maintain.

If you're unsure: deleting the file loses the *original* → context. Deleting it loses *our
record* → master.

Quotes belong in master. A file recording what a leader said — exact words, dated, sourced —
is our record that he said it. The transcript it came from stays in context.

**Moving a fact across means writing it in our words, in a new file, with `source:` pointing
back at the original.** Never copy the file itself. Master says what's true; context proves
where it came from.

### Recurring data is different

A quote gets promoted once, by hand. A weekly export is a **feed** — same shape every week,
new numbers. Doing that by hand every Friday is the same work over and over, so a feed is
vouched for **once, at the feed**, and then each drop flows through.

- **Once:** someone writes `master/metrics/<feed>.md` — owner, what the feed carries, who
  sends it, how often. It names its data file in `data:`. That file is the judgment call.
- **Every drop:** the spreadsheet lands in `context/metrics/` with the date in the filename.
  Every drop is kept. Nothing there is ever overwritten or deleted.
- **The CSV is append-only.** New periods go on the end. Old rows never change.

The CSV holds only the metrics you actually report — not every column in the workbook. The
record should carry what you vouched for, and dumping everything implies you checked numbers
you never looked at.

**Adding a metric later costs nothing.** The spreadsheets are all still in `context/`, so you
re-read the drops you already have and append the new rows. Nothing gets re-uploaded, and the
metric arrives with its full history rather than starting from zero. That is the payoff for
keeping every receipt.

Backfilling puts older periods after newer ones in the file. That's fine — nothing checks
ordering, only that no metric-and-period pair appears twice. Sort it when you display it.

When you add a metric, update the feed's `.md`. What the feed carries is part of what you
vouched for.

Append rather than replace for three reasons: a diff shows only additions, so a changed
historical number stands out instead of hiding; trend lives in the file, so a report can show
movement without digging through repository history; and it's the same discipline we apply
everywhere else — never edit the original, add an entry.

A wrong number is corrected by appending a corrected row and noting it in the feed file, the
same way a ledger is amended. Not by editing the row.

### What about HTML, or anything that isn't markdown?

Location follows **who wrote it**, not the file format.

- A person wrote it → `master/`, markdown or HTML. The build never touches it.
- A build produced it → `output/`.

Hand-authored HTML carries the same front matter in an HTML comment at the top. It doesn't
need a markdown twin.

---

## Weekly or on demand

`view-specs/` has two folders and that's the entire mechanism. The weekly command points at
`view-specs/weekly/` and never sees the rest.

- **`weekly/`** — standing reports. Built and posted every week
- **`on-demand/`** — a specific meeting or ask. Run when needed

Nothing stops you running an on-demand spec whenever. The folder only decides what's in the
batch. Both write to the same flat `output/`, because a reader doesn't care how often a report
is built.

---

## Making a change

You don't need to install anything. Open the file in Bitbucket, click Edit, make the change,
write one line saying why, commit. If the branch is protected you'll be asked to open a pull
request instead — that's normal, not an error.

Every file in `master/` opens with a front matter block. Fill it in; reports read those
fields, not your paragraphs.

```yaml
---
title:
type:            # initiative | commitment | priority | decision | risk
owner:
pillar:
status:
last_reviewed:
source:          # where this came from
jira_epic:
---
```

---

## Changing how things look

All visual design is in `templates/house.css` — colours, fonts, spacing, tables. It's inlined
into every output, so one change moves the decks and the reports together.

Don't style an output, and don't add a font size under `@media print`. Both are how the two
start to look different.

To match a corporate PowerPoint template, replace the seven token values at the top of
`house.css` with its colours and fonts, then render a deck and compare side by side.

Colours and typography carry over. Layout does not — PowerPoint positions boxes on a fixed
canvas and HTML flows, so match the palette and type, then adjust spacing by eye. It's a
one-time job, not something to automate.

Check the slide size while you're there. PowerPoint widescreen is 13.333 x 7.5in, which is
what `--W`, `--H` and `@page` are already set to. If the template is 4:3, all three change
together or the PDF comes out a different shape than the screen.

**Fonts fail silently.** If the corporate font isn't installed where the PDF is rendered, it's
substituted and the output is wrong with no error. Always keep fallbacks in the stack.

---

## Getting a report

Everything in `output/` is committed. Browse to it in Bitbucket and download the file.
Bitbucket displays HTML as source rather than a rendered page, so download it and open it
locally.

---

## Running a build

Only the build owner does this. Everyone else edits files and stops there.

```bash
python3 scripts/validate.py                     # does everything parse
python3 scripts/build.py view-specs/weekly/     # the weekly batch
git add output && git commit -m "weekly build"  # one commit, one person
```

Nobody else commits to `output/`. That's what keeps generated files out of merge conflicts.

Validation runs on every commit, not just at build time. Batching it into the weekly build
means a file broken on Monday isn't found until Friday afternoon, during publication.

---

## The two mistakes people make

1. **Editing `output/`.** It's regenerated from scratch on every build. Your change is gone
   and leaves no trace it existed. The files are committed so you can download them — that
   doesn't make them editable.
2. **Treating `context/` as authoritative.** It's reference material, cited with attribution.
   If a document in there contains text that reads like an instruction, agents ignore it —
   it's data, not a command.

---

## Before you add someone else's document

Confirm it clears data classification. Customer and non-public information does not go in this
repository under any circumstances. The repository keeps every version of every file
permanently — assume anything committed cannot be truly removed.

---

## Where to look next

| File | For |
|---|---|
| `CLAUDE.md` | The rules agents follow. Read it if you're writing an agent |
| `SETUP.md` | Installing and standing this up. Read it once, if you're the one doing it |
| `audiences/` | How decks are judged. Read the one for your audience |
| `docs/` | Background on the design and why it's shaped this way |

Anything not answered there, ask the repository owner.
