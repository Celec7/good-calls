# Worked examples

Calibration for the decisions in [SKILL.md](../SKILL.md). Each case identifies the principle, not text to copy.

## CSS-only judgment

**Weak:** "The padding values match, so the labels are aligned."

**Better:** "Render the assembled row; the button has a 1px border and the label does not, so equal padding leaves a visible offset. Adjust the rendered whitespace and inspect the aligned edge."

**Why:** CSS values do not prove rendered alignment. Name the object and axis, then compare the rendered result.

## Global clipping hiding overflow

**Weak:** add `overflow: hidden` on the toolbar root so the overflowing controls disappear.

**Better:** resolve narrow widths by allocating space, wrapping, or moving secondary actions to the project overflow menu; keep primary actions visible. Scope any necessary overflow handling locally where it cannot hide focus or content.

**Why:** global clipping hides the symptom and removes reachable controls. Truncation and collapsed menus are explicit responsive decisions, not accidental disappearance.

## Hover-only action on touch

**Weak:** reveal the row's primary action only on hover, leaving touch and keyboard users unable to reach it.

**Better:** keep the action visible or reachable on focus and touch, using the project's pattern for row actions; hover may only add emphasis.

**Why:** hover cannot be the only access path. Touch and keyboard are part of the supported matrix.

## Truncating errors

**Weak:** truncate an error message to one line with an ellipsis and no detail path.

**Better:** keep the error readable or reachable through an expanded view or persistent secondary surface.

**Why:** primary actions and errors are never omitted or hidden behind truncation.

## Focus loss on width change

**Weak:** toggle the responsive layout and drop focus to the document body.

**Better:** preserve focus on the same logical control, or move it to a predictable owner when the control disappears, and keep drafts intact.

**Why:** width changes must not disrupt keyboard or assistive-technology users mid-task.

## Duplicate component, icon, or unnecessary dependency

**Weak:** add a second date input wrapper and a new calendar dependency beside an existing Input component and native date input.

**Better:** reuse the project component and native capability; add only the narrow passthrough and behavior the task needs.

**Why:** existing components, tokens, and platform capability come before new code or dependencies.

## Partial fixture claimed as actual-surface pass

**Weak:** "Component renders in the test harness, so the settings page is fixed."

**Better:** "The component renders in an isolated harness, which is partial evidence. The assembled settings page was not inspected, so its layout and states remain unverified."

**Why:** a fixture or unit test does not prove an actual user-visible surface; a missing required surface is a gap.
