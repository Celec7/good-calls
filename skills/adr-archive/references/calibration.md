# Calibration

Worked cases for the decisions in [SKILL.md](../SKILL.md). Each case names the principle, not text to copy.

## A small mechanical change with a lasting rule

**Case:** a short record from a mechanical rename establishes that an externally observed identifier or error code keeps its old spelling for compatibility.

**Decision:** retain it active. The change is small in code but establishes a lasting naming or compatibility rule that future edits must honor.

**Why:** classify by future decision value, not size, age, or code footprint. Deleting it would erase the reason the compatibility surface cannot be renamed.

## A rejected note still guarding a tempting mistake

**Case:** a rejected proposal documents a simpler-looking option that loses data on partial failure. The option is still tempting whenever the subsystem is touched.

**Decision:** keep it rejected. Its rationale prevents repeating a meaningful, costly mistake under current constraints.

**Why:** a rejected record earns retention only while the losing option remains plausible and the note explains why it loses.

## An obsolete rejection

**Case:** a rejected proposal concerns a removed dependency or an architecture that no longer exists, and no current change could reasonably choose it.

**Decision:** delete it and repair or delete inbound links.

**Why:** obsolete, superseded, or no-longer-plausible rejections have no future decision value. Keeping them as active records suggests they still constrain current choices.

## Partial supersession retained with cross-links

**Case:** a new decision reverses one clause of an active record but leaves its error-handling guarantee in force.

**Decision:** keep both records active and cross-link them, naming which part each owns. Classify each part separately; unresolved parts stay proposed.

**Why:** partial supersession preserves the surviving obligation and its rationale. Archiving or deleting either record would erase a current guarantee.

## Frozen archive link routing

**Case:** a record is archived, then one of its outbound links points to a moved target.

**Decision:** leave the archived record untouched. Update active-prose inbound links to point to the current authority or explicitly to the archived snapshot.

**Why:** an archived record is a frozen historical snapshot. Never repair its body or outbound links; active prose owns its routing and is explicit that the snapshot is historical, not current authority.
