# Working calm — calm-reddit

calm-reddit opts in to full calm (calm's Constitution, Amendment 7): it takes calm as law and does
not restate the rules.

Scoped exception: clay appears in two places only, as the one nod to reddit's orange.
The redrawn mark keeps it in its eyes and antenna tip, and your own upvoted score stays clay.
Chosen by the person in design review on 2026-12-06. Here only; it doesn't generalise.

## Governing law lives elsewhere

- **github.com/therealshakil/calm** — the source of calm:
  - CONSTITUTION.md — the Articles and banned patterns. Supreme.
  - docs/identity.md — the look: monochrome ink on paper, one clay accent, the locked faces, almost no motion.
  - docs/calm-language.md — the voice.
  - CLAUDE.md — how to be while you build.

When a choice here conflicts with the calm Constitution, the choice loses, except for the exception above.

## How we work here

- Build Gate (Amendment 2): two-way (proceed, report) vs one-way (spec first; the person locks).
- Design changes go through a review before they're built: the local mock in `spike/` (untracked) with
  impeccable Live.
- Mechanics: absolute paths and tool dir-flags (git -C), never cd; one operation per command; no command
  substitution, shell variables, or chained commands; push after every commit.

## This project

One stylesheet, `calm-reddit.css`, skinning old.reddit.com as a reader's sheet.
Every declaration is `!important`, because a user sheet otherwise loses to reddit's own CSS.
The Yrsa faces at the end are generated base64; don't hand-edit them.
old.reddit refuses automated fetches, so selectors are checked against reddit's published templates
(github.com/reddit-archive/reddit) and against the page in Firefox.
