# 28 · Notifications (account)

The full spec of the **Account · Notifications** page in the design canvas: one page where a signed-in person picks what Merg sends them. It has three groups: **Always on**, **You choose** and **Quiet hours**. The content is the same as the app's Notifications page today; the layout is new.

Read `01`–`07` first; this file only adds what is specific to this screen.

References at three sizes:
`../screenshots/{small,medium,large}/nt1-notifications.png` (what it must look like) and `../screens/{small,medium,large}/nt1-notifications.html` (exact values; the switches and quiet hours can be tapped).

| Step | Screen id | Canvas board |
|---|---|---|
| Notifications | `NT1-notifications` | Notifications — Always on, You choose, Quiet hours |

The sample state is the one in the app today: Reminders off, Review requests on, Rewards & offers on, Quiet hours on from 22:00 to 09:00, time zone Europe/Berlin.

Decisions, so they are not undone:
- **Booking updates are always on.** They have no switch: the row says **Always on** with a lock, so people know they will get them.
- **One switch per notification**, with an icon and one line saying what it is. When a switch is off, its icon turns grey.
- **Quiet hours never hold back booking updates.** The line under Quiet hours says so.
- **The day bar shows quiet hours as a picture**: the day with a sun, the quiet part dark with a moon, the start and end times under it.
- The switches save as soon as they are flipped. Quiet hours (switch, Start, End, Time zone) are saved with **Save quiet hours**.

---

## 1. Flow

```mermaid
flowchart LR
  S[The app's settings] --> NT1[NT1 Notifications]
  NT1 -- a switch --> NT1
  NT1 -- Start / End --> TP[platform time picker · 24-hour]
  NT1 -- Time zone --> TZ[time zone list]
  NT1 -- Save quiet hours --> NT1
```

Rules:
1. **Where it opens.** From the app's settings, for a signed-in person. The settings list itself is not part of this handoff.
2. **Always on: Booking updates.** Accepted, declined (also when no answer came in time) or cancelled. Always sent, at any hour.
3. **You choose.** Each notification is sent only while its switch is on:
   - **Reminders**: one hour before the booking starts.
   - **Review requests**: after a visit (the reservation is DONE), a reminder to leave a review (`23-video-review.md`).
   - **Rewards & offers**: when a place the person visited sends them a reward (`13-customers-rewards.md`).
4. **Quiet hours.** While on, nothing except booking updates is sent between **Start** and **End**, in the chosen time zone. An End earlier than Start means the next day (22:00 → 09:00 is overnight).
5. **Saving.**
   - A switch under You choose saves when it is flipped.
   - The quiet hours switch, Start, End and Time zone are saved together with **Save quiet hours**.

## 2. The page

| Part | Spec |
|---|---|
| Top bar | 56 tall, padding `0 6`, `bg.page`, 1 `line.card` line under it: ← (44 hit area, `arrow-left` 24, stroke 1.8) · "Notifications" 18/500. |
| Page | `bg.page`, scrolls. Padding `22 16 36`, 22 between blocks. |
| Group label (C107) | 13/700, letter spacing 0.06 em, upper case, `text.secondary`, 4 from the left; its card starts 12 below it. |
| Card (C107) | `bg.surface`, radius 22, shadow `0 1 2 rgba(29,27,34,.06), 0 10 28 rgba(29,27,34,.10)`. Rows inside are separated by a 1 `line.card` line, 74 in from the left and 16 from the right. |

## 3. Rows (C108)

| Part | Spec |
|---|---|
| Row | Padding `14 16`, gap 14, items centred: icon tile · texts · the switch or the Always on pill. |
| Icon tile | 44, radius 14, icon 22 (stroke 1.9). |
| Texts | The name 16/600 (line 21) `text.primary`, 3 above the line under it: 13.5 (line 18) `text.secondary`. It wraps; nothing is cut. |
| Switch | Track 52 × 32, radius 16: on `action.primary`, off `notify.switchOff`. White knob 26, 3 from the edge, shadow `0 1 3 rgba(0,0,0,.25)`; it slides in 0.2 s. The whole row is the tap target (≥ 44 tall). It is a native switch with these colours, announced with the row's name. This switch is larger than C30 and ink when on; use it on this page. |
| Always on pill | 28 tall, radius 14, padding `0 10`, `bg.soft`: `lock` 14 (stroke 2.2) + "Always on" 12.5/600 `text.primary`, one line. Not tappable. |

The rows:

| Row | Icon | Tile when on | Tile when off |
|---|---|---|---|
| Booking updates (Always on) | `calendar-check` | `action.primary`, icon white | — (always on) |
| Reminders | `clock` | `notify.tint`, icon `notify.icon` | `bg.soft`, icon `text.secondary` |
| Review requests | `star` | `notify.tint`, icon `notify.icon` | `bg.soft`, icon `text.secondary` |
| Rewards & offers | `gift` | `notify.reward`, icon `text.primary` | `bg.soft`, icon `text.secondary` |

