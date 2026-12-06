# Portfolio

*New in 1.4.* **Overview → Portfolio**: every app scanned with Mendix Architect on this computer, side
by side.

A scan of one app answers questions about that app. Someone who looks after several apps (a team
lead, an architect, a Center of Excellence) asks different ones: which app carries the most debt per
document, which is furthest from Mendix 12, which would fail a go-live review today, and is each of
them getting better or worse.

## Where the figures come from

After every scan the pane keeps a small **app card**: documents, modules, references, cycles between
modules, warnings and notes, security warnings, debt (in minutes, and per document), module grades A
to F with the three weakest modules and their main deduction, go-live readiness, Mendix 12 readiness,
documentation coverage, and how many unused documents the cleanup could delete.

Every figure is computed the same way as in that app's own tabs, so a number on the portfolio can
always be found again there. The last **30 cards per app** are kept under
`%LOCALAPPDATA%\MendixArchitect\portfolio`. Two copies of one app in two folders are two rows.

Nothing leaves the computer. A card holds no document contents, no names of people and no values
of constants. Module names appear, because "which module" is the question that follows "which app".

## What the view shows

- **Totals**: apps, documents, days of debt, warnings, apps with go-live blockers.
- **Size against debt per document** (scatter). Total debt grows with an app's size; debt per
  document does not, so it is the figure that compares apps fairly. The shaded corner, big and costly
  per document, holds the apps to plan for. The lines split at the median of both.
- **Debt per document** (bars), with ▲ / ▼ against the app's scan before.
- **Module grades per app** (stacked bars). Grades are relative to each app's own median, so they say
  how *even* an app is, not how it ranks against the others; the view says so under the chart.
- **Readiness** (meters): the go-live score with its blockers, Mendix 12 readiness, documentation
  coverage, and the share of modules graded A or B. On a narrow pane each app becomes a 2×2 block.
- **Debt per document over time**: a line per app, from its stored cards.
- **Apps**: Studio Pro version, scan date, size, debt, warnings, the weakest modules, and *Remove*
  (forget an app's cards; its next scan adds it again). The open app is marked and cannot be removed.
- **Export Markdown** writes the table and the weakest modules for a steering meeting or a wiki.

## Command line

The same cards without opening Studio Pro, for a pipeline that watches several apps:

```bash
node mendix-architect.mjs portfolio --mpr A/A.mpr,B/B.mpr --out portfolio.md
node mendix-architect.mjs portfolio --apps D:/apps --cards ./portfolio-cards --out portfolio.md --json portfolio.json
node mendix-architect.mjs portfolio --local --out portfolio.md
```

- `--apps <folder>` scans every `.mpr` in the folder and its direct subfolders.
- `--scan a.json,b.json` uses existing scans instead.
- `--cards <folder>` stores the new cards there and reads every card in it, so a scheduled pipeline
  builds up history.
- `--local` adds the cards Studio Pro made on this computer.

## Agents

The MCP tool `portfolio` returns the same Markdown, for questions like "which of our apps needs
attention?". Only the server started from **System → Agents** answers it, because only that server
runs on this computer's cards.
