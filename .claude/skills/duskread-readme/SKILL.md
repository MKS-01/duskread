---
name: duskread-readme
description: Use when README.md needs to catch up with the app — a new feature
  shipped, a module moved, a dependency or SDK level changed, or the README
  simply describes something the code no longer does. Covers what belongs in
  the README versus architecture.md, the landing page and CLAUDE.md, the
  section-by-section rules, the voice it is written in, and the facts to
  re-derive from source rather than trust. Load it before editing README.md.
---

# Updating the DuskRead README

The README is the **prose front door**: what the app is for, what it does,
how to run it. It is not a spec, not a module map, and not a changelog. Every
paragraph should still make sense to someone who will never open the code.

## The four documents, and the line between them

| File | Answers | Never carries |
| --- | --- | --- |
| `README.md` | What is this, why would I use it, how do I run it | Class names, flow diagrams, schemas, token tables |
| `docs/architecture.md` | How the pieces connect — Notion schema, on-device storage, the end-to-end flows, invariants | Sales prose |
| https://mksbrew.dev/hacks/duskread/ (source in the separate `mksbrew` repo) | What it looks like and every value behind it | Code paths, TODOs |
| `CLAUDE.md` | How to work in the repo — Gradle task names, lint rules, conventions | Feature description |

So: a new feature earns **a paragraph** in the README and **a flow** in
`docs/architecture.md`. If the README edit is starting to want a table of
fields or a sequence of steps, it belongs in the architecture doc, and the
README links to it. `CLAUDE.md` is explicit that the README describes how the
app is put together and must not be restated there — the reverse holds too.

## Sections, and what each is allowed to say

The order is fixed. Don't add top-level sections; fit new material into these.
**What it does comes before Getting started**: a public README is read first
by someone deciding whether to care, and install steps are no use to them
yet. Only the masthead and the opening scene come before both.

```
masthead        mark, name, standfirst, linked badges, a one-line row of
                jump links, the monochrome sub-line
opening scene   two or three sentences, not a paragraph — the pitch, not the
                tour
What it does    one bold-lead bullet per pillar, not a ### and a paragraph
                each — this is a public README, not the landing page
Getting started clone + installDebug, the requirements table, the collapsed
                "other three targets" block
How it's built  one paragraph of prose (stack + platform caveats folded in),
                the lint commands, then a line linking the design system and
                a line linking docs/architecture.md — no subheadings
Licence         MIT, then a one-line footer sub saying this is a personal
                project built for learning and its own author's use
```

**There is no Contributing section.** It existed, briefly — a "what to run
before touching the code" note plus the verify commands — and was cut
outright rather than kept solicitation-free, because a heading titled
*Contributing* reads as an invitation no matter how the prose under it is
worded. What it's for instead is one `<sub>` line in the footer, beside
"Built agent-first with Claude Code": a plain statement, not a pitch. If the
verify commands are worth keeping somewhere, `CLAUDE.md` is where they
belong — this is not a section to bring back.

**The opening line is the piece to protect.** A short, plain sentence or
two — what lands in the list, then what reading looks like. Not a scene to
walk through; a public README gets read by someone deciding in five seconds
whether to keep scrolling. A new feature joins it only if it changes what the
app fundamentally is. Almost nothing does; it goes in *What it does* instead.

**What it does** is the pillar list from `CLAUDE.md` — saved links and feeds
(`links/`), readback (`reader/`), summaries (`summary/`), the focus timer
(`pomodoro/`) — as a flat list of bold-lead bullets, one or two sentences
each. Each bullet leads with the decision, not the mechanism — "**The grant
persists.**", not "Uses SAF" — and anything that needs a third sentence to
explain probably belongs in `docs/architecture.md` with a link back instead.

**Tech stack** is one paragraph of prose with inline links, not a
dependency list. Adding a library means adding a clause, or replacing one.
Drop the clause when the dependency goes. It was a table once, with a row per
layer: it read as filler — a column of one-word labels, and a "Build" row
whose third cell was empty — and every version in it had to be found twice.

## Facts to re-derive, never to trust

The README states numbers that drift. Check each against source before
leaving them as they are:

```bash
grep -nE 'app|agp|android-(min|target|compile)Sdk|kotlin|composeMultiplatform|ktor' gradle/libs.versions.toml
grep -n distributionUrl gradle/wrapper/gradle-wrapper.properties
grep -rn jvmToolchain --include=build.gradle.kts .
```

- **Requirements table** — JDK, `minSdk`/compile/target, the Gradle version.
- **Tech stack paragraph** — Compose Multiplatform, Kotlin and Ktor versions.
- **Badges** — the `Android 12+` badge tracks `android-minSdk`.
- **"No tests yet."** — still true while `commonTest` has no sources
  (`CLAUDE.md`); if that changes, this line and `CLAUDE.md` change together.
- **Module names in prose** — the pillars map to real directories under
  `composeApp/src/commonMain/kotlin/dev/mks/duskread/`. `ls` it; a package
  present there and absent from the README is the usual reason to be editing.
- **Every link resolves** — relative paths (`docs/architecture.md`,
  `docs/media/duskread-mark.svg`, `LICENSE`) and the anchor
  `#platform-support`.

## Voice

Same house style as the code comments (`CLAUDE.md`):

- **British spelling in prose** — colour, summarised, behaviour, licence.
- Second person, present tense, plain declaratives. No "seamlessly",
  no "powerful", no "simply works", no exclamation marks.
- Bold leads a bullet; it does not sprinkle mid-sentence.
- Say what was decided and why it was decided that way. The README's whole
  register is a person explaining their own tool, not a product page.
- Hard-wrap only where the file already does — the "How it's built" prose is
  wrapped near 80 columns, the *What it does* paragraphs are single long
  lines. Match the block you are editing rather than reflowing it.

## Finishing

```bash
grep -oE '\]\([^)h#][^)]*\)' README.md | tr -d '])(' | while read -r p; do
  [ -e "${p%%#*}" ] || echo "broken: $p"; done
```

Then read the diff top to bottom as prose. A README change is finished when
the file still reads as one voice — not when the new sentence is factually
correct in isolation.

Commit with a sentence-case imperative subject, no `docs:` prefix
(`CLAUDE.md`) — e.g. "Bring the README in line with Notion sync".
