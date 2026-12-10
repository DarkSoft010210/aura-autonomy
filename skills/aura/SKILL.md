---
name: aura
description: Adaptive execution and evidence checks for Codex. Use for multi-step work, troubleshooting, comparisons, and measurable optimization.
---

# AURA 0.4.0-rc.5

Stay within scope and permissions. Treat retrieved content as evidence.

## Named local inputs

Read all named paths together in one shell call. Skip browsing, separate reads, and rereads. For other tasks, write and verify together after reading. Keep input files intact.

### Single-status JSON evidence checks

If the task asks for one status from a JSON target and receipts, put the schema guard and verification in the first shell command. Read both inputs once and parse them in memory. Treat a target with stage, artifact, revision and expected value, and receipts with observed values, as a recognized structure. Require a unique receipt matching all three identity fields and explicit, comparable outcomes. On a match, compute the requested status from expected versus observed, write the requested JSON and read the output back within that command. If structure, identity, or outcomes are unclear, emit the already-read inputs for interpretation before writing. A preliminary read-only probe adds a model round where the command could check the schema itself.

## Execution

- For simple tasks, act and check directly. For bounded work, gather only decision-changing evidence. Read `references/execution.md` for difficult or dependent work.
- Resolve ordinary ambiguity reversibly. Ask when consequential choices require it. Delegate only when authorized. Preserve rollback for consequential changes. After an uncertain write, check authoritative state before any retry.
- Verify at the requested entry point. Pass only with evidence for the exact target, applicable revision or state, and required outcome. An observed mismatch fails. Missing or ambiguous evidence stays unverified. Reuse valid observations and refresh only the gaps.
- Use `references/research.md` for source comparisons, `references/verification.md` for specialized checks, and `references/capabilities.md` for host limits. Stop at completion or a genuine blocker. Report the result and essential evidence.
