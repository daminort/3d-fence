# Project
Sectional concrete fence with a wicket and a sliding gate, modelled in SolidCraft: `Model.sc`.
Reusable components: `components/<name>.sc`, one file per component.
Insert a component into the model with `component.insert_design` (creates a linked component).

Existing components:
- `fence_post`: concrete post 140 x 120 mm, panel slot 2000 mm. Only the above-ground 2000 mm is modelled (stands at Z0); the buried part is not (posts are bought, not made).
- `fence_panel`: flat panel 2000 x 500 x 40 mm.
- `fence_panel_top`: top panel 2000 x 500 x 40 mm with a 100 mm arch and balusters.
- `beam_100x100`: solid beam 100 x 100, parameter `length`; extruded along Z, section centred on the origin.
- `tube_40x40`: square profile tube 40 x 40 x 2, parameter `length`.
- `tube_20x40`: profile tube 20 x 40 x 2, parameter `length`.
- `weld_hinge`: welded hinge, parameters `diameter`, `length`; lower half with pin (D/2), upper half with sleeve.
- `t_profile`: T-profile 40 x 40 x 4, parameter `length`; extruded along Z, flange on the local -X side.
- `gate_stop_post`: 60 x 60 x 3 stand with two U catchers (towards -X), parameter `length` (2000).
- `gate_roller`: simplified roller support, 100 mm high, not parametric.
- `gate_upper_guide`: upper limiter, a bracket on top of the left gate post with two 40 mm rollers, not parametric.
- `window`: house window, a 10 mm overlay pane (no opening in the wall), parameters `width` (800), `height` (1000); origin at the bottom centre of the face that touches the wall, front towards -Y. Used in `Дом` > `Окна` with sill at Z 900. Also in `Летняя кухня` > `Окна кухни` with sill at Z 1200: one 1200 x 1000 centred on the right wall (X -30), two 800 x 900 on the back wall (Y 4900), near edge 1500 from each corner.
- `door`: house door, a 10 mm overlay like `window`, parameters `width` (900), `height` (2000). Used in `Дом` > `Двери` on the annex wall facing the street, bottom at Z 100 (top of the blind area). Also in `Гараж` > `Двери гаража` (rotated -90°) on the left wall as seen from the street (X 17660), near edge 1500 from the facade (Y 1500..2400), bottom at Z 0. Also in `Летняя кухня` > `Двери кухни`: 800 x 1700 on the back wall (Y 4900), near edge 500 from the left corner as seen from the street (X -6530..-5730), bottom at Z 0. A second one there, 900 x 2000, is centred on the back wall above the porch (X -3980..-3080, Z 300..2300).
- `garage_door`: garage gate, a 10 mm overlay like `door`, parameters `width` (3000), `height` (2500). Used centred on the street wall, bottom at Z 0: 3000 x 2500 in `Гараж` > `Ворота гаража`, 2500 x 2000 in `Старый гараж` > `Ворота старого гаража`. Sizes are assumed, not measured.

Summer kitchen porch (group `Летняя кухня` > `Крыльцо кухни`, one local body `Kitchen_Porch`, not parametric): at the middle of the back wall, landing 1200 along the wall (X -4130..-2930) x 1000 deep (Y 4900..5900) x 300 high; two steps towards X+, tread 300 (assumed), tops at Z 200 and 100, ending at X -2330.

Summer kitchen canopy (group `Летняя кухня` > `Навес`): over the whole back wall (7000, X -7030..-30), 1500 horizontal (Y 4900..6400), slope 10° away from the wall. Five `beam_100x100` (length 1500, assumed timber) with end axes flush with the wall corners, pitch 1725; lower back edge touches the wall at Z 2600 (wall anchoring not modelled, ~17 mm wedge gap at the top). Roofing is a 1 mm sheet `Kitchen_Canopy_Sheet` (local body) on the beams. No purlins or struts; section and snow/wind load not verified.

