# Writing quality

Worked cases for the documentation decisions in [SKILL.md](../SKILL.md). Find the principle, not text to copy.

## An unexecuted operation claim

**Weak:** "Running the command with `--strict` rejects warnings by default." The author inferred it from the option name or a neighboring component.

**Better:** run the command on the current checkout, record the actual default and observed output, and write that. If the command cannot be run, delete the claim or name the verification owner and the gap.

**Why:** documented commands, snippets, and defaults are claims about current behavior. Never carry them from memory or a neighboring component, and when a claim fails, fix the claim or behavior rather than weakening the test.

## Capability versus internal identity

**Weak:** "Policy service registered by the request pipeline." The reader cannot tell what the subject does or when to use it.

**Better:** "Approval service that applies session policy before answerers and logs every ask and outcome pair." State the capability and outcome the subject provides.

**Why:** a summary describes what the subject lets a reader do, not its internal role, type, registration, or component identity. Internal mechanics belong in code or implementation pages.

## Owner-generated summary ownership

**Weak:** edit the generated catalog or summary to restore a dropped contract sentence.

**Better:** edit the canonical owner, fix the generator or template extraction, update manifests and inbound links atomically, and regenerate. Confirm the extracted sentence is complete for that output.

**Why:** generated docs, catalogs, and sites are tested projections, never second copies. Editing the derivative lets the loss recur on the next build.

## Retrieval cost versus uniform word counts

**Weak:** enforce one word cap on every reference page and trim a large valid taxonomy to fit it.

**Better:** measure entry-path length, unrelated material scanned for one lookup, the largest section, heading count, and page size. Split by domain owner where lookup is costly; keep headroom where the page is already at or below target.

**Why:** there is no universal word limit for exhaustive references. Ceilings are guardrails for retrieval, not reduction targets.

## Non-authoritative scratch separation

**Weak:** leave half-formed directions and benchmark notes inside the canonical reference, mixed with current-state prose.

**Better:** keep partial ideas, undecided directions, and measured scratch artifacts only in an explicitly marked non-authoritative area. Canonical sections stay polished current-state prose.

**Why:** readers cannot tell a settled contract from a note in progress. A scratch boundary keeps both honest while preserving the safety of unfinished work.
