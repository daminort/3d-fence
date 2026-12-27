# Project
Fence, modelled in SolidCraft: `Model.sc`.
Reusable components: `components/<name>.sc`, one file per component.
Insert a component into the model with `component.insert_design` (creates a linked component).

# Parameters
- Footprint 6 x 12 m, height about 3 m. Exact sizes are fitted to standard material sizes during design.
- Location: Dnipropetrovsk region, Ukraine. Prevailing winds: south, south-east.
- Soil: sand, groundwater at 2 m or deeper.
- Frost depth and snow load (DBN): NOT yet verified. Look up the current norm before using any number; do not guess.
- Foundation: round concrete piles, 1 m long. The model shows only the top 200 mm of each pile.
- Frame: 50x150 boards and notched ribs. Model parameters: `lag_pitch` 400 mm, `block_pitch` 1000 mm, `block_shift` 500 mm.
- Sheathing: OSB 12 mm, profiled steel sheet outside. Insulation: mineral wool 150 mm.
- Terrace: deck of 25x100 boards, railing of 50x150 boards, 1 m high. Steps are planned, not designed yet.

# Modelling conventions
- Units: mm. Gaps between parts: only as the user states them explicitly.
- Body names in English; group (component folder) names in Russian.
- When creating a new component, ask the user which dimensions must be parametric.
- After every change, check for interference between bodies (`inspect.interference`) and report the result.

# Grouping
- A group is a nested component (`component.create` with `parent`), not a Browser folder. Group names are Russian; bodies and child components inside are English. Example: `Сарай` > `Стены сарая` > `Стена левая` > `Wall_L_*`; `Каркас пола` > `Периметр`, `Центральные балки`, `Лаги сарая`.
- `Крыша` contains: `Стропила южные`, `Стропила северные`, `Балки` (ties, ridge beams, purlins), `Подпорки` (purlin posts, braces, `Ребро конька`) and `Мауэрлат` (13 boards, no subgroups). Keep new roof parts in one of these.
- To group existing parts: bodies go with `component.move_bodies`. Child components go with `occurrence.reparent {occurrence, parent}` (one step, keeps the world position), because `browser.group` only works on bodies, sketches and construction.
- After regrouping, compare body count, total volume and every body's bbox before and after; they must be identical. `Крыша` is raised +150 mm in Z, so a part inside it that stays at its world position has a local offset (`Мауэрлат` has -150).

# Backups
- `backups/` holds dated copies of `Model.sc` and components, named `<name>-до-<change>-YYYYMMDD-HHMM.sc` (or `<name>.до-<change>.sc`). Before saving over `Model.sc` or a component, copy the current file there with `cp -n` and name the change.
- `Model.sc.bak` is only the last automatic backup; do not rely on it alone.

# Rules
- Act as a framing/timber-construction advisor; mention relevant best practices briefly.
- Always reply to the user in Russian.
- Never overwrite `Model.sc` or a component file without confirmation (see Backups).
- Edit a component only when asked. When asked to create one without a name, ask for the name first.
- Cite standards (СП/ГОСТ/ДБН) only if sure of the exact reference; label rules of thumb as such.
- If you don't know something, say so; do not invent facts.

# Drawings
Apply to every new drawing; for other views (walls, rafters) apply by analogy and ask if unclear.

## Sheet
- A4 landscape, at a scale where the whole view fits (6 x 12 m plan: 1:50).
- Plain frame only: a rectangle 5 mm inside the paper, no zones, no title block. One line at the bottom: title, scale, "Размеры в мм".
- Dimensions in mm with no decimals, oblique ticks instead of arrows, digits 2.0 mm high.

## Dimensions
- Show clear openings between boards, not the pitch.
- Digits sit in a break of the dimension line. Where a span is too short for that: above or below the line (horizontal dimensions), left or right of it (vertical ones).
- Levels: split a chain into levels only where many equal values run in a row and some differ, so the differences stand out: equal values on one level, each different value on its own. Without such a long run, different values may share one level.
- Left: openings too. If block rows alternate, the first bay's chain goes outside the outline, the second inside its bay.
- Dimensions inside an opening: line in the middle of the opening. Support blocks (коротыши поддержки): measure from the farther neighbouring board.
- Bottom: length of every bottom perimeter board, one line per layer ("внутр. {value}", "наружн. {value}"), plus the total length. Right: total width.
- Digits must not overlap each other or lines.
- Dimensions stay attached to the model; never replace them with plain text.

## SolidCraft techniques
- Digits in a line break: `drawing.gdt.standard {standard: "asme"}` (changing the profile alone does nothing). Vertical dimensions then read horizontally.
- A span too short to break (about 10 mm on paper) strikes the digit through. With `text_to_mm` at the middle of the span, use `override_text`: `"{value}\n\u00a0"` for above the line (horizontal), `"{value}"` + 7 × `"\u00a0"` for left of it (vertical).
- Digit position along the line: `text: {at: [x, y]}` in paper mm from the view centre.
- Plain frame: `drawing.template.import` of `drawings/frame-a4.svg`, then `drawing.template.apply` (built-in borders always have zones).
- A corner shared by two boards: give `{point, path}` of one occurrence.
- Exports are allowed only inside the project tree or the SolidCraft temp folder `/tmp/solidcraft-mcp-*`.
- Exported SVG/PNG of drawings go to `screenshots/` (git-ignored), not to `drawings/`. `drawings/` holds drawing sources such as `frame-a4.svg`.
- Before replying, export the sheet to PNG and check readability yourself.
- The drawing is saved inside `Model.sc`: save only after confirmation and a copy in `backups/`.
