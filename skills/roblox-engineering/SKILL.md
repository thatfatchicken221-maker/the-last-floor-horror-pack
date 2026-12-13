# Skill — Roblox Engineering & Luau Architecture

## Purpose
Implement maintainable, secure, debuggable Roblox systems that fit the existing project architecture.

## Use this skill when
Creating gameplay code, modules, interaction systems, state machines, data handling, UI logic, or refactoring Luau.

## Required workflow
1. Inspect existing code style, hierarchy, remotes, modules, and dependencies.
2. Define module responsibilities and data flow before coding.
3. Keep shared configuration separate from runtime state.
4. Validate important actions on the server; never trust client-supplied rewards or outcomes.
5. Add lifecycle handling for spawn, death, reset, leave, and round shutdown.
6. Use clear types, names, comments for non-obvious logic, and defensive checks.
7. Add logging that helps debugging without flooding Output.
8. Test success, failure, repeated calls, and malformed input.

## Required deliverables
System spec, file/module plan, implementation, test plan, known limitations, rollback notes.

## Reject / avoid
Monolithic scripts, arbitrary WaitForChild timeouts with no handling, client-authoritative state, unvalidated remotes, hidden global dependencies, unsupported APIs guessed from memory.

## Acceptance checks
Code fits the project conventions, handles lifecycle and invalid input, has no unexplained errors, and is tested in Studio.
