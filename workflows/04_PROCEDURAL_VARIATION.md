# Workflow 04 — Safe Procedural Variation

1. Define a curated library of manually reviewed modules.
2. Specify module connections, bounds, entry/exit compatibility, tags, and gameplay roles.
3. Define constraints for route connectivity, landmark spacing, threat fairness, difficulty, and repetition.
4. Use reproducible seeds during testing and log the seed on failures.
5. Validate the full generated layout before starting the run.
6. Provide a known-good fallback if generation fails.
7. Test edge cases and a large sample of seeds; do not treat one successful seed as proof.
8. Review visual composition, not only connectivity.
