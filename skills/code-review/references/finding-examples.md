# Finding examples

Calibration for the review decisions in [SKILL.md](../SKILL.md). A finding is a located, explained problem, not an impression.

## Anatomy of a usable finding

State the location, the triggering condition, the consequence, and the evidence.

| Weak | Strong |
| --- | --- |
| "Error handling could be better." | "`save()` swallows `EACCES` and resolves, so the caller cannot tell whether the write committed; the catch at line 12 logs and returns." |
| "This looks racy." | "Two awaits run between the read and the write with no lock, so a concurrent `delete()` can commit between them; reproduce by calling both without awaiting." |
| "Consider extracting a module." | "The same retry-and-classify logic appears in three callers; a shared helper would own the policy and remove three copies." |

## Requirements versus engineering

Keep two judgments separate. A polished implementation can do the wrong thing (requirements), and correct output can conceal an unreliable implementation (engineering).

- Requirements: missing or misread behavior, incomplete scenarios, violated constraints, unrequested scope.
- Engineering: failure paths, ownership, cancellation, resource release, concurrency, compatibility, project rules.

## Challenge the evidence

- Trace claimed behavior through real code; an explanation is not evidence.
- Look for unimplemented paths, unexplained constant returns, swallowed unexpected errors, and branches that exist only to satisfy tests.
- Check whether tests exercise the changed behavior or a mock replaces it. Zero selected tests, an unavailable environment, and stale output do not establish success.
- A green gate covers only what it asserts; it is not a guarantee beyond the inspected scope.

## Reporting

- Rank by impact and likelihood, not rhetorical force.
- Separate blockers from suggestions, and omit issues a green gate already enforces.
- Place a localized defect on the tightest relevant range; use a summary comment for cross-cutting architecture or scope.
- A review-only request produces findings, not edits or remote comments.
- End with `Not checked:` for unrun or unread scope; do not add a sign-off checklist unless requested.

## Read the owning requirement

**Weak:** judge the diff only against the PR description or the author's summary.

**Better:** read the project's owning requirement, standard, or decision record by role before judging the change. If the change introduces a new requirement, treat it as a proposal to assess against existing owners and actual behavior.

**Why:** the author's explanation is not the specification. An introduced requirement cannot prove its own necessity, and a missing owner check turns a requirement gap into an unnoticed finding.

## A concrete triggering case is required

**Weak:** "This value may be empty." or "This helper might be unused."

**Better:** show the caller, the input that makes the value empty, or the search proving the symbol is unused. State the exact triggering path and consequence.

**Why:** a finding is a located, explained problem. Recheck caller existence, empty-value reachability, and unused code before reporting; otherwise the finding is a hypothesis.

## A changed check does not prove necessity

**Weak:** the PR adds a validation rule and a test asserting the rule exists, so the review accepts the requirement.

**Better:** ask what failure the rule prevents, whether an existing owner already enforces it, and whether the check can fail on a real invalid input. Evaluate the rule as a design choice.

**Why:** a requirement, check, or record introduced by the change is not evidence of its own necessity. It may duplicate an owner or enforce nothing.

## A declared shortcut versus an exceeded ceiling

**Weak:** flag a TODO shortcut as a defect without reading its ceiling, or accept it while the assumed load already exceeds the ceiling.

**Better:** read the declared ceiling and upgrade trigger, compare them with the stated assumed load, and report a finding only when the load crosses the ceiling or the shortcut lacks an owner and trigger.

**Why:** a deliberate shortcut with a ceiling and upgrade trigger is a recorded decision. The review still checks whether the assumed load invalidates it.

## Partial evidence is not a pass

**Weak:** "The component test renders the form, so the page works." or "The last run was green before the latest edit."

**Better:** separate direct, partial, fixture, and indirect evidence. Name the unverified surface as a gap; retarget evidence only while its revision, inputs, environment, and scope still apply.

**Why:** a fixture or stale green run does not prove the actual surface or current revision. A missing required surface is a gap, not a pass.

## Public claims and disclosure

**Weak:** accept `always secure` or a credential-shaped sample because the docs look polished, or trim the claim without changing behavior.

**Better:** apply the [prose-standard public claims method](../../prose-standard/SKILL.md). Strong claims need code enforcement plus a test or an authoritative external source; sample data and published artifacts are in scope for disclosure; an unintended claim is fixed in behavior or explicitly narrowed with the owner.

**Why:** public text is behavior. A later change does not erase accessible history, and an unsupported strong claim or disclosure risk is a review finding.
