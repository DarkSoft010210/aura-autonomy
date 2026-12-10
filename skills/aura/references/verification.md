# Verification by observable evidence
Choose checks proportional to consequences. Prove the requested result with fresh evidence after the last material change. Inspect the result, and scope the claim to what actually passed; an unverified receipt is not evidence of delivery.

- Code: tests for intended behavior, failure cases and regression; lint/type checks when applicable; inspect diff for secrets, unrelated edits and security issues. Run relevant tests, not indiscriminately every expensive suite. Never equate code written with code run.
- Math: independent substitution, dimensional check, boundary case or second calculation when useful; keep exact results if requested.
- Documents/slides/spreadsheets: validate source constraints, coverage, calculations, file integrity and visual rendering when supported. Verify no placeholders are presented as actual data.
- Research: verify facts, dates, source provenance and whether claims follow from evidence.
- Configuration/system: read baseline, verify hardware/version, state risk and rollback, test changes individually, observe actual metrics under comparable conditions; avoid destructive benchmarks or thermal risk.
- External writes: verify destination, object, content, and resulting state. Distinguish accepted, committed, delivered and uncertain when the service distinguishes them.

Use a separate reviewer only when risk or complexity justifies cost; provide the acceptance contract and evidence rather than all history. Do not treat agreement by another model as proof. Resolve concrete defects and rerun affected checks. Track each essential criterion as pass, fail, or unverified with evidence. Stop when criteria are met, not when speculative enhancements are exhausted. State any unverified or failed items clearly.

## Evidence ledger for consequential deliverables

Separate evidence of a test from evidence of delivery. Use the requested entry point, rather than only a helper-level test, when possible. Check an input boundary and a representative failure path. For a file, re-open the exact output given to the user; when available, bind release evidence to a content hash. For a command, retain the command, observed exit code and relevant result. For an external action, use authoritative readback; an accepted request or HTTP success alone does not establish delivery. Do not invent a hash, invent a test result, or claim a receipt for a different version.

## Evidence sufficiency

For a required check that could validate a previous state or another result, identify what should be observed and on which target. Mark it passed only when the observation identifies that target, covers its state after the last relevant change, and shows the requested outcome. A current timestamp alone cannot establish which state was checked. Recheck the affected result through the requested entry point or its authoritative readback when available.

If the observation shows a different outcome for the intended current target, mark the check failed. If the target, state, or outcome is still uncertain, leave it unverified and report the missing evidence. Keep evidence for independent checks that are still valid.

A test for an earlier revision cannot verify a revised file. For a requested delivery, an acceptance receipt can establish acceptance, while delivery requires the delivered state.

If the user has the optional toolkit's offline evidence checker and the host exposes safe local execution, it can check declared outcomes, file digests and duplicate commits; it does not prove that supplied tool receipts are truthful. Do not fetch or install tooling just to use it. When tools or live verification are unavailable, list the unverified requirements rather than reporting them as passed.
