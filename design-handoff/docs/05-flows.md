# 05 · Flows and navigation rules

The clickable prototype in `../screens/medium/*.html` follows these flows. `../screens.json` lists every link per screen (`links_to`).

## A. Accommodation (call only)

```mermaid
flowchart LR
  PA1[PA1 Rooms profile] -- play / Details --> PA2[PA2 Room video]
  PA2 -- "+16 more" --> PA3[PA3 What's included]
  PA3 -- close --> PA2
  PA2 -- X --> PA1
  PA1 -- Call --> DIAL((Phone dialer))
  PA2 -- Call --> DIAL
```
Rules: accommodations have **no in-app booking**. The only action is **Call** (profile header and video side rail).

## B. Services booking — the Team filter decides the path

| Team filter on the services list | Path | Taps to book |
|---|---|---|
| A stylist (e.g. Andrei) — "regular customer" | R1 → R2 → R3 → Confirm | 3 (play, Book, Confirm) |
| Everyone — "first visit" | F1 → F2 → F3 → F4 → Confirm | 4–5 (adds Choose a stylist) |

```mermaid
flowchart LR
  subgraph Regular
    R1[R1 Services · Andrei] -- play --> R2[R2 Video]
    R2 -- Book --> R3[R3 Pick a time]
    R3 -- Confirm --> DONE((booking — not designed))
    R1 -- service without video --> R3
  end
  subgraph FirstVisit[First visit]
    F1[F1 Services · Everyone] -- play --> F2[F2 Video]
    F2 -- Book --> F3[F3 Choose a stylist]
    F3 -- Pick a time --> F4[F4 Pick a time]
    F4 -- Confirm --> DONE2((booking — not designed))
    F1 -- service without video --> F3
  end
  R1 -- Everyone --> F1
  F1 -- a stylist --> R1
  R2 -- "+8 more" --> SV[SV What's included]
  F2 -- "+8 more" --> SV
```

Rules:
1. The **side-rail Book** is the only way to book from a video. The info bar on the video is not tappable.
2. **Regular**: R3 opens with the picked stylist highlighted and the **earliest free slot preselected**. The people who can replace that stylist for this service are shown under "Can replace <name>" with their next free time; tapping one switches the calendar to them.
3. **First visit**: F3 must be passed (Anyone or a stylist) before the calendar. F4 = R3 layout **plus Choose an offer** (Any time / coupon / event), which switches F4 ↔ F4C ↔ F4E in place.
4. "Anyone" = the earliest free time among everyone who does this service; the summary must then name the assigned stylist.
5. Services without a video skip the video step (go straight to R3/F3).
6. Back navigation returns to the previous screen (video → list, calendar → video or stylist step, sheet → video).
7. A future improvement (not designed): a signed-in returning customer could be treated as "regular" with their last stylist preselected.

## C. Host — add / edit a service or room

