# THE LAST FLOOR — Horror Development Pack V2

A reference-led design, art-direction, and Roblox production toolkit for **THE LAST FLOOR**.

> **Core objective:** build a memorable 30-floor Roblox horror exploration/survival experience with its own identity. Never substitute darkness, clutter, random props, or generic monster silhouettes for deliberate design.

## V2 at a glance

- **18 specialist skills** covering creative direction, environments, floor design, anomalies, entities, pacing, lighting, VFX, audio, narrative, Roblox engineering, multiplayer, procedural variation, UI/accessibility, QA, and production control.
- **10 reusable templates** for floors, encounters, entities, anomalies, assets, reference briefs, audio, systems, playtests, and change logs.
- **5 end-to-end workflows** for project audit, reference-to-asset production, a one-floor vertical slice, controlled procedural variation, and release review.
- A project Game Bible, reference index, quality gates, Fable kickoff brief, examples, and manifest.
- Explicit separation of confirmed project facts from unapproved proposals.

## Confirmed project direction

| Item | Confirmed direction |
|---|---|
| Project | THE LAST FLOOR |
| Platform | Roblox |
| Genre | Horror, exploration, survival |
| Structure | 30-floor experience |
| Broad inspirations | *DOORS* and *Exit 8* as high-level inspiration only |
| Core ingredients | Exploration, anomalies, entities, encounters, survival |
| Quality target | Deliberate, polished, art-directed environments and gameplay |
| Main rejection criterion | Generic AI-looking rooms, assets, entities, and repetitive layouts |

Specific lore, floor order, entity names, endings, player count, and secret-floor concepts remain **unconfirmed** unless the project owner approves them.

## Repository map

```text
.
├── AGENTS.md
├── START_WITH_FABLE.md
├── README.md
├── CHANGELOG.md
├── pack.json
├── examples/                # illustrative examples, not canon
├── references/              # Game Bible, art direction, quality gates, workflows
├── skills/                  # 18 specialist SKILL.md files
├── templates/               # 10 production templates
└── workflows/               # 5 end-to-end production procedures
```

## Install / use with Fable

1. Connect this GitHub repository to the workspace or agent that will work on the Roblox project.
2. Open `START_WITH_FABLE.md` and use its first prompt.
3. Ask Fable to read `AGENTS.md` first. It should then read the Game Bible and relevant skills before touching the Roblox project.
4. Build and validate one vertical slice before expanding content.

The skills are plain Markdown and portable. If Fable uses a dedicated skills directory, copy each skill folder there without changing its contents.

## Visual concept images

Two generated master concept-board PNGs (`CONCEPT_BOARD_A.png` and `CONCEPT_BOARD_B.png`) are committed under `references/visual-concepts/`. The full V2 ZIP also contains three focused crop variants that are not committed here. The reference index and folder README explain their scope and limitations.

The images are AI-generated mood concepts, not photographs, production assets, construction drawings, or precise modelling references. Ignore promotional text embedded in the poster artwork; it may contain incorrect placeholder claims. For actual modelling, gather credible real-world architectural and material references and record sources and usage notes.

## What this pack is — and is not

**It is:** a detailed instruction and production framework for an AI-assisted Roblox horror project.

**It is not:** a finished Roblox game, verified plugin, complete asset library, prebuilt monster set, or tested drop-in codebase. Any Roblox code generated from it must be reviewed and tested in Studio.

## Canon rule

When a design is new, label it **PROPOSAL**. It becomes canon only after the project owner explicitly approves it. Never silently turn brainstormed concepts from older chats into confirmed game lore.
