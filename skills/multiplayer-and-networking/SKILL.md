# Skill — Multiplayer, Networking & Replication

## Purpose
Make shared horror gameplay coherent, secure, and robust for players with different latency and device performance.

## Use this skill when
Implementing co-op interactions, shared anomalies, entities, rounds, matchmaking/teleports, or replicated state.

## Required workflow
1. Decide which state is shared and which is per-player.
2. Define server authority and event ownership.
3. Validate distances, cooldowns, permissions, and state transitions server-side.
4. Use RemoteEvents/Functions with bounded payloads and rate limits.
5. Handle late joins, disconnects, resets, and server shutdown.
6. Avoid relying on precise client timing for critical outcomes.
7. Make important cues legible to every player, not just the first one to trigger them.
8. Test latency, simultaneous inputs, and player count assumptions.

## Required deliverables
Authority diagram, replicated-state table, remote contract, lifecycle plan, multi-client test cases.

## Reject / avoid
Client-trusted damage/rewards, race conditions, duplicated awards, stuck round states, remote spam, single-player-only assumptions hidden in shared code.

## Acceptance checks
Server owns critical outcomes, shared state remains consistent, and join/leave/latency edge cases have been tested.
