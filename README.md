# Kitchen Layout Planner

A to-scale planner for one small kitchen (about 115 × 160 in, 90¼ in ceiling), in a single HTML file.

**Live page:** https://istatler.github.io/kitchen-planner/

## What it does

- **3D mockup** you can turn and zoom. It is rebuilt from the plan, so it always matches.
- **Plan view** where cabinets, appliances and tables are dragged around, snapping to walls and to each other.
- **Checks** that update as you go: overlaps, blocked doors and openings, floor space in front of every cabinet, counter beside the range.
- **Shopping list** with a low (unfinished cabinets, laminate top) and high (white Shaker, butcher block) total. Prices can be typed over.
- **Room measurements** are editable, and the drawing follows them.

Layouts and edits are saved in the browser you use, not in this repo.

## Notes on the numbers

- A ✓ in the shopping list marks a price checked at Lowe's or Home Depot on Nov 28, 2026. Other cabinet sizes are scaled from those and are estimates.
- Door and opening heights in the 3D view are assumed to be 80 in. Wall cabinets are drawn 30 in tall.
- Not priced: appliances, range hood, moving the gas line, permits, flooring or drywall patching.

## Files

- `index.html` is the whole app. It loads three.js from cdnjs for the 3D view and two fonts from Google Fonts; everything else is inline.
