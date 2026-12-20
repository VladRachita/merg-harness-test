# 09 · Acceptance checklist

Use this for every screen before calling it done.

## How to compare
1. Run the screen on simulators/emulators close to the three references: iPhone SE (3rd gen), iPhone 15, iPhone 15 Pro Max; a 360-wide, a ~393-wide and a ~430-wide Android device.
2. Take a screenshot and place it next to `screenshots/<size>/<id>.png` (references are 2×). Overlay at 50 % opacity to check alignment.
3. For exact numbers open `screens/<size>/<id>.html` in a browser and inspect the element.
4. Use realistic content extremes: a near-white and a near-black thumbnail, the longest translation (DE/ES), a 2-line title, a price like "1 250 RON", 0 and 99+ counts.

## Global checks
- [ ] Colours, radii, spacing and type sizes come from the theme (tokens), not literals.
- [ ] All icons are line icons from the agreed set; no emoji anywhere.
- [ ] Every tappable element has a ≥ 44 hit area and an accessibility label.
- [ ] Text over media is readable on white **and** black thumbnails.
- [ ] Greyed options are 0.4, still tappable; selected options have the ring + bold label.
- [ ] One primary action per screen, in the designed place; info bars are not tappable.
- [ ] Bottom bars and nav respect the safe-area inset; content scrolls under the fold, bars stay pinned.
- [ ] Small (360) layout has no clipped pills or overlapping text; large (430) cards keep their proportions.
- [ ] Works in light mode as designed (dark mode not designed — do not invent one).
- [ ] Copy is localised; long languages respect the overflow rules.