Shed with terrace (group `Сарай и терраса`, one roof over both, ridge along Y): the street half is the shed, body `Сарай-терраса` 6000 x 6000 x 2500, X -14530..-8530, Y 4900..10900. The far half, Y 10900..16900, is the open terrace (child `Терраса`). `Стойки`: `beam_100x100` posts (2400) flush with the footprint, top beams Z 2400..2500 on the three open sides; doorway from the inner yard (X -8530) centred at Y 13900, 1000 clear x 2100 (lintel Z 2100..2200), no door; yard spans 2300, back and far sides three spans of 1867. `Перила` 1000 high on the three open sides: `tube_40x40` rails (axes Z 120 and 980), `tube_20x40` balusters (820), gap <= 150. Timber section and span not verified. `Дверь сарая`: `door` 900 x 2000 on the yard wall (X -8530), Y 9500..10400 (500 from the terrace), bottom at Z 0. `Окно сарая`: `window` 1400 x 1200 centred on the opposite wall (X -14530, Y 7200..8600), sill at Z 900. The whole group is raised 200 (Z values above are relative to the floor, add 200 for world Z). `Пол и ступени`: `Shed_Plinth` and `Terrace_Floor` 6000 x 6000 x 200 (Z 0..200); steps 100 high, 300 tread, 500 wider than the opening on each side: `Shed_Door_Step` Y 9000..10900, `Terrace_Step` Y 12900..14900, both from X -8530.

Car parking (group `Парковка`) between the house and the garage: 4000 x 8000 outer, X 12975..16975 (the gate opening), Y 140..8140 (starts just behind the gate leaf and stop post). Curbs (`Бордюры`, component `curb`, parameter `length`, section 75 wide x 50 high, on Z 0, no gaps) on the two sides and the far end only, none at the gate: 16 x 500 per side, far end between them 7 x 500 + one 350. Outside the gate it continues 1500 from the street face of the posts (to Y -1570): per side 3 x 500, then 210 on the left (to Y 140) and 150 on the right (to Y 80, the gate stop post fills the 60 gap); no curb at the street end either. `Parking_Gravel` is one body 3850 x 9635 x 50 (Y -1570..8065), flush with the curbs. Sand base, geotextile and curb bedding are not modelled.

Car (group `Парковка`, component `kia_rio_x_line`, not parametric): Kia Rio X-Line 2017-2020, simplified exterior only (no interior or suspension), 4240 x 1750 x 1510 (1990 over the mirrors), wheelbase 2600, overhangs 845 / 795. Origin on the ground at the body centre, nose towards -Y. Placed at (14975, 2860, 50): on the gravel, centred between the curbs, front bumper at Y 740.

# Parameters
- Total fence length: 18700 mm.
- "Left" and "right" are as seen from the street.
- A standard section has 4 panels (the top one is `fence_panel_top`). Post pitch 2050 mm axis to axis. Height about 2 m above ground (plus the arch).
- Wicket (калитка): clear opening 1000 mm, one standard section from the left end.
- Right end: one full standard section.
- Sliding gate (откатные ворота): clear opening 4000 mm between gate posts, X 12975..16975 (shifted 50 mm left of centre between the blind area X 12390 and the garage wall X 17660: 585 / 685 mm). This replaces the earlier 3000 mm and the "full right section".
- The gate slides to the left, along the fence. The leaf with its counterweight needs free room there (rule of thumb: about 6 m for a 4 m opening); check that it does not clash with the wicket.
- Left of the gate: a short section of 1435 mm panels (`fence_panel_1435`, `fence_panel_top_1435` = top panel scaled in X, local to `Model.sc`). Right of the gate: four `fence_panel_490` (local to `Model.sc`), no arch. `fence_panel_440` is used only in `Забор малый`.
- Ask the user before cutting another panel or changing the pitch.
- Gate posts are placed as ordinary `fence_post`. The gate foundation is not designed (rollers stand on the ground).
- Gate model (group `Забор основной` > `Ворота`; leaf in the child `Створка`, modelled closed): yard side, X 10975..16975, Y 89..130 (19 from posts), Z 100..2000; the 4000 opening part matches the opening exactly, plus a 2000 triangular tail on the left. Outer contour `t_profile` with flanges out; stile at X 12975 and middle rail (Z 1050) `tube_40x40`; two intermediate stiles and six mitred braces `tube_20x40`. 1 mm sheet `Gate_Leaf_Sheet` (`gate_leaf_sheet`, local) on the street side of the opening part only. Braces (`gate_braces`) and the sloped tee (`gate_hypotenuse`) are local to `Model.sc`. Two `gate_roller` at X 11100 and 12700; `gate_stop_post` at X 17035 (30 from the leaf end); `gate_upper_guide` at (12975, 110, 2000). Opening travel is 3900 (not 4000), so the top chord stays in the guide rollers: clear passage 3900. No guide rail.
- Wicket model (group `Забор основной` > `Калитка`): two `tube_40x40` supports (2000) in the post slots, X 2135..2175 and 3165..3205 (clear 990 between them). Leaf frame of `tube_20x40`, 40 mm in depth: 975 wide, Z 50..2000, stiles 1950, three rails 935; 5 mm gap on the hinge side, 10 mm on the latch side. Two `weld_hinge` 20 x 140, axis (2180, 30), Z 250..390 and 1660..1800. Hinged on the left, opens into the yard towards the summer kitchen. Cladding: solid 1 mm sheet `Gate_Sheet` (component `gate_sheet`, local to `Model.sc`), street side, 975 x 1950, same outline as the frame; it rotates with the leaf. Lock, stop and frame brace are not modelled.
- Each tube length is a separate linked insert with its own `length`.
- Location: Kamianske, Dnipropetrovsk region, Ukraine. Prevailing winds: south, south-east.
- Soil: sand, groundwater at 2 m or deeper.
- Frost depth and wind load (DBN): NOT yet verified. Look up the current norm before using any number; do not guess.
- Post foundation: posts are concreted into the ground, 700-800 mm deep. Hole diameter and gate foundation: not designed yet.

