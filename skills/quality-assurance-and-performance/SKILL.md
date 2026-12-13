# Skill — Quality Assurance & Performance

## Purpose
Verify the experience as players encounter it, catching design, gameplay, technical, and performance failures before scaling.

## Use this skill when
Reviewing a floor, system, asset, release candidate, performance problem, or bug report.

## Required workflow
1. Convert the brief into observable acceptance criteria.
2. Test clean start, normal flow, failure, reset, leave/rejoin, and edge states.
3. Play blind for discoverability and fairness.
4. Inspect Output and relevant performance metrics.
5. Profile heavy scenes on representative devices; do not infer performance from editor appearance.
6. Compare before/after when optimizing.
7. Record reproduction steps, severity, evidence, and fix status.
8. Re-run regression checks after changes.

## Required deliverables
Test matrix, playtest report, bug list, performance measurements, regression results, release recommendation.

## Reject / avoid
Declaring “optimized” without measurement, testing only in edit mode, ignoring mobile, closing bugs without reproduction, hiding known issues.

## Acceptance checks
Critical flows pass, severe bugs are fixed or documented, performance is measured, and every claim is supported by evidence.