The tile colour changes with the switch (0.2 s).

## 4. Quiet hours (C109)

One card: `bg.surface`, radius 22, the C107 shadow, padding 16, 14 between its parts.

| Part | Spec |
|---|---|
| Switch row | As C108 without padding: the `moon` tile (on: `action.primary`, icon `notify.reward`; off: `bg.soft`, icon `text.secondary`) · "Quiet hours" + "No notifications between these hours, except booking updates." · the switch. |
| Day bar | 40 tall, radius 12, `notify.day`, `sun` 18 in `notify.dayIcon` 12 from the left, centred vertically. The quiet part is `action.primary`, from Start to End, with `moon` 16 (`notify.reward`) + "Quiet" 13/600 white, centred in it. |
| Bar scale | Noon to noon: 12:00 at the left edge, 00:00 in the middle, 12:00 at the right edge, so a night is one piece. A time *t* sits at ((t − 12:00) mod 24 h) ÷ 24 h of the bar width (22:00 → 41.7 %, 09:00 → 87.5 %). A range that crosses 12:00 is drawn in two parts, one from each end. |
| Times under the bar | 6 below the bar, 14 tall: Start and End 12/700 `text.primary`, each centred under its edge of the quiet part. |
| Start / End | Two equal boxes, gap 10: padding `10 12`, radius 16, 1 `line.card` border. `moon` (Start) or `sun` (End) 15 + "Start" / "End" 13 `text.secondary`, the time 24/700 (line 30) `text.primary`, 24-hour. A box opens the platform time picker (24-hour). The bar follows the picked times. |
| Time zone | 48 tall, radius 14, `bg.page`, padding `0 14`: `globe` 18 `text.secondary` · "Time zone" 14.5 · the zone name 14.5/600 + `chevron-down` 16. Opens the list of time zones (IANA names). |
| Save quiet hours | The primary button (C17): 52 tall, radius 16, `action.primary`, "Save quiet hours" 16/600 white, full width. |
| Quiet hours off | The day bar, its times, Start / End and Time zone go to 0.4 (0.2 s) and stay tappable. Save quiet hours stays as it is. |

## 5. New components

| # | Component | Spec |
|---|---|---|
| C107 | **Settings group** | §2 — an upper-case group label over a white card (radius 22) whose rows are separated by inset lines |
| C108 | **Notification row** | §3 — icon tile 44 · name and one line · a switch (52 × 32, on `action.primary`), or the Always on pill with a lock; off turns the tile grey |
| C109 | **Quiet hours card** | §4 — switch row, the day bar (noon to noon, sun and moon), Start / End boxes, Time zone, Save quiet hours |

Reused: the top bar (C1, ← · title 18/500) and the primary button (C17).

## 6. Copy (EN)

| Where | Copy |
|---|---|
| Top bar | "Notifications" |
| Always on | "Always on" (group) · "Booking updates" · "Accepted, declined or cancelled." · "Always on" (pill) |
| You choose | "You choose" · "Reminders" · "One hour before your booking." · "Review requests" · "After you visit a place, a reminder to leave a review." · "Rewards & offers" · "When a place you visited sends you a reward." |
| Quiet hours | "Quiet hours" (group and row) · "No notifications between these hours, except booking updates." · "Quiet" · "Start" · "End" · "Time zone" · "Save quiet hours" |

The app's Romanian names stay: Notificări, Mementouri, Cereri de recenzii, Recompense & oferte, Ore liniștite, Început, Sfârșit, Fus orar, Salvează orele liniștite. The lines under the names are new and need translating from the EN above. Times are 24-hour in every language; time zone names are the IANA names.

## 7. Small / large phones

- Only widths change: cards, rows, the day bar and the Start / End boxes stretch. Text, icons, tiles, the switch, the pill and the button keep their size. The quiet part of the bar keeps its place in percent.
- On small phones the lines under the names wrap to two or three lines and the page scrolls; at 360 Save quiet hours is below the first screen.
- Nothing is cut at any size: the lines wrap, the pill and the times never wrap.

## 8. Data

See `06-data-model.md` → *Notifications*: `NotificationSettings` (the three switches and the quiet hours) and how each notification is decided (rule A30 in `properties-per-screen.md`).

## 9. Definition of done for this page

- [ ] NT1 matches its screenshots at small, medium and large (overlay at 50 %: no shifted or resized elements).
- [ ] Booking updates show **Always on** with a lock and have no switch; they are sent at any hour, also during quiet hours.
- [ ] Each switch under You choose saves when flipped; off turns its icon tile grey; the whole row toggles.
- [ ] The day bar runs noon to noon, shows the quiet part between Start and End with the moon, and follows the picked times; End before Start means overnight.
- [ ] Quiet hours off greys the bar, the times and the time zone at 0.4; Save quiet hours saves the switch, Start, End and Time zone together.
- [ ] Reminders, Review requests and Rewards & offers are not sent while their switch is off, nor during quiet hours.
