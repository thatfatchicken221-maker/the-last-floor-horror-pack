# Skill — Anomaly & Observation Design

## Purpose
Create observation-based abnormalities that reward attention and support clear player decisions.

## Use this skill when
Designing anomaly rules, detection tasks, environmental changes, or replayable observation encounters.

## Required workflow
1. Start from a normal baseline scene.
2. Define one anomaly hypothesis and what changes.
3. Decide what player observation reveals it; do not rely on pixel hunting.
4. Ensure the anomaly is detectable at normal gameplay distance and lighting.
5. Define player decision, response, and consequence.
6. Create false-positive controls so harmless detail is not misleading.
7. Test with blind players and measure recognition consistency.
8. Add variants only when the base rule is understood.

## Required deliverables
Anomaly spec, normal/anomalous state comparison, detection cue, player decision, consequence, fairness test.

## Reject / avoid
Unnoticeable changes, inconsistent rules, arbitrary punishment, requiring perfect eyesight, random visual noise, copied Exit 8 anomalies.

## Acceptance checks
A player can explain what changed, why it matters, and what action the rule expects without needing external hints.
