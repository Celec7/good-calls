# Removal checklist

Detailed probes for the decisions in [SKILL.md](../SKILL.md). A survey is not implementation permission; a deliberate keep is a valid result.

## Candidate evidence

Start from a concrete burden: duplicated rules, synchronized copies of one fact, repeated internal knowledge at call sites, unused extension machinery, or obsolete companions. File length and aesthetic discomfort are clues, not evidence. Prefer a few well-supported candidates over a deletion count.

## Complete effect path

Trace producer to transformation to consumer end to end:

- Search exact symbols, property reads and writes, discriminants, config keys, package names, and both `.method(` and `method(` forms.
- Check configuration, dynamic loading, plugin registries, external contracts, persisted data, and migrations. A search miss does not prove absence.
- Tests and fixtures may be the only visible consumer of a required public guarantee, or may preserve obsolete structure. Tests, declarations, and fixtures are not proof of a production consumer.
- Public extension paths may intentionally have no in-repo caller. Judge against actual needs and current decisions.

## Consumer-action distinctions

Ask whether a distinction changes what a consumer does. If two states, flags, or branches lead to the same consumer action, the distinction may be removable. If a consumer acts differently on the distinction, preserve it and name the consequence.

## Smaller explicit promises

A smaller explicit promise can remove a subsystem. When it does, name the capability given up and the machinery deleted, then confirm the owner and consumers accept the narrower promise. Do not silently narrow a contract.

## Authoritative value at use

A consumer may read the authoritative value when needed instead of synchronizing a copy. Duplicated state needs a sync path; a read at use does not. Prefer removing the copy and its invalidation over perfecting the synchronization.

## Composition versus policy

Separate composition (wiring, ordering, adaptation) from policy (decisions, rules, authorization). Merging composition into a policy owner or vice versa hides one purpose behind the other. Remove the layer only when its purpose no longer exists or the owner already holds it.

## Replacement mismatch checks

When replacing owned code with a standard library, platform, or installed dependency:

- Search the standard library, platform, and existing dependencies first.
- Identify the exact implementation and tests deleted plus residual glue; a small adapter still counts.
- Exercise likely mismatches: truncation, cancellation, cleanup, config boundaries, and platform packaging.
- Reject a replacement that loses a contract or leaves equal complexity.

## Full versus partial supersession

- Full: every unique proposition of the old owner is preserved in the new owner. Consolidate only then.
- Partial: keep both current and cross-linked. Removing one implementation does not erase a surviving compatibility obligation or justify deleting its rationale.

## Calibration cases

### A wrapper that earns its place

Callers rely on a transaction wrapper for cleanup and rollback. An installed helper covers commit but not rollback or cleanup. Removing the wrapper moves the missing guarantees into every caller and adds residual glue; reject the replacement even though line count drops.

### A distinction with no consumer action

Two configuration branches emit the same result and no consumer inspects which branch ran. The distinction is removable; keep one branch and delete its tests and docs.

### A smaller explicit promise

An owner offers a batch operation with partial-success reporting and retry state. Consumers only ever need all-or-nothing. A smaller explicit promise removes the retry state, partial reporting, and their tests; name the lost partial-success capability before cutting it.
