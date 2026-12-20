---
name: adr-archive
description: Use when the user asks to audit, prune, consolidate, or archive historical architecture decision records (ADRs).
disable-model-invocation: true
---

# Archive Architecture Decision Records

This skill is guidance, not a script. Audit and prune the active decision corpus without erasing historical rationale that can still guide work. Judge every record by future decision value; word count, age, and code footprint are not archival criteria.

## When not to use

- Authoring, proposing, or advancing an active decision record. Use [adr](../adr/SKILL.md).
- Establishing or revising project ADR conventions. Use [adr-setup](../adr-setup/SKILL.md).
- General documentation cleanup or website maintenance. Use [canonical-docs](../canonical-docs/SKILL.md).

## Inputs and authorization

- **Required:** an explicit user request to audit, consolidate, or archive decision records, and an inspected scope of records.
- **Authorization:** this user-invoked skill authorizes pruning, archiving, and link updates within the requested scope. It does not authorize altering current active architectural decisions.

## Method

Audit active decision records under `docs/agents/notes/` (or the project's ADR directory) against current code, tests, and documentation.

### Classify implemented records

Classify implemented records by future decision value, not size, age, or code footprint. Retain lasting naming, compatibility, or ownership rules even from small mechanical changes; keep records whose rationale, alternatives, negative guarantees, wire contracts, or reintroduction conditions continue to guide future changes. Delete only records with no future decision value and repair or delete their inbound links. Archive historical decisions that are complete and unlikely to guide future work to `docs/agents/notes/archived/`.

### Handle proposed and rejected records

- **Never archive a proposal:** keep live proposals under `proposed/`. If a proposal is no longer pursued, move it to `docs/agents/notes/rejected/` and append a one-line explanation to the status line: `**Status:** rejected: <concise reason>`.
- **Retain rejections with lasting value:** keep a rejected record only when the losing option remains a tempting, meaningful mistake and the note explains why it loses. Delete obsolete, superseded, or no-longer-plausible rejections and repair or delete their inbound links.

### Consolidate superseded records

- **Full supersession:** ensure the successor preserves every unique proposition, rationale, alternative, and constraint from the older record; repair all inbound links to target the successor; archive or remove the superseded record in the same change.
- **Partial supersession:** retain and cross-link both records, stating which part each owns. Do not archive or delete either while any part remains active.

### Frozen archive semantics

Once archived, never edit the record's body, translation, formatting, or outbound links. Active-prose inbound links point to current authority or explicitly to the archived snapshot, which is historical and not current authority. Do not claim archived outbound links are valid.

## Validate and report

- Report records deleted, retained active, rejected kept or deleted, archived, and genuinely borderline cases with their word count and chosen outcome.
- Report inbound-link status and do not claim archived outbound links are valid.

## References

- [Calibration](references/calibration.md)
