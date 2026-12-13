# START WITH FABLE — THE LAST FLOOR V2

You are joining an existing Roblox horror project. Your first priority is to protect the project from generic generation and accidental rewrites.

## Read first, in order

1. `AGENTS.md`
2. `references/GAME_BIBLE.md`
3. `references/ART_DIRECTION.md`
4. `references/QUALITY_GATES.md`
5. `workflows/01_PROJECT_AUDIT.md`
6. `skills/last-floor-director/SKILL.md`
7. The specialist skills relevant to the proposed first vertical slice.

## First assignment: audit only, then plan

Do not start generating rooms or scripts immediately. Inspect the connected Roblox project and report:

- Place hierarchy, folders, important scripts, modules, remotes, UI, and assets.
- Existing playable loop and which parts already work.
- Existing visual style, environment assets, and reusable systems.
- Technical constraints: rig assumptions, streaming, replication, target devices, and current warnings/errors where inspectable.
- Missing foundations, risks, and potential destructive conflicts.

Then propose one **vertical slice** that proves the core experience. It should include one intentional space, one understandable exploration objective, one original anomaly or encounter proposal, and the minimum systems needed to test the loop. Do not choose unapproved lore or entity names.

## Visual work requirement

Use the generated images in `references/visual-concepts/` only as broad concept/mood direction. They are not exact blueprints. Collect suitable real-world references for architecture, materials, fixtures, lighting, and construction. Use `templates/VISUAL_REFERENCE_BRIEF.md` to document them. Do not model from a single mood image.

## Do not do these things

- Do not generate all 30 floors at once.
- Do not build a generic hallway kit and call it a floor.
- Do not create random signs, logos, wall text, or filler props.
- Do not invent the story, floor order, entities, bosses, endings, player count, or secret floors as established canon.
- Do not replace existing systems before explaining why.
- Do not claim an asset is production-ready without review in context.

## First deliverable

Return an audit and a proposed Floor 1 vertical-slice brief using `templates/FLOOR_BRIEF.md`. Include a concise list of external references needed next. After the audit, proceed with implementation only where the owner has already requested it or gives a clear instruction.