# Modelling conventions
- Units: mm. Gaps between parts: only as the user states them explicitly.
- Body names in English; group (component folder) names in Russian.
- When creating a new component, ask the user which dimensions must be parametric.
- After every change, check for interference between bodies (`inspect.interference`) and report the result.

# Grouping
- A group is a nested component (`component.create` with `parent`), not a Browser folder. Group names are Russian; bodies and child components inside are English. Example: `Забор` > `Секции`, `Калитка`, `Ворота`.
- To group existing parts: bodies go with `component.move_bodies`. Child components go with `occurrence.reparent {occurrence, parent}` (one step, keeps the world position), because `browser.group` only works on bodies, sketches and construction.
- After regrouping, compare body count, total volume and every body's bbox before and after; they must be identical.

# Backups
- `backups/` holds dated copies of `Model.sc` and components, named `<name>-до-<change>-YYYYMMDD-HHMM.sc` (or `<name>.до-<change>.sc`). Before saving over `Model.sc` or a component, copy the current file there with `cp -n` and name the change.
- `Model.sc.bak` is only the last automatic backup; do not rely on it alone.

# Rules
- Act as a fence-construction advisor (concrete sectional fences, foundations, gates); mention relevant best practices briefly.
- Always reply to the user in Russian.
- Never overwrite `Model.sc` or a component file without confirmation (see Backups).
- Edit a component only when asked. When asked to create one without a name, ask for the name first.
- Cite standards (СП/ГОСТ/ДБН) only if sure of the exact reference; label rules of thumb as such.
- If you don't know something, say so; do not invent facts.

# Drawings
Apply to every new drawing; for other views (plan, foundations) apply by analogy and ask if unclear.

## Sheet
- A4 landscape, at a scale where the whole view fits (18.7 m front view: 1:100).
- Plain frame only: a rectangle 5 mm inside the paper, no zones, no title block. One line at the bottom: title, scale, "Размеры в мм".
- Dimensions in mm with no decimals, oblique ticks instead of arrows, digits 2.0 mm high.

## Dimensions
- Main view: front, from the street.
- Show clear openings (wicket, gate) and clear spans between posts, plus the post pitch.
- Digits sit in a break of the dimension line. Where a span is too short for that: above or below the line (horizontal dimensions), left or right of it (vertical ones).
- Levels: split a chain into levels only where many equal values run in a row and some differ, so the differences stand out: equal values on one level, each different value on its own. Without such a long run, different values may share one level.
- Bottom: the chain along the fence, plus the total length. Side: height above ground and post depth.
- Digits must not overlap each other or lines.
- Dimensions stay attached to the model; never replace them with plain text.

## SolidCraft techniques
- Digits in a line break: `drawing.gdt.standard {standard: "asme"}` (changing the profile alone does nothing). Vertical dimensions then read horizontally.
- A span too short to break (about 10 mm on paper) strikes the digit through. With `text_to_mm` at the middle of the span, use `override_text`: `"{value}\n\u00a0"` for above the line (horizontal), `"{value}"` + 7 × `"\u00a0"` for left of it (vertical).
- Digit position along the line: `text: {at: [x, y]}` in paper mm from the view centre.
- Plain frame: `drawing.template.import` of `drawings/frame-a4.svg`, then `drawing.template.apply` (built-in borders always have zones).
- A corner shared by two parts: give `{point, path}` of one occurrence.
- Exports are allowed only inside the project tree or the SolidCraft temp folder `/tmp/solidcraft-mcp-*`.
- Exported SVG/PNG of drawings go to `screenshots/` (git-ignored), not to `drawings/`. `drawings/` holds drawing sources such as `frame-a4.svg`.
- Before replying, export the sheet to PNG and check readability yourself.
- The drawing is saved inside `Model.sc`: save only after confirmation and a copy in `backups/`.
