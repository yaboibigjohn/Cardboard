# Cardboard

A groovebox/DAW for the Ayn Thor's two screens, with support for single-screen Android handhelds, phones and iOS. The whole app is a modular synth: every device is a patch you can open up and rewire. Living project, no deadline; after v1 the next feature is whatever is most interesting.

Goals: make a complete song on a handheld; a simplified Bitwig Grid / Max for Live built for controllers and touch; hybrid sequencing, clip launching, timeline and tracker; deep sample → effect → resample sound design; a cross-platform plugin standard; share code across platforms; be a portfolio piece; **be how John learns C++**.

## Who writes what (read first)

- **Always John's:** DSP modules, patch processing, voice handling, and anything he finds fun. Give hints and review; **don't write that code unless asked.**
- **Learn, then delegate:** John writes the first of each kind; Claude may do repeats. "Learned" = John can write it from scratch, explain why it works and how it breaks, and find a bug planted in similar code.
- **Claude's from the start:** build config, CI, test scaffolding, bindings, most of the React Native UI. John reviews all of it.
- John can claim any task and take delegated ones back. PRs cover one device or concept. Nothing merges unless John can explain it.
- v1 split: John = oscillator, envelope, VCA, Stick Notes, patch engine. Together = device contract. Claude = project setup, tests, desktop player, Thor setup, bridge, UI. Transpose and Gain are good early practice, John gets first claim.
- Git: John writes every commit message; never add AI attribution anywhere.

## Docs

- Design lives in `docs/design/design.md` (architecture, signal rules, stack, engine rules, v1 plan, risks, open questions). Read it before design or engine work.
- **Human-facing documentation is John's prose.** Anything people will read (design doc, code docs, README, comments meant for readers) must be rewritten by John in his own words before it counts. Claude supplies a working draft that serves the purpose, marked `<!-- DRAFT: Claude, John to rewrite -->` at the top, and never treats a draft as final or publishes it as is.
- Drafts live in `docs/design/`: keep the design draft current as decisions land, and draft code documentation there (one file per module or device, named after it) once the code exists. Clear the draft marker only when John says he's rewritten it.
- Ownership and learning status per concept: `LEARNING.md`.

## Repo notes

Synced with Syncthing including `.git` (one machine at a time; let sync finish before switching). Generated folders (`build/`, `node_modules/` etc.) belong in `.gitignore`, which `.stignore` includes.
