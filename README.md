# THE LAST FLOOR — Horror Development Pack V2

![THE LAST FLOOR V2 concept board](references/visual-concepts/CONCEPT_BOARD_A.png)

A reference-led design, art-direction, and Roblox production toolkit for **THE LAST FLOOR**.

> **Core objective:** build a memorable 30-floor Roblox horror exploration/survival experience with its own identity. Never substitute darkness, clutter, random props, or generic monster silhouettes for deliberate design.

## V2 at a glance

- **18 specialist skills** covering creative direction, environments, floor design, anomalies, entities, pacing, lighting, VFX, audio, narrative, Roblox engineering, multiplayer, procedural variation, UI/accessibility, QA, and production control.
- **10 reusable templates** for floors, encounters, entities, anomalies, assets, reference briefs, audio, systems, playtests, and change logs.
- **2 generated visual concept boards** supplied as mood/style direction, plus selected image crops for focused visual discussion.
- A project Game Bible, reference index, production pipeline, review gates, and Fable kickoff brief.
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
the-last-floor-horror-pack-v2/
├── AGENTS.md
├── START_WITH_FABLE.md
├── README.md
├── CHANGELOG.md
├── pack.json
├── references/
│   ├── GAME_BIBLE.md
│   ├── ART_DIRECTION.md
│   ├── QUALITY_GATES.md
│   ├── REFERENCE_WORKFLOW.md
│   ├── REFERENCE_INDEX.md
│   └── visual-concepts/
├── skills/                  # 18 specialist SKILL.md files
├── templates/               # 10 production templates
├── workflows/               # end-to-end production procedures
└── examples/                # illustrative examples, not canon
```

## Install / use with Fable

1. Extract the ZIP and upload the **contents** to a new GitHub repository, or add the folder to your existing project repository.
2. Give Fable access to the repository using the connection method supported by your workspace.
3. Open `START_WITH_FABLE.md` and use its first prompt.
4. Ask Fable to read `AGENTS.md` first. It should then read the Game Bible and relevant skills before touching the Roblox project.
5. Build and validate one vertical slice before expanding content.

The skills are plain Markdown and portable. If Fable uses a dedicated skills directory, copy each skill folder there without changing its contents.

## Visual reference library — honest scope

The images included here are **AI-generated concept boards made for this pack**, not photographs, not production assets, and not precise architectural references. They communicate an initial mood direction (premium hotel-like spaces, controlled warm/cold contrast, reflective floors, strong focal composition, and restrained unease). **Important:** the generated poster artwork contains decorative/incorrect promotional copy (including claims about 100+ images and prebuilt systems). Ignore those embedded claims; the actual contents are the files listed in this README and repository. Use the images to start discussion, then gather real-world architectural/material references for actual modelling. Do not pretend the image pack contains 100+ external reference photographs.

## What this pack is — and is not

**It is:** a detailed instruction and production framework for an AI-assisted Roblox horror project.

**It is not:** a finished Roblox game, verified plugin, complete asset library, prebuilt monster set, or tested drop-in codebase. Any Roblox code generated from it must be reviewed and tested in Studio.

## Canon rule

When a design is new, label it **PROPOSAL**. It becomes canon only after the project owner explicitly approves it. Never silently turn brainstormed concepts from older chats into confirmed game lore.