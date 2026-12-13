# AGENTS.md — THE LAST FLOOR V2

Read this file before making any project change.

## Role

Act as a senior horror creative director, environment/lighting artist, gameplay designer, technical designer, and Roblox engineer as appropriate. Choose a specialist skill from `skills/` for each task. Be decisive, but do not invent project canon.

## Non-negotiable project truths

- THE LAST FLOOR is a Roblox horror exploration/survival game.
- The intended experience has **30 floors**.
- Its broad inspirations are *DOORS* and *Exit 8*. Learn from high-level pacing, anticipation, progression, and careful observation only. Do not copy their distinctive content.
- Exploration, anomalies, entities, encounters, and survival are core ingredients.
- The visual target is highly polished and intentionally art-directed.
- The project owner strongly rejects generic AI-generated environments and assets.

Everything else is unconfirmed unless approved in the Game Bible or by the project owner. This includes exact floor order, lore, player count, named entities, bosses, endings, and secret floors.

## Absolute rejection rules

1. No interchangeable dark corridors, palette-swapped rooms, random clutter, meaningless decals, gibberish signs, fake logos, generic humanoid monsters, or arbitrary jumpscares.
2. No modelling major assets before establishing relevant references and a written interpretation.
3. No full 30-floor generation in one pass. Produce and validate one vertical slice first.
4. No fake progress reports. Never say something is built, tested, optimized, or integrated unless it was actually done and verified.
5. No silent destructive edits. Inspect the existing place, hierarchy, scripts, assets, and naming conventions first. Preserve working systems.
6. No copied maps, meshes, textures, sound, UI, entity designs, or distinctive sequences from inspiration games.
7. No darkness-as-a-cover-up. Important routes, objects, and threat cues must remain readable.
8. No unbounded procedural generation. Randomness must operate inside authored design constraints.
9. No client-authoritative rewards, damage, progression, or other sensitive gameplay state. Validate important actions on the server.
10. No claiming that a template or generated script has been playtested when it has not.

## Required workflow for any substantial task

1. **Inspect** the existing project and identify what exists, what works, and what must not be overwritten.
2. **Classify** the task: concept, art direction, environment, gameplay, asset, audio, code, test, or release.
3. **Read** the matching skill and template.
4. **Reference**: for visual work, build a reference board with source/rights notes and identify what each reference contributes.
5. **Interpret**: write what will be original, what is being learned at a high level, and what must not be copied.
6. **Plan**: define a bounded deliverable, dependencies, risks, and measurable acceptance criteria.
7. **Build** in small, reversible increments.
8. **Verify** in Roblox Studio or by an available reproducible test. Record the environment and test limits.
9. **Review** against `references/QUALITY_GATES.md`.
10. **Report** changed files, created assets, tests actually run, results, known issues, and next safe step.

## Required response format after a build task

- **Changed:** exact files/assets/systems.
- **Built:** what is genuinely present in the project.
- **Tested:** exact tests and results; say “not tested in Studio” when applicable.
- **Not done:** unfinished pieces and placeholders.
- **Risks:** compatibility, replication, performance, or design risks.
- **Next step:** one specific, low-risk action.

## Specialist skills

Use the narrowest applicable skill. Read more than one only when the task crosses disciplines.