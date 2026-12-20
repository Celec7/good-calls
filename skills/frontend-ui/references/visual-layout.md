# Visual layout

Calibration for the layout decisions in [SKILL.md](../SKILL.md). These are generic optical rules; project values live in named Bindings.

## Structure before optical calibration

Get the structure right first: grouping, order, alignment, and spacing between blocks. Optical adjustment cannot repair a layout whose groups or reading order are wrong.

## Name the object and axis

Before changing geometry, name what is being aligned and along which axis:

- **Left edge:** leading edges of labels, icons, or containers.
- **Horizontal center:** objects centered within a container or one another.
- **Vertical center:** icons and labels within a control or row.
- **Baseline or first line:** text baselines across adjacent blocks, or the first line of differing type sizes.
- **Two edges:** an object spanning both a start and end edge, such as full-width dividers or controls.
- **Repeated columns:** starts of cells, fields, or list columns.

If the axis is not named, "aligned" is ambiguous and the change is guesswork.

## Group before choosing gaps

Decide which elements form a semantic group before selecting spacing. Internal group gaps are tighter than gaps between groups. Equal gaps everywhere erase grouping rather than clarify it.

## Compare rendered whitespace

Equal CSS values do not guarantee equal visible spacing. Compare rendered whitespace, counting padding, borders, line height, and glyph whitespace. A control with padding and a border needs a different margin than a bare label to appear equally spaced. Measure in the rendered surface at the intended size.

## Reuse icons and components

Reuse existing icons and components at the intended size, device pixel ratio, and theme. Compare rendering across those conditions before introducing a variant or a new asset. Icon weight, optical size, and optical alignment can differ from a generic glyph with the same nominal dimensions.

## Glyph and icon rules

- Align a glyph to its optical edge, not its bounding box, when its side bearing differs from a neighboring shape.
- Center an icon vertically against the cap height or line box the control uses, not the raw line height.
- Keep icon and label gaps consistent within one component family.
- Replace an approximate glyph with a system icon only when the approximate glyph fails the control's meaning or its size and theme support.
- Let the project Binding supply sizes, spacing units, radii, and typography values; these examples carry no universal numbers.
