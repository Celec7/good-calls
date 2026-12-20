---
name: frontend-ui
description: Use when designing, implementing, or reviewing user-visible interfaces, including layout, visual alignment, component and icon reuse, interaction feedback, responsive behavior, touch, hover, keyboard, focus, and accessibility.
---

# Frontend UI

This skill is guidance, not a script. Judge from the rendered user-visible result and the project's existing design system, not from CSS or code alone.

## When not to use

- Backend or data-model design. Use [codebase-design](../codebase-design/SKILL.md).
- Maintained prose, copy, and localization wording. Use [prose-standard](../prose-standard/SKILL.md).
- Correct UI slowness or resource use. Use [performance](../performance/SKILL.md).
- An unclear defect. Use [debug](../debug/SKILL.md).

## Inputs and authorization

- **Required:** the affected surface and scope, an actual runnable page or component (or faithful harness), the project design-system owners, and the target device, browser, and theme matrix. A missing actual surface or required scene is reported as an evidence gap.
- **Authorization:** review is read-only; implement only when authorized. Visual approval belongs to the project's owner.

## Method

- Inspect the real surface in its assembled page or modal context; inspect affected peers, states, themes, and supported widths. CSS, unit tests, and code reading do not prove rendering. Scale inspection by impact; reuse applicable evidence; never fabricate before/after captures.
- Reuse existing components, tokens, icons, variants, and patterns first. Add a new component or icon only when existing capability cannot express the meaning or the user explicitly requests it. Prefer the project's component system, then platform or native capability, then an installed dependency, then custom code.
- Group by semantic relationship, not DOM siblings. Name the aligned object and axis before changing geometry; compare visible whitespace including padding, borders, line height, and glyph whitespace. Preserve primary actions, hit targets, focus, and readable labels.
- Inspect relevant loading, empty, error, disabled, expanded, selected, pressed, and focus states. Feedback must survive its source panel or route. Overlays and menus close outside or on Escape, fit the viewport, and manage focus. Hover cannot be the only access path; keep actions visible or reachable on touch and keyboard.
- Responsive decision order: allocate space, wrap, or reflow before truncation, icon-only controls, or More menus. Never omit primary actions or errors. Truncated content remains fully accessible through a secondary page or menu. Use hover and pointer media features instead of user-agent parsing. Preserve focus and drafts on width changes; do not auto-open a mobile keyboard unless explicitly intended.
- Verify the affected rendered surface, relevant states, themes, and widths; name partial fixture evidence; link [prose-standard](../prose-standard/SKILL.md) for user-visible copy and public claims.

## Binding

- Design tokens and shared components/icons owner
- Minimum viewport and field-size floor
- Supported browser, device, and theme matrix
- Visual approval owner

## Validate and report

- Report the rendered evidence scope, inspected states, themes, and widths, direct versus partial evidence, reused evidence validity, and gaps.
- Never claim full visual acceptance or complete surface coverage beyond what was inspected.

## References

- [Visual layout](references/visual-layout.md)
- [Responsive interaction](references/responsive-interaction.md)
- [Worked examples](references/examples.md)
