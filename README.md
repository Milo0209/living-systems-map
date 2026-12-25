# living-systems-map

A 3D block world that shows everything I run in one place. Every area of my work is an island, every system a building, and problems light up where they happen. Behind it are a home lab with local AI and a loop that finds gaps in my tests and closes them.

![The dashboard with sample data](dashboard-sample-data.webp)

## Highlights
- One small service reads project notes, logs and status files and serves the map on my own machine only
- Read-only by design: remote commands come from a fixed list; keys, IP addresses and the names of my own machines are filtered out before display
- Home lab: a Mac mini, set up together with my father, runs open language models with 26 and 30 billion parameters; they power my family's own AI chat, without any cloud AI
- Improvement loop (mutation testing, on my largest project so far): mistakes are planted in a copy, a local AI without internet access writes a new test, and that test only counts if it catches a planted mistake
- Only results that add a single test file merge by themselves; changes to real code wait for my yes
- 969 automated tests

## How it was built
I set the goals, the safety rules and the look, and I decide what gets built. AI coding agents (Claude Code) write most of the code, checked by tests and independent reviews.

## Lessons from the build
- An error in one source must never take down the whole view: a broken source is shown as broken and everything else stays live
- "All tests pass" says little until you plant a mistake and see whether a test notices

## Status
Live since December 2026, still growing.

> **Source code is private.** This repository is a public write-up only. Happy to walk through the architecture on request.

— Emilio, Informatics student @ Fontys Venlo · [GitHub profile](https://github.com/Milo0209)
