# 29 · Pins

The full spec of the **pins**: how a place is marked, for four kinds of place. It covers the pin, tapped with the name, with the price when filters are on, zoomed out, and many places together. The pin is a tiny app icon: the colour tile, the icon and the dot in its corner (the dot of **merg.**, `27-brand.md`), with a point to the exact spot.

Read `01`–`07` first; this file only adds what is specific to the pins.

References:
- `../screenshots/reference/pins.png` (what it must look like) and `../screens/reference/pins.html` (exact values): every kind in every state.
- `../assets/pins/`: the pin bodies as SVG and PNG, with their anchors (`assets/pins/README.md`).

> Design canvas (private, owner access): https://claude.ai/artifact/5317zoDgLoVqdsUCq6HUpd, page **Brand · Pins**.

Decisions, so they are not undone:
- **One colour and one icon per kind.** The colour says the kind from far away; the icon confirms it.
- **The dot follows the logo:** sun on coral, ink and teal; coral on sun.
- **Names and prices sit under the pin** in white pills, never inside the tile.
- **The group pin is white.** Colours are only for single places.

---

## 1. Kinds

| Kind | Tile | Icon (Lucide) | Dot |
|---|---|---|---|
| Food & Beverage (`FOOD_BEVERAGE`) | `pin.foodBeverage`: `#FF5A4F` → `#E8403A`, 150° | `utensils`, white | `pin.dotOnDark` |
| Accommodation (`ACCOMMODATION`) | `pin.accommodation` `#1D1B22` | `bed-double`, white | `pin.dotOnDark` |
| Entertainment (`SERVICES`) | `pin.entertainment` `#FFC94D` | `sparkles`, ink | `pin.dotOnLight` |
| Attractions (`ATTRACTION`, new) | `pin.attractions` `#0E7C7B` | `castle`, white | `pin.dotOnDark` |

- Food & Beverage, Accommodation and Entertainment use the three logo colours. **Attractions is teal**, the complement of the logo's coral, so it stays apart from the other three; white on it is 5:1.
- The icons are the ones of the place labels; `castle` is new.
- Attractions is a new kind of place. Where its places come from is not part of this handoff (`10-open-questions.md` #63).

## 2. The pin (C110)

| Part | Spec |
|---|---|
| Tile | 36 × 36, radius 9, the kind's colour. |
| Icon | 18, stroke 2.2 (on the 24 grid), centred, white (ink on Entertainment). |
| Dot | 6, 4 from the right and bottom edges of the tile. |
| Point | Under the tile, in the middle: 16 wide at the tile, its rounded tip 8 below it, the colour of the tile's bottom (`#E8403A` on Food & Beverage). |
| Edge | 2.5 white around the tile and the point. |
| Shadow | `0 3 8` at 28 % of `#1D1B22`. |
| Anchor | The tip of the point is the exact spot of the place. |
| Tap target | At least 44 × 44, centred on the tile. |

**Tapped.** One pin at a time. It grows, gets the ink ring and shows the name; it is drawn above the other pins.
- Tile 42, radius 10, icon 20, dot 7 at 5 from the edges.
- Ring: the 2.5 white edge, then `#1D1B22` out to 5.
- The point stays 16 × 8; the anchor stays the tip.
- The **name pill** (C111) sits 9 below the tip (§3).

**Zoomed out.** A small tile, 14 × 14, radius 4, the kind's colour, the 2.5 white edge and the shadow; no icon, no dot, no point. Its anchor is its middle.

## 3. Names and prices under the pin (C111)

| Label | When | Spec |
|---|---|---|
| **Name pill** | Tapped | 9 below the tip, centred; 28 tall, radius 14, padding `0 12`, white; the name 13/600 `text.primary`, one line. Shadow `0 1 2` at 10 % + `0 4 12` at 18 % of `#1D1B22`. |
| **Price pill** | Filters on, every pin | 5 below the tip, centred; 24 tall, radius 12, padding `0 8`, white; the price 12.5/700 `text.primary`. Shadow `0 1 2` at 10 % + `0 3 8` at 18 %. |
| **Name and price** | Filters on, tapped | 9 below the tip, centred; padding `6 12`, radius 12, white, the name pill's shadow; two centred lines, gap 2: the name 13/600 (line 17), the price 12.5/700 (line 16). |

**Filters on** means the person has any filter on: then every pin shows its price. With no filter on, no prices show.

The price, by kind:

| Kind | Price pill | Name and price | Value |
|---|---|---|---|
| Food & Beverage | the price meter | the price meter + the level word | `priceLevel` 1–4 |
| Accommodation | "250 RON" | "250 RON / night" | the cheapest room per night |
| Entertainment | "from 70 RON" | "from 70 RON" | the cheapest service |
| Attractions | "from 25 RON" | "from 25 RON" | the cheapest ticket |

- **Price meter** (as on the About card, C3): 4 bars 3 wide, heights 6 / 9 / 12 / 15, gap 2, bottom-aligned; filled `text.primary`, empty `line.strong`. Level words: 1 Budget · 2 Moderate · 3 Expensive · 4 Luxury (gap 6 after the meter).
- Prices are whole numbers with the currency; never cut a price. Long names stay on one line.

## 4. Many places together (C112)

When places are too close to show apart, they become one **group pin**:
- a white tile 44 × 40, radius 10, a 1.5 `line.card` edge;
- the white point (16 × 8) with the same edge;
- the count 15/700 `text.primary`, centred on the tile;
- the pin's shadow. The anchor is the tip.

The group has no colour and no icon, whatever kinds are inside. Tapping it zooms in until its places show as single pins.

## 5. Drawing them

- **Bodies:** use `assets/pins/`: SVG (shapes only) or PNG @1x–@3x (shadow baked in), with the anchors in its README. The tapped body is its own file.
- **Text:** the name pill, the price pill, the name-and-price label and the group's count are drawn in code, on top of the body, at the offsets of §3 and §4.
- **Order:** the tapped pin and its label above every other pin; labels above pins.

## 6. Accessibility

- Each pin is a button labelled "<name>, <kind>", and with filters on ", <price>" (for Food & Beverage, the level word). The tapped pin announces itself as selected.
- The group pin is labelled "<n> places".
- Colour is never the only sign: every single pin also carries its kind's icon.

## 7. Copy (EN)

| Where | Copy |
|---|---|
| Kinds | "Food & Beverage" · "Accommodation" · "Entertainment" · "Attractions" |
| Prices | "<n> RON" · "<n> RON / night" · "from <n> RON" · "Budget" · "Moderate" · "Expensive" · "Luxury" |
| Group | "<n>" (spoken: "<n> places") |

Prices use the local number format; the currency is the business's.

## 8. Sizes

The pins and their labels are the same size on small, medium and large phones (360, 390, 430). Nothing scales with the screen.

## 9. Data

See `06-data-model.md` → *Pins*: what each pin reads (kind, name, location, the price for its kind) and the group's count.

## 10. Definition of done

- [ ] Every kind in every state matches `screenshots/reference/pins.png`: the pin, tapped, filters on, filters on and tapped, zoomed out, and the group.
- [ ] The tip of the point (the middle of the small tile) sits exactly on the place's location, at every zoom.
- [ ] One pin is tapped at a time; it grows, gets the ink ring, shows its name under it and draws above the others.
- [ ] With any filter on, every pin shows its price under it in the format of its kind; tapped, the name and the price on two lines. With no filter, no prices.
- [ ] Places too close together show as one white group pin with the count; tapping it zooms in.
- [ ] Pins are buttons with "<name>, <kind>" (and the price with filters on); the group says "<n> places".
