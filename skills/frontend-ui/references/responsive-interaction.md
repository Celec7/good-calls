# Responsive interaction

Calibration for the responsive and interaction decisions in [SKILL.md](../SKILL.md). Any viewport or field-size threshold is a project Binding, not a universal value.

## Responsive decision order

Resolve insufficient width in this order:

1. Allocate available space and remove avoidable padding or fixed widths.
2. Wrap or reflow controls and text onto more lines.
3. Collapse secondary actions into an overflow menu or move them to a secondary view.
4. Truncate or switch to icon-only controls only when the earlier steps cannot preserve the action.

Never omit primary actions or errors at any step. Truncated content remains fully accessible through a secondary page, menu, or detail view.

## Truncation and title wrapping

Truncation is a last resort, not a default. Wrapping a title or label to two lines often preserves more meaning than an ellipsis. When truncation is required, ensure the full content is accessible elsewhere and not only through a hover tooltip.

## Icon-only controls

An icon-only control must keep an accessible name and a hit target sized by the project's Binding. Use a recognizable existing icon, and preserve the action it replaces. If meaning is ambiguous, keep the label or move the control to a place with room.

## Hover and touch behavior

Hover cannot be the only access path. Keep actions visible or reachable through focus and touch. Use hover and pointer media features instead of user-agent parsing. A hover tooltip is supplementary; the same information must be reachable on touch and keyboard.

## Tooltips

A tooltip must not contain the only copy of a required label, action, or error. It opens on focus as well as hover, closes on Escape, and stays within the viewport.

## Mobile keyboard intent

Do not auto-open a mobile keyboard unless the task explicitly intends it, such as a search field opened by the user. Moving focus on load or width change can summon the keyboard and shift the layout unexpectedly.

## Input capability media features

Query input capabilities with media features such as hover, pointer, and any-pointer. Do not infer the device from its user agent or width alone.

## Focus during width changes

Preserve focus and drafts when the layout reflows or a viewport changes. Do not move focus into a newly revealed control. If the focused control disappears, move focus to a predictable owner and state where it went.

## Overlays and menus

Overlays and menus fit the viewport, close outside and on Escape, and manage focus: move focus inside on open and return it to the trigger on close. Keep the trigger reachable. A menu opened from a collapsed control does not hide the primary action.