## Screen-specific checks
- [ ] **HS1/HR1**: glass panel readable on light thumbnail; edit icon in the card corner never touches the title or "/ night"; New tile dashed.
- [ ] **HS2/HR2**: single selection; Next enabled only with a selection (Skip always).
- [ ] **HS3/HS4/HR3/HR4**: price unit "/ visit ▾" (services) vs fixed "/ night" (rooms); rooms have no Duration and no Who does it; delete only on edit screens; "+N more" when Included is long.
- [ ] **PA1/PS1/PF1**: CTA = Call (accommodation) / Book now (services, F&B); address pill copies; OSM attribution visible; F&B has no tabs/grid.
- [ ] **PA2/R2/F2**: X top-left; Book/Call on the side rail; 2 included chips + white "+N more" opens the sheet; info bar shows the right facts (stylist name only when picked).
- [ ] **PA3/SV**: sheet max height = screen − 64, scrolls; three sections with the right icons/colours; dismiss by X, handle, dim tap.
- [ ] **R1/F1**: Team filter selection switches path; stylist view shows only that stylist's services; empty category disabled.
- [ ] **R3/F4**: picked stylist highlighted with check badge; "Can replace" group readable; earliest free slot preselected; fully booked/closed days disabled; empty part of day hidden.
- [ ] **F3**: Anyone first; one selection; bottom bar updates with name + next free.
- [ ] **CE1**: discount sticker only on coupons (percent or amount); time left red at Today/1 day; tear line at media bottom; 1-line titles.
- [ ] **HP**: 4-column Quick Actions grid with labels; brand tone off by default.
- [ ] **F4/F4C/F4E**: Choose an offer sits between When and the times; switching offers changes only times, note and bottom bar; coupon windows carry the green sticker; event spots show "N spots left".
- [ ] **TB1**: availability tints only (no icons in cells); today ring; past/closed/full not tappable; list rows show date badge + offer badge; previous month disabled on the current month.
- [ ] **TB2**: When strip identical to F4; guests 1…capacity; offers greyed 0.4 when not chosen; sittings with fewer seats than guests hidden; Continue goes to the TB3 state of the chosen offer.
- [ ] **TB3**: day tile summary; coupon/event strip only for that offer; First name | Last name on one row; Special requests optional with 0 / 1000 counter.
- [ ] **TB4**: summary rows, copy address, Call the restaurant, Add to calendar, Done → PF1.
- [ ] Everything in `11-table-booking.md` §12 (definition of done).
- [ ] **TM1**: grouped Active / Paused / Invites with counts; status dot + status word per person; Owner chip; one pinned Invite to team; no username field on the list.
- [ ] **TM2**: sheet max height screen − 64; Invite → "✓ Invited" and the invite appears on TM1.
- [ ] **TM3**: Active / Paused radio cards; services checklist mirrors "Who does it"; Remove in danger red; Save changes pinned.
- [ ] Everything in `12-team.md` §8 (definition of done).
- [ ] **CR1/CR4**: two tabs; group tiles with the 0.4 rule; no phone/email; Send reward disabled with nobody selected.
- [ ] **CR2/CR7**: live ticket; message max 40 shown on ≤ 2 lines; stacked duration chips fit RO/DE at 360.
- [ ] **CR5–CR8**: progress bar without step text; F4 week strip; Who counted in the month before each send; summary sentence; Change returns to the step.
- [ ] **CR9/CR10**: switch, stats, rule rows, delete in the header; Stop reward in danger red.
- [ ] Everything in `13-customers-rewards.md` §13 (definition of done).
- [ ] **RV1**: calendar tab with the amber badge (= waiting requests, hidden at 0); requests banner hidden at 0; Today / Tomorrow lists with C37 chips; no calendar strip; no phone or email.
- [ ] **RV2**: oldest first; card head → RV3; inline Decline / Accept; note quote on 1 line.
- [ ] **RV3/RV5**: duration, price and "With <name>" only when the booking has them; offer strip only with an offer; Call opens the dialer, Copy copies the email.
- [ ] **RV4**: exactly two reasons, Fully booked preselected, no message field; dismiss sends nothing.
- [ ] **RV6**: No-show / Yes, done; auto-done the next day; only done visits count.
- [ ] Same screens render a service, a table and an event booking correctly; no gendered pronouns.
- [ ] Everything in `14-reservations.md` §13 (definition of done).
- [ ] **MA1–MA3**: three tabs with counts (no Total / Completed / Upcoming counters); Upcoming = waiting + confirmed by day; History by month with Rate / ★ N / Book again.
- [ ] **MA2**: ready rewards end soonest first and open MA6; used or ended are faded and not tappable.
- [ ] **MA4/MA5**: status banner (amber / green), place card with Copy address and Call; no Add to calendar, no Directions; Cancel in danger red.
- [ ] **MA6**: days left follows the Time left rule; Book with <place> pinned.
- [ ] Everything in `15-my-activity.md` §13 (definition of done).
- [ ] **SR1/SR2**: field outline when empty, ink with clear X when typing; recent searches with remove and Clear all; no Browse / categories; no results card without tabs.
- [ ] **SR3–SR6**: four tabs without counts, unselected greyed 0.4, the query kept across tabs; All mixes place blocks, video rows and deal rows in the received order, no headings, no See all; Loading more at the end of every list.
- [ ] **SR5**: place rows without a category icon; verified badge only for verified places; status colour per the Opening status rule.
- [ ] **SR3 / SR6 deal cards**: each reads as a ticket at a glance: the whole card green (coupon) or purple (event), the COUPON / EVENT label on the video, notches and a tear line, then the discount or the next date in big type, title, place and one fact.
- [ ] **SR6**: deals 2 per row, ending soonest first, tiles without counts; a deal opens F4C / F4E / TB2C / TB2E with the deal picked.
- [ ] Everything in `16-search.md` §14 (definition of done).
- [ ] **NP1**: the + opens the picker; one clip, up to 100 MB, no Skip.
- [ ] **NP2/NP3**: the whole video with the frosted caption panel; title max 30 and description max 100 with counters; Publish greyed until there is a title; no tag pill on the video.
- [ ] **NP4**: Tag sheet with search and From your visits (check to tag); the Tag icon turns white with the count badge.
- [ ] **EP1**: "Edit post", no Change video, saved text and tag, Delete video (danger on dark) and Save on one row.
- [ ] **EP2**: what is deleted (video, title and description, tag, engagement), no counts, red Delete video; X or the dim area keeps it.
- [ ] Everything in `17-new-post.md` §12 (definition of done).
- [ ] **AU1**: signed out, the Profile tab shows Your profile, Create account, Sign in, Privacy & data at the bottom; no welcome wall, tagline, terms line or Skip.
- [ ] **AU2–AU3**: email decides create or sign in; First name | Last name, username ✓ Available, date of birth with the calendar Change pill, password with show / hide.
- [ ] **AU4**: centred dialog with three ink wheels (months as names), Cancel / Confirm.
- [ ] **AU5**: under the minimum age, red date and alert line, Create account disabled.
- [ ] Everything in `18-account.md` §11 (definition of done).
- [ ] **AD1–AD3** (admin, web): three tabs, every page name kept; Reviews queue with R / A / J and Undo; Analytics in four sections with the period switch; Host Approval with the grouped Super Admin menu, table and detail card.
- [ ] Admin roles enforced on the server; every decision in the read-only Audit Log.
- [ ] Everything in `19-admin.md` §11 (definition of done).
- [ ] **OF1**: Quick Actions → Coupons opens Upload Video Promo; one clip, Next.
- [ ] **OF2 / OF8**: the video with the Coupon | Event switch, the checklist (n of 6 done, done / to-do items), the rail with amber dots on missing settings, Title 0 / 100, Description with "Minimum 10 characters required" 0 / 500, Create (44 tall) disabled.
- [ ] **OF3–OF5, OF9–OF11**: one sheet per setting with its explaining line; Done opens the next setting; Usage Limit and Capacity default to Unlimited.
- [ ] **OF6 / OF12**: "Checklist: all 6 done" pill, Create enabled; **OF7 / OF13**: the check sheet with every line, Create opens CE1.
- [ ] Everything in `20-coupons-events.md` §11 (definition of done).
- [ ] **CE1 tiles**: Events and Coupons use `tile_events` / `tile_coupons` from `assets/tiles/` at the device's density, center-cropped, with the app's gradient, label and count on top; they match `screenshots/reference/tile-images-in-tab.png` at small, medium and large. No video thumbnail, no redrawn or recoloured image.
- [ ] **BC1 / BC7**: overview with the three step cards (next step ink, done with the green check), the agreements card, Create Business Account disabled until every step is done and both boxes are ticked.
- [ ] **BC2**: CUI (numeric, "RO" allowed) and the certificate photo under "Before you upload"; Continue to Business Info opens BC3.
- [ ] **BC3 / BC4**: one category (C71), its place types 3 per row with the others at 0.4, "What do you offer?" 5 per row for Food & Beverage and Accommodation; names never overflow their tile.
- [ ] **BC5**: the details form in order (without How do you take bookings?), the map picker, "n / 1000", Continue → BC5B; **BC6**: seven days with 24-hour pickers and a switch.
- [ ] **BC5B / BC5BP**: How do you take bookings? on its own step: two Merg cards (C87), In-app in front when it opens; tapping the card at the back slides it to the front and changes What you get (C88) and the button (Continue with <plan>); By phone in front asks the phone number people will call.
- [ ] **BK1**: Bookings with Now on the current plan; Switch to <plan>, or greyed out "<plan> is your plan now"; "Once a month · last change on <date>"; No bookings at the bottom.
- [ ] Everything in `21-business-conversion.md` §13 (definition of done).
- [ ] **LP1** (website, computer): one screen at 1440 × 900: label, headline, lead, official store badges, the QR card; the phone picture from `assets/landing/` on the right; footer.
- [ ] **LP2** (website, phone): headline and both store buttons in the first screen at 360, 390 and 430; the phone picture full width under them; no QR.
- [ ] The website makes no API calls; `/get` sends iPhones to the App Store and Android phones to Google Play; the QR opens it.
- [ ] Everything in `22-landing-page.md` §12 (definition of done).
- [ ] **VR1–VR2**: Rate opens the full-screen review; stars with their word (Next waits for a star); the liked / didn't like chips are optional and never both.
- [ ] **VR3–VR4**: one video slot (never a list), optional; Post review without a video; Change / Remove, Next and Post without video with one; the card keeps its size.
- [ ] **VR5–VR6**: the stars and +/- on the video, title and description optional, Publish; History shows ★ N and "Review posted".
- [ ] Everything in `23-video-review.md` §12 (definition of done).
- [ ] **Profile header**: ★ <average> · <n> reviews (or No reviews yet) opens the Reviews tab; the tab has no score card.
- [ ] **RP1–RP1N**: Sort chip (four orders in a sheet), With video, one score at a time (the active one first), the count line and Clear all, the no-match card; every review card the same size with or without a video.
- [ ] **RP2–RP3**: any card opens the full-screen viewer, swiping through the same list; Book and Report (three vertical dots) on the side.
- [ ] Everything in `24-profile-reviews.md` §10 (definition of done).
- [ ] **MP1**: the pill shows only the labels with places in view, in the fixed order, each with its icon, name and count (clear of the icon); hidden with none.
- [ ] **MP2–MP2U**: a label opens its sheet (avatars 3 per row, nearest first, one sticker at most); the sheet keeps its height and scrolls; pulled up it stops 44 below the top; × brings it back, ← shows the pill; a place opens its profile.
- [ ] Everything in `25-map.md` §8 (definition of done).
- [ ] **AR1–AR6**: Near you (a picture, the area's name opens its profile); areas before places in search, with the area they are part of and same names grouped; one profile for every area (no Follow, black Open map, Inside by kind or Places).
- [ ] **NB1 / NB2**: the bottom bar without Map, with the chosen option (Activity or Reservations), the + in the middle and the waiting dot.
- [ ] Everything in `26-areas.md` §10 (definition of done).
- [ ] **Brand**: the app icon (iOS light / dark / tinted, Android adaptive + themed) and the loading screen **SP1** (coral, the white logo 160 × 64 in the middle) come from `assets/brand/`; SP1 matches `screenshots/*/sp1-loading.png` and stays only until the first screen is ready.
- [ ] The website and admin top bars use `logo.svg` / `icon.svg`, never typed text; the website serves the favicon files.
- [ ] Everything in `27-brand.md` §9 (definition of done).
- [ ] **NT1**: Booking updates Always on (lock, no switch); one switch per notification, off greys its tile; quiet hours with the noon-to-noon day bar, Start / End, Time zone and Save quiet hours; off greys them at 0.4.
- [ ] Everything in `28-notifications.md` §9 (definition of done).
- [ ] **Pins**: four kinds (Food & Beverage, Accommodation, Entertainment, Attractions) with their colour, icon and dot; the tip on the exact spot; tapped with the ink ring and the name; with filters on, the price under every pin; the white group pin with the count.
- [ ] Everything in `29-pins.md` §10 (definition of done).
