# Anomaly Specification — [Working Name]

**Status:** PROPOSAL / PROTOTYPE / APPROVED

## Baseline scene
Describe the normal state before the anomaly appears.

## Change
- What changes?
- Where is it located?
- Is it static, animated, audio-only, or state-based?
- Can it be detected at ordinary player distance?

## Player decision
- What should the player infer?
- What action is expected?
- What information makes the action fair?
- What happens if they are correct / incorrect?

## Fairness controls
- False-positive risks:
- Visibility/audio constraints:
- Lighting constraints:
- Accessibility alternative:
- Repeat exposure and learning:

## Implementation notes
- State owner:
- Spawn/cleanup:
- Replication:
- Deterministic seed / replay reproduction:

## Test
- [ ] Blind players notice the change.
- [ ] Players can explain what changed.
- [ ] The response rule is consistent.
- [ ] No cheap or unavoidable punishment.