```mermaid
flowchart LR
  L[HS1 / HR1 list] -- New --> P[HS2 / HR2 Add a video]
  P -- Next or Skip --> D[HS3 / HR3 Details]
  D -- Save --> L
  L -- edit icon --> E[HS4 / HR4 Edit]
  E -- Add video / Change --> P
  E -- Save changes --> L
  E -- trash --> DEL((Delete — confirm dialog, not designed))
```
Rules: video first (Skip is allowed; the item then shows "No video yet"). Everything entered in Details is what customers see on the video (caption, chips, info bar, What's included sheet).

## D. Coupons & Events tab
Filter tiles (All / Events / Coupons) filter the grid in place. Tapping a ticket opens its video — **not designed** (proposed: same video overlay with **Get coupon** / **Get ticket** on the side rail).

## E. Public profile CTA by business type
| Category | Header CTA | Video side rail |
|---|---|---|
| Accommodation | Call → dialer | Call |
| Services | Book now (target not designed) | Book |
| Food & Beverage | Book now → **TB1 table booking** | — |

## F. Table booking (Food & Beverage)

```mermaid
flowchart LR
  PF1[PF1 F&B profile] -- Book now --> TB1[TB1 Pick a date]
  TB1 -- Choose a time --> TB2[TB2 Guests & time]
  TB1 -- event / coupon row --> TB2
  TB2 -- Continue --> TB3[TB3 Your details]
  TB3 -- Confirm reservation --> TB4[TB4 Booked]
  TB4 -- Done / X --> PF1
  TB3 -- Back / Change --> TB2
  TB2 -- Back --> TB1
```

Rules (details in `11-table-booking.md` §1):
1. Date first (month calendar, months ahead), then guests + offer + time on **one** screen, then details, then the confirmation.
2. The chosen offer (Any time, a coupon or an event) decides which times are shown and is carried to TB3 (summary strip) and the booking request.
3. Back and Change never lose a pick. A row in TB1's list opens TB2 with that day and offer chosen.

## G. Host — team

```mermaid
flowchart LR
  HP[HP Host profile] -- Team tile --> TM1[TM1 Team]
  TM1 -- Invite to team --> TM2[TM2 Invite sheet]
  TM2 -- close --> TM1
  TM1 -- a person --> TM3[TM3 Team member]
  TM3 -- Save changes / Back --> TM1
  TM3 -- Remove from team --> DEL((confirm — not designed))
```
Rules (details in `12-team.md` §1): invites wait under **Invites** until accepted; **Paused** people are hidden from booking (R1, F3, "Can replace", "Anyone") but keep their bookings; TM3 services = "Who does it" on each service; the owner cannot be paused or removed.

## H. Host — customers & rewards

```mermaid
flowchart LR
  HP[HP Host profile] -- Customers tile --> CR1[CR1 People]
  CR1 <-- tabs --> CR4[CR4 Rewards]
  CR1 -- Send reward --> CR2[CR2 New reward] -- Send --> CR3[CR3 Sent]
  CR3 -- See rewards --> CR4
  CR4 -- New automatic reward --> CR5[CR5 When] --> CR6[CR6 Who] --> CR7[CR7 Reward] --> CR8[CR8 Check]
  CR8 -- Turn on --> CR4
  CR4 -- a rule --> CR9[CR9 Edit]
  CR4 -- a sent reward --> CR10[CR10 Details]
```
Rules (details in `13-customers-rewards.md` §1): only people who booked in the app; rewards are single use (one booking); automatic rewards are monthly, Who is decided at each send from visits in the month before; switching off stops future sends only; Stop reward removes it for people who have not used it.

## I. Host — reservations

```mermaid
flowchart LR
  HP[HP Host profile] -- calendar tab --> RV1[RV1 Reservations]
  RV1 -- requests banner --> RV2[RV2 Requests]
  RV2 -- card --> RV3[RV3 Request]
  RV2 & RV3 -- Decline --> RV4[RV4 Reason sheet] -- Decline request --> RV2
  RV2 & RV3 -- Accept --> RV5[RV5 Confirmed]
  RV1 -- confirmed row --> RV5
  RV1 -- past row --> RV6[RV6 Did they come?] -- No-show / Yes, done --> RV1
```
Rules (details in `14-reservations.md` §1): every booking made in the app is a request (**Waiting for you**) until the host answers; oldest first; no answer in 24 hours → declined automatically; Decline needs one of two reasons (Fully booked, Closed that day) and has no message; after the end time a reservation is **Done** unless the host marks **No-show** (done by itself the next day); only done reservations count as visits for customers & rewards (§H). The same screens serve services, tables and events.

Bookings that arrive here come from F4 / R3 (services) and TB3 (tables and events): after **Confirm** / **Confirm reservation** the customer's booking is a request, not yet confirmed (see `10-open-questions.md` #36).

## J. Customer — my activity

```mermaid
flowchart LR
  PR[Customer profile] -- My activity --> MA1[MA1 Upcoming]
  MA1 <-- tabs --> MA2[MA2 Rewards] <-- tabs --> MA3[MA3 History]
  MA1 -- waiting --> MA4[MA4 Reservation · waiting]
  MA1 -- confirmed --> MA5[MA5 Reservation · confirmed]
  MA2 -- ready reward --> MA6[MA6 Reward] -- Book with place --> PROF[PS1 / PF1]
  MA4 & MA5 -- place --> PROF
  MA3 -- Book again --> PROF
```
Rules (details in `15-my-activity.md` §1): Upcoming = WAITING + CONFIRMED; History = DONE, DECLINED (with the reason), CANCELLED; the host's Accept / Decline (§I) moves a row from Waiting to Confirmed or to History; rewards ready to use end soonest first and are used at the last booking step with that place; Rate only on unrated done visits; Book again on declined / cancelled.

## K. Public — search

```mermaid
flowchart LR
  NAV[Bottom nav · Search] --> SR1[SR1 Before you type]
  SR1 -- type / recent --> SR3[SR3 All]
  SR1 -- nothing found --> SR2[SR2 No results]
  SR3 <-- tabs --> SR4[SR4 Videos]
  SR3 <-- tabs --> SR5[SR5 Places]
  SR3 <-- tabs --> SR6[SR6 Deals]
  SR3 & SR5 -- place --> PROF[PS1 / PF1 / PA1]
  SR3 & SR4 -- video --> VID[F2 / PA2]
  SR3 & SR6 -- deal --> BOOK[F4C / F4E / TB2C / TB2E]
```
Rules (details in `16-search.md` §1): one field for places, videos and deals; results replace the start screen while typing, X goes back to SR1; tabs All · Videos · Places · Deals without counts (unselected greyed 0.4), the query stays across tabs; All is one mixed feed, best match first, and every list keeps loading; a place opens its profile by category; a video opens the item's video (services through the first-visit path, F2 → F3, since no team member is picked); a deal opens its booking with the deal already picked, on the first day it applies; deals end soonest first.

## L. Profile — new post

```mermaid
flowchart LR
  NAV[Bottom nav +] --> NP1[NP1 Pick a video]
  NP1 -- Next --> NP2[NP2 On the video, empty]
  NP2 -- type a title --> NP3[NP3 Written]
  NP2 & NP3 -- Tag --> NP4[NP4 Tag a place]
  NP4 -- Done --> NP3
  NP2 & NP3 -- Change video --> NP1
  NP3 -- Publish --> PROF[Own profile]
  POST[Your post · More] -- Edit --> EP1[EP1 Edit post]
  EP1 -- Save --> PROF
  EP1 -- Delete video --> EP2[EP2 Delete video]
  EP2 -- Delete video --> PROF
```
Rules (details in `17-new-post.md` §1): video first, one clip up to 100 MB, no Skip; title required (max 30), description optional (max 100), typing stops at the cap; Publish only with a title; a tag is a place, a service or a room (restaurants: the place only), picked from the person's visits or searched in the same sheet; the tag shows as the Tag icon on the side rail (white + count badge), never as a pill on the video; viewers open the tagged item from that icon; one tag per post. Edit post changes the title, description and tag (not the video); Delete video deletes the video and everything linked to it (title, description, tag, engagement: views and likes) for everyone, after the EP2 confirmation. No hashtags, people tags or location.

## M. Account — create or sign in

```mermaid
flowchart LR
  TAB[Profile tab, signed out] --> AU1[AU1 Your profile]
  AU1 -- Create account / Sign in --> AU2[AU2 Continue with email]
  AU2 -- new email --> AU3[AU3 Create account]
  AU2 -- known email --> SIGNIN((Sign in with password))
  AU3 -- Change on the date --> AU4[AU4 Date of birth]
  AU4 -- Confirm / Cancel --> AU3
  AU3 -- too young --> AU5[AU5 Create account disabled]
  AU3 -- Create account --> PROF[Your profile]
```
Rules (details in `18-account.md` §1): no welcome wall, people browse without an account; the Profile tab shows AU1 while signed out; email only (no Apple / Google); the email decides create or sign in; create needs first and last name, a free username, a date of birth (dialog with Day · Month · Year wheels) and a password of 8+; under the minimum age (16) Create account stays disabled; the date of birth is never shown.

## N. Admin — dashboard (web)

```text
Reviews ──── Pending Reviews ⇄ Approved Videos ⇄ Rejected Videos      (A approve · R reject + reason · J next)
Analytics ── Videos · People · Reservations · System Health ── "Open <page>" → Reviews / User Management / Reservations / System Health
Platform Users ── Super Admin menu → Host Approval · User Management · Host Management · Reservations · Categories
                  · General · Platform Settings · System Health · Audit Log (Overview · Feed · Search · Video Upload
                  · Registration · Reservations · Playback Health)
```
Rules (details in `19-admin.md`): the three tabs and every page name stay; a role only sees and can only call what it is allowed (Moderator: Reviews, Analytics; Super Admin: everything), checked on the server; every approve / reject (videos and hosts) goes to the read-only Audit Log.

## O. Host — create a coupon or an event

```mermaid
flowchart LR
  HP[HP Quick Actions · Coupons] --> OF1[OF1 Upload Video Promo]
  OF1 -- Next --> OF2[OF2 Coupon, empty]
  OF2 -- Event --> OF8[OF8 Event, empty]
  OF8 -- Coupon --> OF2
  OF2 --> OF3[OF3 Value] --> OF4[OF4 Usage Limit] --> OF5[OF5 Active Schedule] --> OF6[OF6 Coupon, all set]
  OF8 --> OF9[OF9 Capacity] --> OF10[OF10 Booking channel] --> OF11[OF11 Active Schedule] --> OF12[OF12 Event, all set]
  OF6 -- Create Coupon --> OF7[OF7 Check your coupon] -- Create Coupon --> CE1[CE1 Coupons & Events tab]
  OF12 -- Create Event --> OF13[OF13 Check your event] -- Create Event --> CE1
```
Rules (details in `20-coupons-events.md` §1):
- the title and the description are written on the video, and each setting has its own sheet on the side rail;
- the checklist (6 items) shows what is left, and Create turns on only when it is done;
- Usage Limit and Capacity default to Unlimited;
- Done in a sheet opens the next setting;
- the check sheet lists everything before Create, and Create opens the Coupons & Events tab with the new offer;
- the offer ends by itself after its schedule.

## P. Account — convert to business

```mermaid
flowchart LR
  PROF[Own profile · Convert to Business] --> BC1[BC1 Overview]
  BC1 --> BC2[BC2 Legal Documents] -- Continue to Business Info --> BC3[BC3 Business Category]
  BC1 --> BC3
  BC3 --> BC4[BC4 Kind of place] --> BC5[BC5 Business details] -- Continue --> BC5B[BC5B How do you take bookings?] -- Continue with In-app / By phone --> BC6[BC6 Operating hours]
  BC1 --> BC6
  BC6 -- Continue --> BC7[BC7 Overview, ready]
  BC7 -- Create Business Account --> AD3((Host Approval · Pending))
```
Rules (details in `21-business-conversion.md` §1):
- the overview is home: each step card opens its step at any time, a done step shows the green check;
- one question per screen; the category picked on BC3 decides BC4's place types and offers (changing it clears them);
- How do you take bookings? is its own step (BC5B): two Merg cards, the one in front is the choice (In-app when the step opens); tapping the card at the back brings it to the front; By phone needs a phone number;
- after approval the host changes the plan in **Bookings** (BK1, from HP's Quick Actions), once a month: Switch to <plan>, or greyed out "<plan> is your plan now" when the current plan is in front;
- single choices grey the other options at 0.4 and keep them tappable;
- Create Business Account is on only when the three steps are done and both boxes are ticked;
- the application goes to the admin's Host Approval as Pending (AD3).

## Q. Website — landing page

```mermaid
flowchart LR
  LP[LP1 / LP2 Landing page] -- App Store badge --> AS((App Store))
  LP -- Google Play badge --> GP((Google Play))
  LP -- Get the app · computer --> DL[the download block on the page]
  LP -- Get the app · phone --> GET["/get redirect"]
  QR[QR code on LP1] --> GET
  GET -- iPhone / iPad --> AS
  GET -- Android --> GP
  GET -- anything else --> DL
  LP -- For businesses --> DL
```
Rules (details in `22-landing-page.md` §3):
- the page has no sign-in and no app content; every action leads to a store;
- `/get` is a server redirect by the phone's system and keeps `?for=business` for counting;
- a person becomes a business in the app (Profile → Convert to Business, BC1), not on the website.

## R. Customer — video review

```mermaid
flowchart LR
  MA3[MA3 History · Rate] --> VR1[VR1 Stars]
  VR1 -- a star --> VR2[VR2 Liked / didn't like]
  VR2 -- Next --> VR3[VR3 Add a video? optional]
  VR3 -- Post review --> VR6[VR6 Posted]
  VR3 -- one video --> VR4[VR4 Video added]
  VR4 -- Remove --> VR3
  VR4 -- Post without video --> VR6
  VR4 -- Next --> VR5[VR5 On the video]
  VR5 -- Publish --> VR6
```
Rules (details in `23-video-review.md` §1):
- Rate on an unrated done visit opens VR1; only the stars are required;
- the liked / didn't like chips are optional, and an aspect is never in both groups;
- one video at most, optional and not pushed: **Post review** is the main button until a video is added;
- with a video, the title and description on it are optional;
- posting sets the visit's rating (★ N in History); a visit is reviewed once.

## S. Public — profile reviews

```mermaid
flowchart LR
  PF[Profile · ★ rating or Reviews tab] --> RP1[RP1 Reviews tab]
  RP1 -- Sort --> RP1S[RP1S Sort reviews] --> RP1
  RP1 -- With video / a score --> RP1F[RP1F Filtered]
  RP1F -- nothing matches --> RP1N[RP1N No reviews match]
  RP1N -- Clear filters --> RP1
  RP1 -- a card --> V[RP2 / RP3 Review viewer]
  V -- Book --> BOOK[The place's booking start]
```
Rules (details in `24-profile-reviews.md` §1):
- the rating shows once, in the header; tapping it opens the Reviews tab;
- one order at a time (Newest by default) and the filters With video and one score combine;
- any review opens the full-screen viewer, which swipes through the same filtered list;
- Book is the profile's main action, and Report asks to confirm first.

## T. Public — map labels and places

```mermaid
flowchart LR
  MAP[Map tab] --> MP1[MP1 Labels pill]
  MP1 -- a label --> MP2[MP2 Places sheet]
  MP2 -- drag up --> MP2U[MP2U Pulled up]
  MP2U -- × or drag down --> MP2
  MP2 -- ← --> MP1
  MP2 -- a place --> P[Profile · PF1 / PS1 / PA1]
```
Rules (details in `25-map.md` §1):
- the pill shows only the labels with places in view, in a fixed order, each with its count; with none in view it is hidden;
- a label opens its sheet; the pill hides and the map keeps only that label's pins;
- the sheet lists the places nearest first, keeps its height, scrolls and keeps loading; dragged up it covers the map, × brings it back, ← shows the pill again;
- a place opens its profile.

## U. Public — areas in Search

```mermaid
flowchart LR
  S[Search] --> AR1[AR1 Near you]
  AR1 -- area --> AR3[AR3 town profile]
  S -- type --> AR2[AR2 area results]
  AR2 -- the area --> AR3
  AR2 -- part of --> AR4[AR4 county profile]
  AR4 -- an area inside --> AR3
  S -- same name --> AR5[AR5 grouped results] --> AR6[AR6 city profile]
  AR3 -- Open map --> M[the area's map · flow T]
```
Rules (details in `26-areas.md` §1):
- areas come before places in search, with the area they are part of; the same name is grouped, the smaller first;
- one profile for every area: labels added up, Open map, Inside (by kind) or Places;
- Open map opens that exact area's map, fitted to its border, with the labels pill and places sheet;
- the bottom bar has no Map: option A (Activity) or B (Reservations) takes its slot.

## V. Account — notifications

```mermaid
flowchart LR
  SET[The app's settings] --> NT1[NT1 Notifications]
  NT1 -- Start / End --> TP[time picker · 24-hour]
  NT1 -- Time zone --> TZ[time zone list]
```
Rules (details in `28-notifications.md` §1):
- booking updates (accepted, declined, cancelled) are always sent, at any hour; they have no switch;
- Reminders, Review requests and Rewards & offers are sent only while their switch is on; a switch saves when flipped;
- quiet hours: nothing but booking updates between Start and End in the chosen time zone (End before Start = overnight); saved with Save quiet hours.
