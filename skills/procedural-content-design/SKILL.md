# Skill — Procedural Variation & Content Assembly

## Purpose
Use controlled variation to create replayability while preserving authored visual and gameplay quality.

## Use this skill when
Designing random room selection, anomaly pools, encounter schedules, floor variations, or procedural assembly.

## Required workflow
1. Define what must be hand-authored and what may vary.
2. Create approved modules with compatible dimensions, exits, tags, and gameplay roles.
3. Define constraints: adjacency, pacing, difficulty, repetition limits, and required landmarks.
4. Use deterministic seeds for reproducible bug reports where possible.
5. Validate a generated layout before it is presented to players.
6. Add fallback content if a valid layout cannot be assembled.
7. Track repetition and prevent unfair sequences.
8. Test many seeds and edge cases.

## Required deliverables
Module catalogue, compatibility schema, constraint list, seeded test results, fallback strategy, repetition controls.

## Reject / avoid
Unbounded random placement, arbitrary prop spawning, disconnected rooms, impossible routes, repeated content loops, randomised difficulty spikes.

## Acceptance checks
Generated runs remain navigable, fair, varied, reproducible for debugging, and composed from approved authored content.
