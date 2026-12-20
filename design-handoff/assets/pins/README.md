# Pin files

The bodies of the pins: one per kind of place and state, and the group pin. **Use these files as they are.** The names and the prices under the pins, and the group's count, are text: draw them in code (`docs/29-pins.md` §3, §5).

| File | State | SVG (no shadow) · anchor | PNG @1x (shadow baked in) · anchor |
|---|---|---|---|
| `pin-food-beverage`, `pin-accommodation`, `pin-entertainment`, `pin-attractions` | the pin | 42 × 50 · (21, 47) | 60 × 65 · (30, 53) |
| `…-tapped` | tapped: bigger, with the ink ring | 52 × 58 · (26, 55) | 70 × 73 · (35, 61) |
| `…-small` | zoomed out: the small tile | 20 × 20 · (10, 10) | 38 × 35 · (19, 16) |
| `pin-group` | many places together (the count goes in the middle of the tile) | 48 × 52 · (24, 50) | 66 × 68 · (33, 56) |

- **Anchor** = the point that sits on the place's location: the tip of the point, or the middle of the small tile. Values are in points from the top-left of the file.
- `svg/` has the shapes only (no filters), for vector import. Add the shadow in code: `0 3 8` at 28 % of `#1D1B22`.
- `png/` has `@1x`, `@2x` and `@3x` with the shadow, for code that takes images. The anchor scales with the file (@2x: double).
- The group tile is 44 × 40 inside its 2 px edge; centre the count (15/700 `text.primary`) on the tile, not on the file.

Colours (`color.pin` in `tokens.json`): Food & Beverage `#FF5A4F` → `#E8403A` (150°), Accommodation `#1D1B22`, Entertainment `#FFC94D`, Attractions `#0E7C7B`; the dot `#FFC94D` (`#FF5A4F` on Entertainment).

Every file comes from the pins on the design canvas (**Brand · Pins**). To change one, change the drawing there and export again; do not edit a single file by hand.
