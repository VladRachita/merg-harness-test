# Properties per screen — data the backend must provide and accept

Every page and screen of the **Profile Quick Actions** design canvas, with each **dynamic** element:
- what the screen **displays** (data the app reads from the backend);
- what the user **enters or picks** (inputs);
- what the screen **sends** (actions / requests);
- what it needs to **open** (parameters).

Static copy, icons, illustrations, layout and sample values are left out; the examples in *italics* are the sample values from the designs, only to show the shape.

The purpose is to let the backend check that every value exists in the API, in the right type. If a value is missing, they can raise it before the app is built.

- Source: the design canvas (https://claude.ai/artifact/5317zoDgLoVqdsUCq6HUpd) and the handoff in this folder (`screens/medium/<id>.html`, `screenshots/medium/<id>.png`).
- Small, medium and large phones show **the same data**, so each screen is listed once.
- Field names follow `docs/06-data-model.md` (suggested names; the meaning matters, not the name).
- **Where a field is missing from `06-data-model.md` or a rule is not decided**, it is marked **⚠ gap** and repeated in §B at the end.

## How to read a screen

| Block | Meaning |
|---|---|
| **Opens with** | Parameters / context the screen needs before it can load (ids, the chosen date, …). |
| **Elements displayed** | Data shown on the screen, read from the backend. *Computed in the app* = the backend sends the raw value and the app formats it (e.g. `durationMin: 60` → "60 min"). |
| **Inputs** | What the user types, picks or toggles on this screen. Type, limits and whether it is required. |
| **Actions** | What the screen sends to the backend, or what a tap needs from it. |

Types: `string`, `int`, `bool`, `money` = `{ amount: number, currency: "RON" }`, `date` = `YYYY-MM-DD`, `time` = `HH:MM` (business local time), `datetime` = ISO 8601 with time zone, `url`, `enum(A|B)`, `T[]` = list. `?` = optional.

## Context every screen needs (not repeated per screen)

| Value | Type | Used for |
|---|---|---|
| Signed-in user id + role on this business | `userId`, `enum(OWNER\|TEAM_MEMBER\|CUSTOMER)` | Host screens vs customer screens; owner-only actions (e.g. remove a team member). **⚠ gap:** roles are not in `06`. |
| Current business (host screens) | `businessId` | Every host screen loads data for this business. |
| Business category | `enum(SERVICES\|ACCOMMODATION\|FOOD_BEVERAGE)` | Which screens and labels exist (Services vs Rooms, Book now vs Call, duration / team only for services). |
| Locale | `enum(EN\|RO\|DE\|IT\|ES\|FR)` | All copy, plurals, dates. The backend sends raw values, never formatted text. |
| Business time zone | IANA zone, e.g. `Europe/Bucharest` | "Today", "Tomorrow", opening status, deadlines (24 h answer, done the next day, reward sends). **⚠ gap:** not in `06`. |
| Currency | `string` (`RON`) | Every price and discount. |
| Server "now" | `datetime` | Today / Tomorrow labels, time left, "2 h ago". |
| Avatar fallback colour | `avatarColor` (hex) or derived from the id in the app | Every person or place without a photo shows an initial on a colour (team members, customers, places). **⚠ gap:** decide whether the backend stores it. |

---

## Contents — 19 pages, 118 screens

| Page | Screens |
|---|---|
| Profile (host) | `HP-profile` |
| Services · Video flow (host) | `HS1-services-list`, `HS2-add-video`, `HS3-service-details`, `HS4-edit-service`, `HR1-rooms-list`, `HR2-add-video`, `HR3-room-details`, `HR4-edit-room` |
| Public · Profiles | `PA1-profile-rooms`, `PA2-room-video`, `PA3-room-included`, `PS1-profile-services`, `PF1-profile-fnb` |
| Public · Salon | `R1-services-stylist-picked`, `R2-video`, `R3-pick-time`, `SV-included`, `F1-services-everyone`, `F2-video`, `F3-choose-stylist`, `F4-pick-time`, `F4C-pick-time-coupon`, `F4E-pick-time-event` |
| Public · Coupons & Events | `CE1-coupons-events` |
| Public · Table booking | `TB1-pick-date`, `TB2-guests-time-any`, `TB2C-guests-time-coupon`, `TB2E-guests-time-event`, `TB3-details-any`, `TB3C-details-coupon`, `TB3E-details-event`, `TB4-booked` |
| Host · Team | `TM1-team-list`, `TM2-invite`, `TM3-team-member` |
| Host · Customers & rewards | `CR1-customers` … `CR10-reward-details` |
| Host · Reservations | `RV1-reservations` … `RV6-after-visit` |
| Customer · My activity | `MA1-upcoming` … `MA6-reward` |
| Customer · Video review | `VR1-stars`, `VR2-details`, `VR3-add-video`, `VR4-video-added`, `VR5-on-video`, `VR6-posted` |
| Public · Profile reviews | `RP1-reviews-tab` (+ `RP1S-sort`, `RP1F-filtered`, `RP1N-no-match`), `RP2-video-review`, `RP3-review-no-video` |
| Public · Map (components only) | `MP1-pill` (+ `MP1O-pill-one`, `MP1T-pill-two`), `MP2-places` (+ `MP2L-places-20`, `MP2U-places-up`) |
| Public · Areas | `AR1-near-you`, `AR2-search-town`, `AR3-town`, `AR4-county`, `AR5-search-same-name`, `AR6-city`; bottom bar options `NB1-bar-activity`, `NB2-bar-reservations` |
| Public · Search | `SR1-start`, `SR2-no-results`, `SR3-all`, `SR4-videos`, `SR5-places`, `SR6-deals` |
| Profile · New post | `NP1-pick-video`, `NP2-empty`, `NP3-written`, `NP4-tag-place`, `EP1-edit-post`, `EP2-delete-video` |
| Account · Create or sign in | `AU1-profile-signed-out`, `AU2-email`, `AU3-create-account`, `AU4-date-of-birth`, `AU5-too-young` |
| Account · Notifications | `NT1-notifications` |
| Admin · Dashboard (web) | `AD1-reviews`, `AD2-analytics`, `AD3-host-approval` |
| Host · Coupons & events (create) | `OF1-pick-video` … `OF13-event-check` |
| Account · Convert to Business | `BC1-overview`, `BC2-legal`, `BC3*-category`, `BC4*-place-type`, `BC5-details`, `BC5B*-bookings`, `BC6-hours`, `BC7-ready`; later, the host's `BK1-bookings-settings` |
| Website · Landing page | `LP1-landing-desktop`, `LP2-landing-phone` |

Start with the **quick index** below (what each screen reads and sends). Then each page in detail, then: **§A** rules and jobs the backend runs · **§B** gaps to decide · **§C** entity and field index.

---

## Quick index — what each screen reads and sends

One line per screen.
- **Reads** = the fields the screen needs from the backend, written as `Entity.field`; `Entity{a, b}` = those fields of that entity.
- **Sends** = the request the screen makes.
- Device-only actions (copy, call, mute) are not listed.

Full detail per screen is in the page sections below. ⚠ = a gap listed in §B.

**Profile (host)**

| Screen | Reads | Sends |
|---|---|---|
| `HP-profile` | `BusinessProfile{avatarUrl, name, verified, handle, category, stats.posts, stats.followers, stats.following⚠}` · count of `Reservation` WAITING | upload profile photo → `BusinessProfile.avatarUrl` |

**Services · Video flow (host)**

| Screen | Reads | Sends |
|---|---|---|
| `HS1-services-list` | `Service[]{id, name, price, peoplePerBooking, durationMin, video.thumbnailUrl}` | — |
| `HS2-add-video` | — (phone gallery) | upload video file → `Video{id, url, thumbnailUrl, durationSec}` ⚠ |
| `HS3-service-details` | uploaded `Video.thumbnailUrl` · `TeamMember[]{id, name, avatarUrl, initials, avatarColor}` | create `Service{name, shortDescription, price{amount, currency, unit}, durationMin, peoplePerBooking, included[], notIncluded[], notAllowed[], teamMemberIds[], videoId?}` (+ `category`⚠, `price.from`⚠) |
| `HS4-edit-service` | `Service{…all HS3 fields, video?}` · `TeamMember[]` | update `Service` · delete `Service` |
| `HR1-rooms-list` | `Room[]{id, name, pricePerNight, guestsMax, video.thumbnailUrl}` | — |
| `HR2-add-video` | — (phone gallery) | upload video file → `Video` ⚠ |
| `HR3-room-details` | uploaded `Video.thumbnailUrl` | create `Room{name, shortDescription, pricePerNight, guestsMax, included[]{group⚠, item}, notIncluded[], notAllowed[], videoId?}` |
| `HR4-edit-room` | `Room{…all HR3 fields, video?}` | update `Room` · delete `Room` |

**Public · Profiles**

| Screen | Reads | Sends |
|---|---|---|
| `PA1-profile-rooms` | `BusinessProfile{handle, avatarUrl, name, category, subcategoryLabel, stats.posts, stats.followers, stats.rating, stats.reviewsCount, phone, address{line, city, lat, lng}, checkIn, checkOut, priceLevel}` · `viewer.isFollowing`⚠ · `Room[]{id, name, pricePerNight, guestsMax, video.thumbnailUrl}` | follow / unfollow ⚠ |
| `PA2-room-video` | `Video{url, thumbnailUrl, likes, views, publishedAt}` · `viewer.hasLiked`⚠ · `BusinessProfile{avatarUrl, name, handle, phone}` · `Room{name, shortDescription, guestsMax, pricePerNight, included[0..1].item, included.length}` | like / unlike · count a view ⚠ |
| `PA3-room-included` | `Room{name, guestsMax, pricePerNight, included[]{group, item}, notIncluded[], notAllowed[]}` | — |
| `PS1-profile-services` | `BusinessProfile` as PA1 with `openingHours` (not check-in / out) · `viewer.isFollowing`⚠ · `Service[]{id, name, category, price{amount, from}, peoplePerBooking, durationMin, video.thumbnailUrl}` + its ACTIVE `TeamMember{avatarUrl, initials, avatarColor}` | follow / unfollow |
| `PF1-profile-fnb` | `BusinessProfile` as PS1 | follow / unfollow |

**Public · Salon**

| Screen | Reads | Sends |
|---|---|---|
| `R1-services-stylist-picked` | `BusinessProfile{name, verified}` · ACTIVE `TeamMember[]{id, name, avatarUrl, initials, avatarColor}` · the customer's usual `TeamMember.id`⚠ · categories `{category, count, imageUrl⚠}` for that member · `Service[]` as PS1, filtered by member | — |
| `R2-video` | `Video{url, thumbnailUrl, likes, views, publishedAt}` · `viewer.hasLiked`⚠ · `BusinessProfile{avatarUrl, name, handle}` · `Service{name, shortDescription, durationMin, peoplePerBooking, price, included[0..1], included.length}` · `TeamMember.name` | like / unlike · count a view ⚠ |
| `R3-pick-time` | `Service{name, durationMin, price, teamMemberIds}` · `TeamMember[]{id, name, avatarUrl, initials}` + `nextFree` · `DayAvailability[7]{date, state}` per member · `Slot[]{start, end, state}` | `ServiceBookingRequest{businessId, serviceId, teamMemberId, date, from, to}` + customer details ⚠ |
| `SV-included` | `Service{name, durationMin, price, included[], notIncluded[], notAllowed[]}` | — |
| `F1-services-everyone` | as R1 with **Everyone** (all categories, all services) | — |
| `F2-video` | as R2 without `TeamMember.name` | like / unlike · count a view ⚠ |
| `F3-choose-stylist` | `Service{name, durationMin, price}` · ACTIVE `TeamMember[]{id, name, avatarUrl, initials, role, yearsExperience, specialties[], rating, reviewsCount, languages[]}` + `nextFree` · "Anyone" earliest `nextFree` | — |
| `F4-pick-time` | as R3 + the day's `Offer[]{id, type, discount \| title, windows[] / sittings[]}` for the service · "Any time" range ⚠ | service booking request + `offerId?` |
| `F4C-pick-time-coupon` | as F4 + the coupon's `windows[]` with `Slot[]` inside each | service booking request with `offerId` |
| `F4E-pick-time-event` | as F4 + `Offer.sittings[]{id, from, to, spotsLeft⚠}` | service booking request with `offerId`, `sittingId` |

**Public · Coupons & Events**

| Screen | Reads | Sends |
|---|---|---|
| `CE1-coupons-events` | counts per type · `Offer[]{id, type, title, discount, endsAt, quantityLeft, video.thumbnailUrl}` | claim a coupon / ticket (not designed) ⚠ |

**Public · Table booking**

| Screen | Reads | Sends |
|---|---|---|
| `TB1-pick-date` | `BusinessProfile.name` · `RestaurantBookingSettings.bookingHorizonMonths` · `DayAvailability[month]{date, state}` · `Offer[]` in the month `{id, type, title, dates, first start or window}` | — |
| `TB2-guests-time-any` | `DayAvailability[7]{date, state}` · `RestaurantBookingSettings{capacity, tableHoldMin, services[]{name, from, to}}` · the day's `Offer[]{id, type, discount, title, windows[], sittings[], minGuests, maxGuests}` · `TimeSlot[]{start, state}` for the guest count | — |
| `TB2C-guests-time-coupon` | as TB2 + the coupon's `windows[]` with `TimeSlot[]` inside each | — |
| `TB2E-guests-time-event` | as TB2 + `Offer.sittings[]{id, from, to, seatsLeft}` | — |
| `TB3-details-any` | `BusinessProfile.name` · the chosen `{date, from, to, guests}` · `tableHoldMin` | `TableBookingRequest{businessId, date, from, to, guests, firstName, lastName, phone{country, number}, email, specialRequests?}` → returns `Reservation.id` |
| `TB3C-details-coupon` | as TB3 + `Offer{discount, windows[]}` | as TB3 + `offerId` |
| `TB3E-details-event` | as TB3 + `Offer.title` + the sitting `{from, to}` | as TB3 + `offerId`, `sittingId` |
| `TB4-booked` | `Reservation{date, from, to, people, state}` · `BusinessProfile{name, address.line, phone}` | — |

**Host · Team**

| Screen | Reads | Sends |
|---|---|---|
| `TM1-team-list` | `BusinessProfile.name` · `TeamMember[]{id, userId⚠, name, avatarUrl, initials, avatarColor, status, isOwner, username, role}` + services count · `TeamInvite[]{id, username, invitedAt}` PENDING | cancel `TeamInvite` |
| `TM2-invite` | user search results `{userId, name, username, avatarUrl, inviteState}` ⚠ | search users by username · create `TeamInvite{businessId, userId}` |
| `TM3-team-member` | `TeamMember{id, name, username, avatarUrl, initials, avatarColor, status, isOwner, joinedAt}` · `Service[]{id, name, durationMin, price{amount, from}, teamMemberIds}` | update `TeamMember.status` + the member's services · remove member |

**Host · Customers & rewards**

| Screen | Reads | Sends |
|---|---|---|
| `CR1-customers` | `BusinessProfile.name` · counts per group · group rules ⚠ · `Customer[]{id, name, avatarUrl, initials, avatarColor, visitsCount, lastVisitAt, groups, unusedRewardIds → Reward.discount}` | — |
| `CR2-new-reward` | the chosen `Customer[]{name, avatarUrl, initials}` + group · `BusinessProfile.name` | create `Reward{title, discount{type, value}, validFor, source: MANUAL, customerIds[], audienceGroup?⚠}` |
| `CR3-reward-sent` | `Reward{discount, title, validUntil}` · recipients' names | — |
| `CR4-rewards-tab` | `RewardRule[]{id, title, dayOfMonth, on, discount, validForDays, visits, nextSendAt, matchingNow}` · idea templates ⚠ · `Reward[]` this month `{id, discount, title, source, validUntil, grants used / total}` | update `RewardRule.on` |
| `CR5-auto-when` | — (dates computed from the pick) | — (draft) |
| `CR6-auto-who` | match preview `{count, people[3]{name, avatarUrl, initials}}` | preview query `{visits, repeat, skipIfUnused, firstSendAt}` |
| `CR7-auto-reward` | `BusinessProfile.name` | — (draft) |
| `CR8-auto-check` | match preview `{count}` for the first send | create `RewardRule{title, discount, validForDays, dayOfMonth, firstSendAt, visits{count, mode}, repeat, skipIfUnused, on: true}` |
| `CR9-auto-edit` | `RewardRule{…all, stats{timesSent, people, used}, nextSendAt, matchingNow}` · `BusinessProfile.name` | update `RewardRule` · delete `RewardRule` |
| `CR10-reward-details` | `Reward{discount, title, validUntil, audienceGroup⚠, grants[]{customer{name, avatarUrl, initials}, state, usedAt}}` · `BusinessProfile.name` | stop `Reward` |

**Host · Reservations**

| Screen | Reads | Sends |
|---|---|---|
| `RV1-reservations` | count WAITING + the oldest `requestedAt` · `Reservation[]` today and tomorrow `{id, from, to, state, what, people}` + `Customer.name` · counts per day | — |
| `RV2-requests` | `Reservation[]` WAITING `{id, date, from, to, requestedAt, what, people, offer, specialRequests}` + `Customer{name, visitsCount}` | accept |
| `RV3-request` | `Reservation{…all, durationMin, price, teamMemberId → TeamMember.name, offer{discount, pays}}` · `Customer{name, avatarUrl, initials, avatarColor, visitsCount, lastVisitAt, phone, email}` | accept |
| `RV4-decline` | `Reservation{date, from, what}` · `Customer.name` | decline `{declineReason: FULLY_BOOKED \| CLOSED_THAT_DAY}` |
| `RV5-confirmed` | as RV3 | cancel (`cancelledBy: BUSINESS`) |
| `RV6-after-visit` | `Reservation{date, from, to, what, people, durationMin, price}` · `Customer{name, avatarUrl, initials, visitsCount, lastVisitAt}` | check `{state: DONE \| NO_SHOW}` |

**Customer · My activity**

| Screen | Reads | Sends |
|---|---|---|
| `MA1-upcoming` | `MyActivity.upcoming[]` = `Reservation{id, date, from, to, state, what, people, offer, place.name}` · tab counts | — |
| `MA2-rewards` | `MyActivity.rewards.ready[]` / `.usedOrEnded[]` = `RewardGrantView{rewardId, discount, title, validUntil, state, usedAt, place.name}` | — |
| `MA3-history` | `MyActivity.history[]` = `Reservation{id, date, from, state, what, people, declineReason, cancelledBy, myRating, place{name, businessId}}` | Rate → VR1 (the video review sends `ReviewCreateRequest`) |
| `MA4-reservation-waiting` | `Reservation{…all, durationMin, price, teamMemberId → TeamMember.name, offer{discount, pays}, specialRequests, place{businessId, name, type, address, phone, avatarUrl, avatarColor}}` | cancel (`cancelledBy: CUSTOMER`) |
| `MA5-reservation-confirmed` | as MA4 | cancel (`cancelledBy: CUSTOMER`) |
| `MA6-reward` | `RewardGrantView{discount, title, validUntil, place{businessId, name, type, city}}` | — (booking with it: `rewardGrantId`⚠) |

**Customer · Video review** — nothing is sent before Post review / Publish; the steps only change the draft.

| Screen | Reads | Sends |
|---|---|---|
| `VR1-stars`, `VR2-details` | the visit: `Reservation{id, what, date, place{businessId, name, category, avatarColor}}` · the aspects of `place.category` | — |
| `VR3-add-video` | as VR1 | **Post review** → `ReviewCreateRequest{reservationId, stars, liked, disliked}` |
| `VR4-video-added` | the picked clip (the device) | **Post without video** → as VR3 |
| `VR5-on-video` | signed-in `User{name}` · as VR1 | **Publish** → `ReviewCreateRequest{…, videoUploadId, title?, description?}` |
| `VR6-posted` | MA3 with `myRating` | — |

**Public · Profile reviews**

| Screen | Reads | Sends |
|---|---|---|
| `RP1-reviews-tab` | `BusinessProfile.stats{rating, reviewsCount}` · `ReviewsQuery{businessId, sort: NEWEST}` → `ReviewsPage{items: ReviewView[], total, nextCursor}` | — |
| `RP1S-sort` | — | a new `ReviewsQuery` with `sort` |
| `RP1F-filtered`, `RP1N-no-match` | `ReviewsQuery{…, withVideo?, stars?}` → `total` for the count line | — |
| `RP2-video-review`, `RP3-review-no-video` | the same `ReviewsPage` (swipe = next item, then `nextCursor`) · `ReviewView{author, stars, liked, disliked, visit, video?, title?, description?}` | **Report** → `ReportReview{reviewId}` (after the confirm) |

**Public · Map** (components only)

| Screen | Reads | Sends |
|---|---|---|
| `MP1-pill`, `MP1O-pill-one`, `MP1T-pill-two` | `MapLabelsQuery{bounds}` → `MapLabel[]{category, count}` (only the categories with places in view) | a label → `MapPlacesQuery` |
| `MP2-places`, `MP2L-places-20`, `MP2U-places-up` | `MapPlacesQuery{bounds, category, from, cursor?}` → `MapPlacesPage{items: MapPlace[], nextCursor}` · `MapPlace{name, avatarUrl?, initials, avatarColor, rating?, distanceMeters, offer?}` | — (a place opens its profile) |

**Public · Areas**

| Screen | Reads | Sends |
|---|---|---|
| `AR1-near-you` | `NearYouQuery{lat, lng}` → `{area: Area, pictureUrl}` (name, path, counts) | — (the area opens its profile; Open map opens its map) |
| `AR2-search-town`, `AR5-search-same-name` | `SearchPage.blocks` of type `AREA{area, partOf?}` and `AREA_GROUP{name, areas[]}`, then places | — |
| `AR3-town`, `AR6-city` | `Area{name, kind, path, counts, pictureUrl}` · `AreaPlacesQuery{areaId, cursor?}` → `PlaceResult[]` | — |
| `AR4-county` | `Area{…, inside[]}` · `AreaInsideQuery{areaId}` → `sections[{kind, total, top[]}]`; See all: `AreaInsideQuery{areaId, kind, cursor?}` | — |
| `NB1-bar-activity`, `NB2-bar-reservations` | the waiting dot: unseen My activity updates (A) or requests to answer (B) | — |

**Public · Search**

| Screen | Reads | Sends |
|---|---|---|
| `SR1-start` | `RecentSearch[]{query, searchedAt}` ⚠ | search `{q, tab: ALL}` · delete one recent `{query}` · clear all recents |
| `SR2-no-results` | `SearchRequest.q` (echo) · `SearchPage.blocks` empty | — |
| `SR3-all` | `SearchPage{blocks[], nextCursor}` (tab ALL): `PlaceResult{businessId, name, verified, category, subcategoryLabel, city, avatarUrl, openingHours, checkIn, checkOut}` · `VideoResult{itemId, itemType, title, businessName, price, priceUnit, people, durationMin, thumbnailUrl}` · `DealResult{offerId, type, title, discount, businessId, businessName, businessCategory, endsAt, quantityLeft, thumbnailUrl, firstDate, serviceIds⚠}` | search `{q, tab: ALL, cursor}` (next page) |
| `SR4-videos` | `SearchPage` (tab VIDEOS) of `VideoResult` | search `{q, tab: VIDEOS, cursor}` |
| `SR5-places` | `SearchPage` (tab PLACES) of `PlaceResult` | search `{q, tab: PLACES, cursor}` |
| `SR6-deals` | `SearchPage` (tab DEALS) of `DealResult`, `endsAt` ascending | search `{q, tab: DEALS, dealType: ALL\|EVENT\|COUPON, cursor}` |

**Profile · New post**

| Screen | Reads | Sends |
|---|---|---|
| `NP1-pick-video` | the device gallery (no backend) | — (the clip is uploaded on Publish) |
| `NP2-empty` | signed-in `User{name, username, avatarUrl}` | — |
| `NP3-written` | as NP2 · `PostTag` → `BusinessProfile{name}` + item name (labels) | publish `CreatePostRequest{videoUploadId, title (1–30), description? (0–100), tag?{businessId, itemType?, itemId?}}` |
| `NP4-tag-place` | `VisitForTag[]{businessId, name, verified, avatarUrl, category, what, itemType, itemId, date}` (DONE, newest first) · place search (A19 places + their services / rooms) | — (the tag is sent with publish / save) |
| `EP1-edit-post` | `Post{id, title, description, tag, video.thumbnailUrl}` (own post) · tag labels as NP3 | save `UpdatePostRequest{title (1–30), description? (0–100), tag? \| null}` |
| `EP2-delete-video` | `Post{title, tag → BusinessProfile.name + item name}` | delete `DeletePost{postId}` |

**Account · Create or sign in**

| Screen | Reads | Sends |
|---|---|---|
| `AU1-profile-signed-out` | signed-in state (none) | — |
| `AU2-email` | — | email check `EmailCheck{email}` → `{exists}` |
| `AU3-create-account` | `UsernameCheck` → `{available}` (while typing) | sign up `SignUpRequest{email, firstName, lastName, username, dateOfBirth, password}` |
| `AU4-date-of-birth` | today (for the age) | — (the date is sent with sign up) |
| `AU5-too-young` | `MIN_AGE` (16) | — (Create account disabled; the server refuses too) |

**Account · Notifications**

| Screen | Reads | Sends |
|---|---|---|
| `NT1-notifications` | `NotificationSettings{reminders, reviewRequests, rewardsOffers, quietHours{enabled, start, end, timeZone}}` | a switch: `NotificationSettingsUpdate{reminders \| reviewRequests \| rewardsOffers}` · Save quiet hours: `QuietHoursUpdate{enabled, start, end, timeZone}` |

**Admin · Dashboard (web)** — every request checks `AdminRole` on the server.

| Screen | Reads | Sends |
|---|---|---|
| `AD1-reviews` | `ReviewItem[]` PENDING oldest first (and APPROVED / REJECTED history) `{postId, title, author{name, username, role, memberSince, approvedBefore, rejectedBefore}, tag.label, uploadedAt, fileSizeMb, resolution}` · counts for the badges | `ReviewDecision{postId, decision, reason?}` · undo |
| `AD2-analytics` | `AnalyticsSummary{period, videos, people, reservations, health, previous, series}` | — (period switch: `period` 24H / 7D / 30D) |
| `AD3-host-approval` | `HostApplication[]` by state `{business, owner, documents, appliedAt}` · badge counts · System Health status | `HostDecision{applicationId, decision, reason?}` |

**Host · Coupons & events (create)** — nothing is sent before Create; the sheets only change the draft.

| Screen | Reads | Sends |
|---|---|---|
| `OF1-pick-video` | the device gallery (no backend) | — (the clip is uploaded with Create) |
| `OF2-coupon-empty`, `OF8-event-empty` | the business (`BusinessProfile{currency}`) | — |
| `OF3-value`, `OF4-usage-limit`, `OF9-capacity`, `OF10-booking-channel` | — | — (part of the draft) |
| `OF5-coupon-schedule`, `OF11-event-schedule` | today (business time zone) | — |
| `OF6-coupon-ready`, `OF12-event-ready` | — | — |
| `OF7-coupon-check`, `OF13-event-check` | — | create `OfferCreateRequest{businessId, type, videoUploadId, title, description, discount? \| capacity? + bookingChannel?, usageLimit?, schedule{startDate, endDate, startTime, endTime}}` → `Offer` → CE1 |

**Account · Convert to Business** — nothing is sent before Create Business Account; the steps only change the draft (except the certificate upload).

| Screen | Reads | Sends |
|---|---|---|
| `BC1-overview`, `BC7-ready` | the draft (which steps are done); the current Terms of Service version | create `BusinessApplicationRequest{cui, certificateUploadId, category, placeType, offers, name, phone?, bookingChannel, priceLevel, address, maxPartySize, venueCapacity, servicesOffered, openingHours, notifyWhenProcessed, termsAccepted, termsVersion}` → `HostApplication{state: PENDING}` (BC7 only) |
| `BC2-legal` | — | upload the certificate photo → `certificateUploadId` |
| `BC3*-category` | the three categories (fixed) | — (draft) |
| `BC4*-place-type` | the category's place types and offers (fixed lists) | — (draft) |
| `BC5-details` | country codes; the price levels ⚠; the map (OpenStreetMap) and address search | — (draft) |
| `BC5B-bookings`, `BC5BP-bookings-phone` | the phone from BC5 (to fill the By phone field) | — (draft: `bookingChannel` = the card in front when Continue is tapped) |
| `BK1-bookings-settings` | `BusinessProfile{bookingChannel, bookingChannelChangedAt}` | Switch to <plan>: `BookingChannelChange{bookingChannel}` (once a month, A31) |
| `BC6-hours` | — | — (draft) |

**Website · Landing page** — static, no API.

| Screen | Reads | Sends |
|---|---|---|
| `LP1-landing-desktop` | nothing (build settings only: store URLs, download link) | — (store clicks are counted by the `/get` redirect, A25) |
| `LP2-landing-phone` | nothing | — |

---

## Page: Profile (host)

### Screen · Host profile with Quick Actions (`HP-profile`, board *A · Medium*)

**Opens with:** `businessId` (the signed-in host's business).

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Profile photo | `BusinessProfile.avatarUrl` | `url?` | No photo → initials from `name` (*MH*). |
| Name | `BusinessProfile.name` | `string` | *Maestro Host* |
| Verified badge | `BusinessProfile.verified` | `bool` | Badge only when true. |
| Handle | `BusinessProfile.handle` | `string` | *@maestro_seed_host*. A pencil sits next to it (looks editable; the edit flow is not designed). |
| Posts count | `stats.posts` | `int` | *10* |
| Followers count | `stats.followers` | `int` | *1* |
| Following count | `stats.following` | `int` | *0*. **⚠ gap:** not in `06` (`stats` has posts, followers, rating, reviewsCount). |
| Quick Actions tiles | `BusinessProfile.category` | `enum` | The tiles are fixed. The **Services** tile reads **Rooms** and opens HR1 for ACCOMMODATION. |
| Icon tabs: Videos · Reviews · Reservations | — | — | Videos selected. The tab contents are not drawn on this board (Reservations = RV1). |
| Reservations tab badge | count of reservations in state `WAITING` | `int` | Amber badge on the calendar tab, hidden at 0 (drawn on RV1). |

**Inputs**

| Input | Type | Notes |
|---|---|---|
| Edit photo (pencil on the avatar) | image file | Upload a new profile photo. The picker / crop flow is not designed. |

**Actions:** upload the profile photo → update `avatarUrl`. Create post (+) → NP1 (Profile · New post). Settings and the Quick Actions **Calendar**, **Bookings**, **Hours** and **Coupons** tiles open screens that are not designed.

---

## Page: Services · Video flow (host)

### Screen 1 · Services (`HS1-services-list`, board *1 · Services*)

**Opens with:** `businessId`.

**Elements displayed** (one card per service)

| Element | Field | Type | Notes |
|---|---|---|---|
| Count | number of services | `int` | "2 services" (plural in the app). |
| Thumbnail | `Service.video.thumbnailUrl` | `url?` | No video → "No video yet" placeholder. A play icon is shown when a video exists. |
| Title | `Service.name` | `string` | Max 2 lines on the card. |
| Price | `Service.price` | `money` | *120 RON*. No unit on the card. |
| Guest number | `Service.peoplePerBooking` | `int` | *1* |
| Service time | `Service.durationMin` | `int` (minutes) | "60 min" computed in the app. |

**Inputs:** none.

**Actions:**
- the pencil on a card → HS4 with `serviceId`;
- **New service** → HS2 (create).

**⚠ gap:** the list order is not defined (proposal: creation order).

### Screen 2 · Add a video (`HS2-add-video`, board *2 · Add video*)

**Opens with:** mode `CREATE` (new service), or `ATTACH` / `REPLACE` for an existing `serviceId` (from HS4 **Add video** / HS3 **Change**).

**Elements displayed:** the phone's own videos (thumbnail + length) and the albums under **Recents**, with the "1 video · 0:24" footer. **All from the device gallery, nothing from the backend.**

**Inputs**

| Input | Type | Notes |
|---|---|---|
| Pick one clip | one local video file | Single selection. |

**Actions**
- **Next** → upload the clip. The backend returns `Video { id, url, thumbnailUrl, durationSec }`. The clip is attached to the service on Save (HS3 / HS4).
- **Skip** → continue with no video.
- **⚠ gap:** upload endpoint, accepted formats, maximum length and size, and transcoding / thumbnail generation are not defined.

### Screen 3 · Service details — create (`HS3-service-details`, board *3 · Service details*)

**Opens with:** the clip picked on HS2 (or none after Skip) and the business's team members.

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Video thumbnail | `Video.thumbnailUrl` | `url` | **Change** → HS2. When there is no video, an **Add video** tile shows instead (as on HS4). |
| Team members ("Who does it") | `TeamMember[]`: `TeamMember.id`, `.name`, `.avatarUrl?`, `.initials`, `.avatarColor` | list | All team members of the business. The selected ones get a green check; the others are greyed. |
| Included count | `included.length` | `int` | "Included · 10". |
| "+6 more" | `included.length − 4` | `int` | Computed in the app. The first 4 items are shown. |

**Inputs**

| Input | Field | Type | Required | Notes |
|---|---|---|---|---|
| Title | `Service.name` | `string` | yes | Placeholder "Name your service". **⚠ gap:** max length (proposal 40; the cards clamp to 2 lines). |
| Description | `Service.shortDescription` | `string` | **⚠** | Shown as the video caption (max 2 lines). **⚠ gap:** required? max length (proposal 120). |
| Price | `Service.price.amount` | decimal | yes | Currency = the business currency (RON). |
| Price unit | `Service.price.unit` | `enum(VISIT\|PERSON)` | yes | "/ visit ▾" picker. |
| Duration | `Service.durationMin` | `int` (minutes) | yes | The row opens a picker (not designed). **⚠ gap:** allowed steps (5 / 15 min?) and maximum. |
| People per booking | `Service.peoplePerBooking` | `int` | yes | − / + stepper, min 1. **⚠ gap:** maximum. |
| Labels · Included | `Service.included` | `string[]` | no | Chips. **Add** adds an item; tapping a chip edits or removes it (the item editor is not designed). |
| Labels · Not included | `Service.notIncluded` | `string[]` | no | Same. |
| Labels · Not allowed | `Service.notAllowed` | `string[]` | no | Same. |
| Team members ("Who does it") | `Service.teamMemberIds` | `string[]` | **⚠** | Multi-select. Same data as the TM3 services checklist. **⚠ gap:** at least one required? |

**Actions:** **Save service** → create `Service { name, shortDescription, price { amount, currency, unit }, durationMin, peoplePerBooking, included[], notIncluded[], notAllowed[], teamMemberIds[], videoId? }`. The backend returns the new service; the app goes back to HS1.

**⚠ gaps (data used elsewhere that this form never asks for):**
- `Service.category` (*Hair*, *Beard*, *Massage*) drives the R1 / F1 category tiles;
- `Service.price.from` ("from 70 RON" on public cards);
- how a service is linked to coupons and events (`Offer.appliesTo.serviceIds`).

### Screen 4 · Edit service — no video yet (`HS4-edit-service`, board *Edit service · no video yet*)

**Opens with:** `serviceId` → load the `Service`.

**Elements displayed:**
- every HS3 field with its current value (*Beard trim*, *Clean beard shape…*, *50 RON / visit*, *30 min*, *1*, Included · 2, Not included, Not allowed, Who does it with Andrei selected);
- an **Add video** tile, because the service has no video (with a video, the thumbnail + **Change** shows as on HS3);
- team members as on HS3.

**Inputs:** the same as HS3.

**Actions**
- **Save changes** → update the `Service` (changed fields).
- **Delete service** (red trash in the header) → delete the `Service`. The confirmation is not designed. **⚠ gap:** what happens to future reservations and to offers linked to it.
- **Add video** → HS2 (`ATTACH`).

### Screen 5 · Rooms (`HR1-rooms-list`, board *1 · Rooms*) — accommodation hosts

**Opens with:** `businessId`.

**Elements displayed** (one card per room)

| Element | Field | Type | Notes |
|---|---|---|---|
| Count | number of rooms | `int` | "2 rooms" |
| Thumbnail | `Room.video.thumbnailUrl` | `url?` | No video → "No video yet". |
| Title | `Room.name` | `string` | Max 2 lines (*Family Room with Balcony*). |
| Price | `Room.pricePerNight` | `money` | "/ night" is added by the app. |
| Guest number | `Room.guestsMax` | `int` | *2*, *4* |

**Actions:**
- the pencil → HR4 with `roomId`;
- **New room** → HR2.

### Screen 6 · Add a video — room (`HR2-add-video`)

**Opens with:** mode `CREATE`, `ATTACH` or `REPLACE` for a `roomId`.

Same as HS2 (device gallery, single pick, **Next** uploads, **Skip**).

### Screen 7 · Room details — create (`HR3-room-details`, board *3 · Room details*)

**Opens with:** the clip from HR2 (or none).

**Elements displayed:**
- the video thumbnail + **Change**;
- the included count ("Included · 18") and "+14 more" (`included.length − 4`, computed in the app).

**Inputs**

| Input | Field | Type | Required | Notes |
|---|---|---|---|---|
| Title | `Room.name` | `string` | yes | Placeholder "Name your room". **⚠ gap:** max length. |
| Description | `Room.shortDescription` | `string` | **⚠** | Video caption. |
| Price per night | `Room.pricePerNight.amount` | decimal | yes | The unit is fixed "/ night"; currency of the business. |
| Guests | `Room.guestsMax` | `int` | yes | − / + stepper, min 1. **⚠ gap:** maximum. |
| Labels · Included | `Room.included` | `{ group, item }[]` | no | **⚠ gap:** the form adds plain chips with no **group**, but PA3 shows Included grouped (Bedroom, Bathroom, Kitchen, Comfort & tech, Outside). A group picker or an amenity checklist is needed. |
| Labels · Not included | `Room.notIncluded` | `string[]` | no | |
| Labels · Not allowed | `Room.notAllowed` | `string[]` | no | |

Rooms have **no** duration and **no** team members.

**Actions:** **Save room** → create `Room { name, shortDescription, pricePerNight, guestsMax, included[], notIncluded[], notAllowed[], videoId? }`.

### Screen 8 · Edit room — no video yet (`HR4-edit-room`, board *Edit room · no video yet*)

**Opens with:** `roomId` → load the `Room`.

**Elements displayed:** every HR3 field with its current value (*Family Room with Balcony*, *380 RON / night*, *4 guests*, Included · 3), plus the **Add video** tile.

**Inputs:** the same as HR3.

**Actions:**
- **Save changes** → update the `Room`;
- **Delete room** (trash) → delete the `Room` (confirmation not designed);
- **Add video** → HR2.

---

## Page: Public · Profiles (customer view of a business)

The profile header is the same on PA1, PS1 and PF1 and is described once, under PA1.

### Screen 1 · Accommodation profile · Rooms (`PA1-profile-rooms`, board *Public profile · Accommodation · Rooms*)

**Opens with:** `businessId` (or `handle`).

**Elements displayed — profile header (shared)**

| Element | Field | Type | Notes |
|---|---|---|---|
| Handle (top bar) | `BusinessProfile.handle` | `string` | *@stay_host_brasov* |
| Profile photo | `BusinessProfile.avatarUrl` | `url?` | Placeholder icon when there is none. |
| Name | `BusinessProfile.name` | `string` | |
| Category line | `BusinessProfile.category` + `BusinessProfile.subcategoryLabel?` | `enum` + `string?` | *Accommodation*; *Services · Barber & salon*; *Food & Beverage · Restaurant* |
| Posts | `BusinessProfile.stats.posts` | `int` | |
| Followers | `BusinessProfile.stats.followers` | `int` | |
| Rating | `BusinessProfile.stats.rating?`, `BusinessProfile.stats.reviewsCount` | `number?`, `int` | "★ 4.6 · 38 reviews" (the average, one decimal); "–" and "No reviews yet" when there are no reviews. Tap → the Reviews tab (RP1). |
| Follow button state | `viewer.isFollowing` | `bool` | **⚠ gap:** not in `06` (Follow / Following). |
| Map | `BusinessProfile.address.lat`, `BusinessProfile.address.lng` | `number` | OpenStreetMap tiles. The pin icon comes from `BusinessProfile.category`. |
| Address | `BusinessProfile.address.line` (+ `.city`) | `string` | Tap = copy. |
| Hours cell | ACCOMMODATION: `BusinessProfile.checkIn`, `BusinessProfile.checkOut` · others: `BusinessProfile.openingHours` + now | `time` / `WeeklyHours` | "Check-in 14:00 · Check-out 11:00", or the opening status (see PS1). |
| Price level | `BusinessProfile.priceLevel` | `int 1–4` | Shown as Budget / Moderate / Expensive / Luxury. |

**Elements displayed — Rooms tab** (tabs: Videos · Rooms · Coupons · Reviews)

| Element | Field | Type | Notes |
|---|---|---|---|
| Count | number of rooms | `int` | "2 rooms" |
| Thumbnail | `Room.video.thumbnailUrl` | `url?` | Play button over it. |
| Title | `Room.name` | `string` | |
| Price | `Room.pricePerNight` | `money` | "/ night" is added by the app. |
| Guest number | `Room.guestsMax` | `int` | |

**Inputs:** the selected tab (local).

**Actions**
- **Follow / Unfollow** → toggle following this business (**⚠ gap:** endpoint).
- **Call** → the phone dialer with `phone`.
- Copy the address (on the device).
- A card, its play button or **Details** → PA2 with `roomId`.
- The **Videos** tab and the **More (⋮)** menu are not designed. **Coupons** = CE1. **Reviews** = RP1 (`docs/24-profile-reviews.md`).

### Screen 2 · Room video · Call on the side (`PA2-room-video`, board *Rooms video · Call on the side*)

**Opens with:** `roomId` (and its `Video`).

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Video | `Video.url`, `Video.thumbnailUrl` (poster) | `url` | Full screen. Mute is local. |
| Likes | `Video.likes`, `viewer.hasLiked` | `int`, `bool` | **⚠ gap:** `hasLiked` is not in `06`. |
| Business avatar, name, handle | `BusinessProfile.avatarUrl` (or initial), `BusinessProfile.name`, `BusinessProfile.handle` | | |
| Caption | `Room.shortDescription` | `string` | Max 2 lines. |
| Included chips | `Room.included[0..1].item` | `string` | The first 2 items. |
| "+16 more" | `Room.included.length − 2` | `int` | Computed in the app → PA3. |
| Views · date | `Video.views`, `Video.publishedAt` | `int`, `datetime` | "5 views · Oct 21, 2026" |
| Info bar | `Room.name`, `Room.guestsMax`, `Room.pricePerNight` | | "Double Room · 2 guests · 250 RON / night" (not tappable). |

**Actions**
- **Like / unlike** → backend.
- **Call** → dialer.
- **⚠ gap:** count a view (when, and how often per viewer).
- **More (⋮)** is not designed.
- **X** → PA1.

### Screen 3 · Room · what is included (sheet) (`PA3-room-included`, board *Included · full list*)

**Opens with:** `roomId`.

**Elements displayed**
- Count "What's included · 18" (`included.length`).
- Subtitle: `Room.name` · `guestsMax` · `pricePerNight`.
- **Included grouped:** for each `group` (Bedroom, Bathroom, Kitchen, Comfort & tech, Outside), its icon and name, then its items. **⚠ gap:** a group enum is needed, see HR3.
- **Not included** (`notIncluded[]`) and **Not allowed** (`notAllowed[]`).

**Inputs / Actions:** none (close only).

### Screen 4 · Services profile (`PS1-profile-services`, board *Public profile · Services · Book now*)

**Opens with:** `businessId`.

**Elements displayed:** the PA1 profile header, with:
- the **opening status** in the hours cell: `openingHours` + now → "Open now · Closes 20:00" / "Closes soon · Until 22:30" / "Closed · Opens 09:00". The chevron opens the weekly hours sheet (not designed).
- tabs Videos · Services · Coupons · Reviews.

**Services tab**

| Element | Field | Type | Notes |
|---|---|---|---|
| Count | number of services | `int` | "2 services" |
| Thumbnail | `Service.video.thumbnailUrl` | `url?` | No video → the icon of `Service.category` (scissors). |
| Title | `Service.name` | `string` | |
| Team avatars | `Service.teamMemberIds` → `TeamMember.avatarUrl` / `TeamMember.initials` / `TeamMember.avatarColor` | list | Avatar stack (*A R*). ACTIVE members only. |
| Price | `Service.price` (+ `Service.price.from`) | `money` | "from 70 RON" when `Service.price.from` is true. |
| Guest number | `Service.peoplePerBooking` | `int` | |
| Service time | `Service.durationMin` | `int` | |

**Actions**
- **Book now** → not designed for services (open question #2).
- **Follow**, copy address and hours as on PA1.
- A card with a video → F2; a card without a video → F3 (the booking skips the video).

### Screen 5 · Food & Beverage profile (`PF1-profile-fnb`, board *Public profile · Food & Beverage · About + Book now*)

**Opens with:** `businessId`.

**Elements displayed:** the profile header only (category *Food & Beverage · Restaurant*, opening status *Closes soon · Until 22:30*, price level *Expensive*). No tabs and no content grid.

**Actions:**
- **Book now** → TB1;
- **Follow**, copy address and hours as above.

---

## Page: Public · Salon (customer books a service)

### Screen 1 · R1 · Services, team member picked (`R1-services-stylist-picked`, board *R1 · Services · Andrei picked*)

**Opens with:** `businessId` and the team member already picked (a regular customer's usual stylist).
- **⚠ gap:** how the app knows the customer's usual stylist is not decided (open question #10; proposal: the team member of their last DONE reservation).

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Business name + verified (top bar) | `BusinessProfile.name`, `BusinessProfile.verified` | | |
| Team filter | **Everyone** + ACTIVE `TeamMember[]`: `TeamMember.id`, `.name`, `.avatarUrl` / `.initials` / `.avatarColor` | list | The picked person has the ring; the others are greyed. PAUSED members are not listed. |
| Category tiles | `Service.category` values + count per category for the picked member | `{ category, count }[]` | *All 2 · Hair 1 · Beard 1 · Massage 0*. A count of 0 is disabled. **⚠ gap:** each tile shows a cover image; its source (per category? per business?) and the category list are not defined. |
| Service cards | as on PS1, filtered to `Service.teamMemberIds ∋ pickedMember` | | |

**Inputs**

| Input | Type | Notes |
|---|---|---|
| Team member filter | `TeamMember.id \| EVERYONE` | **Everyone** → F1 (the first-visit path). |
| Category filter | `Service.category \| ALL` | |

**Actions:** a card → R2 (`serviceId`, `teamMemberId`). A card without a video → R3.

### Screen 2 · R2 · Service video (regular) (`R2-video`, board *R2 · Video · Book on the side…*)

**Opens with:** `serviceId`, `teamMemberId`.

**Elements displayed:** as PA2, but for the service:
- `Video.url` and its poster;
- likes and `hasLiked`;
- business avatar, name and handle;
- caption = `Service.shortDescription`;
- the first 2 `included` items + "+8 more" (`included.length − 2`) → SV;
- views · date;
- info bar = `Service.name`, **the picked team member's name**, `durationMin`, `peoplePerBooking` ("1 person") and `price`.

**Actions:**
- **Book** (side rail) → R3;
- **Like**;
- count a view (**⚠ gap** as PA2);
- **More** is not designed.

### Screen 3 · R3 · Pick a time (regular) (`R3-pick-time`, board *R3 · Pick a time · Andrei highlighted*)

**Opens with:** `serviceId`, `teamMemberId`.

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Title | `Service.name` | `string` | "Book Haircut" |
| Duration, price (top right) | `Service.durationMin`, `Service.price` | | |
| Who · picked person | `TeamMember.avatarUrl` / `.initials`, `TeamMember.name` + `nextFree(member, service)` | `datetime` | *Andrei 14:30*. Check badge. |
| Who · "Can replace <name>" | the other ACTIVE `TeamMember[]` in `Service.teamMemberIds`, each with `TeamMember.name`, avatar and `nextFree(member, service)` | list | *Radu 16:15*. Readable, not greyed. |
| Month label | month of the visible week | | "When · October 2026" |
| Week strip | `DayAvailability[]` (per member) for 7 days: `DayAvailability.date`, `.state(OPEN\|CLOSED\|FULLY_BOOKED)`, has a FREE slot | list | Green dot = free slots. Closed and fully booked days are struck through and disabled. |
| Time slots | `Slot[]` for the day and member: `Slot.start`, `Slot.end`, `Slot.state(FREE\|TAKEN)` | list | Grouped Morning / Afternoon / Evening. A group with no FREE slot is hidden. TAKEN = struck through. The earliest FREE slot is preselected. |
| Bottom bar | the chosen `date`, `TeamMember.name`, `Slot.start – Slot.end` (start + `Service.durationMin`) | | "Thu, 22 Oct · with Andrei / 14:30 – 15:30" |

**Inputs**
- **Who:** the picked person or a "Can replace" person (`teamMemberId`).
- Previous / next week.
- Day (`date`).
- Time slot (`start`).

**Actions**
- Load availability per member and week (**⚠ gap:** the endpoint, and how far ahead booking is allowed).
- **Confirm** → creates the booking request `{ businessId, serviceId, teamMemberId, date, from, to }` + customer details. It becomes a `Reservation` in state WAITING (see Reservations).
- **⚠ gap:** the screen after Confirm (customer details, sign-in) is not designed for services (open question #1).
- R3 has no offers yet (open question #14).

### Screen 4 · SV · Service · what is included (sheet) (`SV-included`, board *Included · full list (from “+8 more”…)*)

**Opens with:** `serviceId`.

**Elements displayed:**
- count "What's included · 10";
- subtitle `Service.name` · `durationMin` · `price`;
- the full `included[]` (flat, no groups);
- `notIncluded[]` and `notAllowed[]`.

**Actions:** close only.

### Screen 5 · F1 · Services, Everyone (`F1-services-everyone`, board *F1 · Services · Everyone*)

**Opens with:** `businessId`.

**Elements displayed:** as R1, but with **Everyone** selected:
- the category counts cover all services (*All 4 · Hair 2 · Beard 1 · Massage 1*);
- every service card is shown (*Haircut, Beard trim, Kids haircut "from 70 RON", Couples massage 2 people · 90 min*).

**Inputs:** team member (→ R1) and category filter.

**Actions:** a card → F2 (or F3 when the service has no video).

### Screen 6 · F2 · Service video (first visit) (`F2-video`, board *F2 · Video · Book on the side…*)

**Opens with:** `serviceId`.

As R2, but the info bar has **no** team member name (`name`, `durationMin`, `peoplePerBooking`, `price`).

**Actions:**
- **Book** → F3;
- "+8 more" → SV;
- **Like**.

### Screen 7 · F3 · Choose a stylist (`F3-choose-stylist`, board *F3 · Choose a stylist*)

**Opens with:** `serviceId`.

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Service line | `Service.name`, `Service.durationMin`, `Service.price` | | |
| Anyone | the earliest `nextFree(member, service)` across `Service.teamMemberIds` | `datetime` | "First free stylist · Today 14:30" |
| Person card | `TeamMember.avatarUrl` / `.initials`, `.name`, `.role`, `.yearsExperience`, `.specialties[]`, `.rating`, `.reviewsCount`, `.languages[]` + `nextFree(member, service)` | | *Andrei · Barber · 8 years · Fades / Beard trims / Classic cuts · 4.9 (38) · RO · EN · Today 14:30*. ACTIVE members who do the service only. |
| Bottom bar | the chosen person + their next free | | "With Andrei · next free / Today 14:30" |

**Inputs:** **Anyone** or one person (single choice).

**Actions:** **Pick a time** → F4 with `serviceId` + `teamMemberId` (or `ANY`).

**⚠ gap:** who edits `role`, `yearsExperience`, `specialties` and `languages` is not designed (open question #24).

### Screen 8 · F4 · Pick a time · Any time (`F4-pick-time`, board *F4 · Pick a time · Any time*)

**Opens with:** `serviceId`, `teamMemberId`.

**Elements displayed:** everything on R3 (title, duration, price, Who + Can replace with next free, month, week strip, time slots, bottom bar), plus **Choose an offer** for the selected day:

| Element | Field | Type | Notes |
|---|---|---|---|
| **Any time** card | the bookable range that day | `time–time` | "All times · 13:00 – 20:00". **⚠ gap:** define the source (the member's working hours or the business opening hours that day). |
| **Coupon** card | `Offer` (type COUPON): `Offer.id`, `Offer.discount`, that day's `Offer.windows[]` | | "15% OFF · 14:00 – 16:00 · 18:00 – 19:00". Only offers with `appliesTo.serviceIds ∋ serviceId` on that date. |
| **Event** card | `Offer` (type EVENT): `Offer.id`, `Offer.title`, that day's `Offer.sittings[]` | | "Late cuts · 19:00 – 20:00 · 20:00 – 21:00" |

**Inputs:**
- everything on R3;
- the **offer** (`ANY` \| `offerId`, radio; the others are greyed 0.4).

**Actions:** **Confirm** → booking request `{ serviceId, teamMemberId, date, from, to, offerId?, sittingId? }`.

### Screen 9 · F4C · Pick a time · coupon chosen (`F4C-pick-time-coupon`, board *F4 · Pick a time · 15% OFF (coupon)*)

**Opens with:** `serviceId`, `teamMemberId`, `date`, `offerId` (the coupon).

As F4 with the coupon chosen:
- **times are grouped by coupon window** ("14:00 – 16:00" with the discount sticker), showing only FREE / TAKEN slots inside each window;
- the bottom bar adds the sticker (`discount`).

**Inputs:** a slot inside a window.

**Actions:** **Confirm** with `offerId`.

### Screen 10 · F4E · Pick a time · event chosen (`F4E-pick-time-event`, board *F4 · Pick a time · Late cuts (event)*)

**Opens with:** `serviceId`, `teamMemberId`, `date`, `offerId` (the event).

As F4 with the event chosen. Instead of times, the screen shows **spots**:
- "Spots · 60 min" (spot length);
- spot buttons with `from – to` and `spotsLeft` ("1 spot left"). A spot with no place left is hidden.

The bottom bar shows the event title.

**Inputs:** one spot (`sittingId`).

**Actions:** **Confirm** with `offerId` + `sittingId`.

**⚠ gap:** in `06`, `sittings.seatsLeft` is named for tables. Services use the same field as "spots left", so confirm the name.

---

## Page: Public · Coupons & Events

### Screen 1 · Coupons & Events tab (`CE1-coupons-events`, board *Coupons & Events tab · final*)

**Opens with:** `businessId` (a profile tab).

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Filter tiles | count of offers per type | `{ all, events, coupons }` | *All 6 · Events 3 · Coupons 3*. The Events and Coupons tile images are bundled in the app (`assets/tiles/`), not sent by the backend. |
| Card media | `Offer.video.thumbnailUrl` | `url?` | Play button. **⚠ gap:** the card when an offer has no video. |
| Discount sticker | `Offer.discount` | `{ type, value, currency? }` | Coupons only: "20% OFF", "10 RON OFF". |
| Title | `Offer.title` | `string` | 1 line. |
| Time left | `Offer.endsAt` vs now | `datetime` | "Today" / "1 day" / "n days"; red at Today and 1 day. |
| Quantity left | `Offer.quantityLeft` | `int` | Ticket icon + number. |

**Inputs:** filter (All / Events / Coupons).

**Actions:**
- a card → the coupon / event video with **Get coupon / Get ticket** (not designed, open question #3; **⚠ gap:** how a customer claims a coupon or ticket, and what `quantityLeft` counts);
- the profile tab set differs from PA1 / PS1 (open question #12).

---

## Page: Public · Table booking (Food & Beverage)

### Screen 1 · Pick a date (`TB1-pick-date`, board *1 · Pick a date*)

**Opens with:** `businessId` (from PF1 **Book now**).

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Business line | `BusinessProfile.name` | `string` | "Maestro Bistro · free to book". **⚠** "free to book" is fixed copy today; it would need a field if deposits come (open question #19). |
| Month label + month grid | `DayAvailability[]` (tables) for the month: `DayAvailability.date`, `.state(FREE\|FEW_LEFT\|FULL\|CLOSED)` | list | Past days are light and not tappable. Today has a ring. **No offer icons in the cells**, but each cell's accessibility label names that day's offers ("free tables, event: Live jazz night"), so the app needs to know which offers fall on each date (from the month list below). |
| Previous / next month | `RestaurantBookingSettings.bookingHorizonMonths` | `int` | Previous is disabled on the current month; next stops at the horizon. |
| "Events & coupons in <month>" list | `Offer[]` active in the month: `Offer.id`, `.type`, `.title`, its dates (`windows[].date` / `sittings[].date`) and the first start time or window | list | Row: date badge (*FRI 23*, *MON–FRI 26–30*) · title (*Wine tasting*, *20% OFF lunch*) · "Mon, 26 Oct · from 19:00" or "Mon 26 – Fri 30 Oct · 12:00 – 15:00" · type icon (event / coupon). |
| Bottom bar | the chosen date | `date` | "Your date · Mon, 26 Oct" |

**Inputs:**
- month (previous / next);
- date (a FREE or FEW_LEFT day);
- or an offer row, which picks its first day + that offer.

**Actions:** **Choose a time** → TB2 with `date` (+ `offerId` when a row was tapped). **⚠ gap:** "few left" threshold (open question #17).

### Screen 2 · Guests & time · Any time (`TB2-guests-time-any`, board *2 · Guests & time · Any time*)

**Opens with:** `businessId`, `date`, `offerId?`.

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Business line | `BusinessProfile.name` | | |
| Week strip | `DayAvailability[]` (tables) for 7 days from today: `.date`, `.state` | list | "Today" label; dot green FREE / amber FEW_LEFT; CLOSED / FULL struck through. |
| Guests | the chosen number + `RestaurantBookingSettings.capacity` | `int`, `int` | "Location maximum capacity · 40". The stepper max = capacity. |
| Offer · **Any time** | `RestaurantBookingSettings.services[]`: `.name`, `.from`, `.to` | list | "Lunch 12:00 – 16:00 · Dinner 17:30 – 23:00" |
| Offer · coupon | `Offer` (COUPON): `Offer.id`, `.discount`, that day's `.windows[]` | | "20% OFF · 12:00 – 14:00 · 17:30 – 18:30" |
| Offer · event | `Offer` (EVENT): `Offer.id`, `.title`, that day's `.sittings[]` (`from`, `to`) | | "Wine tasting · 19:00 – 20:30 · 21:00 – 22:30" |
| Time slots | `TimeSlot[]` per service period **for the chosen guest count**: `TimeSlot.start`, `TimeSlot.state(FREE\|TAKEN)` | list | Grouped Lunch / Dinner. TAKEN struck through. |
| Hold note | `RestaurantBookingSettings.tableHoldMin` | `int` | "Tables are held for 1 h 30 min." |
| Bottom bar | `date` · `guests` · `TimeSlot.start – (start + tableHoldMin)` | | "Mon, 26 Oct · 2 guests / 20:00 – 21:30" |

**Inputs**

| Input | Type | Notes |
|---|---|---|
| Day | `date` | Week strip, previous / next week. |
| Guests | `int` 1…capacity | Changing it reloads the slots. With an offer, also `minGuests` / `maxGuests`. |
| Offer | `ANY \| offerId` | Radio. |
| Time | `TimeSlot.start` (or `Offer.sittings[].id`) | |

**Actions:**
- load availability for `{ date, guests }`;
- **Continue** → TB3 with `{ date, from, to, guests, offerId?, sittingId? }`.

### Screen 3 · Guests & time · coupon (`TB2C-guests-time-coupon`, board *2 · Guests & time · 20% OFF (coupon)*)

**Opens with:** `businessId`, `date`, `guests`, `offerId` (the coupon).

As TB2 with the coupon chosen:
- the slots are grouped **by coupon window** ("12:00 – 14:00" + sticker);
- the bottom bar adds the discount sticker.

**Continue** → TB3C.

### Screen 4 · Guests & time · event (`TB2E-guests-time-event`, board *2 · Guests & time · Wine tasting (event)*)

**Opens with:** `businessId`, `date`, `guests`, `offerId` (the event).

As TB2 with the event chosen. **Sittings** replace the times:
- "Sittings · 1 h 30 min" (sitting length = `to − from`);
- buttons with `from – to` and `seatsLeft` ("12 seats left"). **A sitting with `seatsLeft < guests` is hidden.**

The bottom bar shows the event title.

**Inputs:** one sitting (`sittingId`).

**Continue** → TB3E.

### Screen 5 · Your details · Any time (`TB3-details-any`, board *3 · Your details · Any time*)

**Opens with:** `{ businessId, date, from, to, guests, offerId?, sittingId? }`.

**Elements displayed:**
- business line;
- **summary**: date tile (weekday, day, month), `from – to`, guests ("2 guests"), duration (`tableHoldMin` or sitting length, "1 h 30 min");
- **Change** → back to TB2 in the same state.

**Inputs**

| Input | Field | Type | Required | Notes |
|---|---|---|---|---|
| First name | `TableBookingRequest.firstName` | `string` | yes | Two separate fields, never "Full name". |
| Last name | `TableBookingRequest.lastName` | `string` | yes | |
| Country code | `TableBookingRequest.phone.country` | ISO country (default RO, +40) | yes | Picker (the list is not designed). |
| Phone number | `TableBookingRequest.phone.number` | `string` (tel) | yes | **⚠ gap:** format and validation (open question #16). |
| Email | `TableBookingRequest.email` | `string` (email) | yes | |
| Special requests | `TableBookingRequest.specialRequests` | `string` | no | Max 1000; "0 / 1000" counter. |

**Actions**
- **Confirm reservation** → `TableBookingRequest { businessId, date, from, to, guests, offerId?, sittingId?, firstName, lastName, phone { country, number }, email, specialRequests? }`.
- The backend creates a `Reservation` in state WAITING and returns its id (needed by TB4 and My activity).
- **⚠ gaps:** error states (#16); whether the fields are pre-filled from the signed-in customer's account; whether a guest without an account can book.

### Screen 6 · Your details · coupon (`TB3C-details-coupon`, board *3 · Your details · 20% OFF*)

**Opens with:** as TB3, with `offerId` (the coupon).

As TB3, plus the **coupon strip** under the summary: `Offer.discount` + " your bill" ("20% OFF your bill") and "Valid <the `Offer.windows[]` entry that holds `from`> · applied at the restaurant".

**Inputs / Actions:** as TB3. The `TableBookingRequest` carries `offerId`.

### Screen 7 · Your details · event (`TB3E-details-event`, board *3 · Your details · Wine tasting*)

**Opens with:** as TB3, with `offerId` + `sittingId` (the event sitting).

As TB3, plus the **event strip**: `Offer.title` + "Sitting `Offer.sittings[].from – to` · `guests` seats held for you".

**Inputs / Actions:** as TB3. The `TableBookingRequest` carries `offerId` + `sittingId`.

### Screen 8 · Booked (`TB4-booked`, board *4 · Reserved*)

**Opens with:** the `reservationId` returned by TB3.

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Title | — | — | Fixed copy (*Succesfully Booked*). **⚠** Now that every booking is a request, this should say "Request sent" while WAITING (open questions #15, #36). |
| "<Business> is expecting you." | `BusinessProfile.name` | `string` | |
| Date · time | `Reservation.date`, `Reservation.from – Reservation.to` | | "Mon, 26 Oct · 20:00 – 21:30" |
| Guests | `Reservation.people` | `int` | |
| Address | `BusinessProfile.address.line` | `string` | Copy button. |
| Call the restaurant | `BusinessProfile.phone` | `string` | Opens the dialer. |

**Actions**
- **Add to calendar** → a calendar event on the phone (no backend). **⚠** My activity (MA5) dropped Add to calendar because the feature is not built; confirm it for TB4 too.
- **Done** / **X** → PF1.

---

## Page: Host · Team

### Screen 1 · Team (`TM1-team-list`, board *1 · Team (list, one Invite button)*)

**Opens with:** `businessId`.

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Subtitle | `BusinessProfile.name` + number of team members | `string`, `int` | "Maestro Host · 4 people" (invites not counted). |
| Section counts | count of `TeamMember` per `TeamMember.status` + count of PENDING `TeamInvite` | `int` | "Active · 3", "Paused · 1", "Invites · 1". An empty section is hidden. |
| Member avatar + status dot | `TeamMember.avatarUrl` / `.initials` / `.avatarColor`, `TeamMember.status` | | Green dot ACTIVE, amber dot PAUSED. |
| Name | `TeamMember.name` | `string` | |
| Owner chip | `TeamMember.isOwner` | `bool` | |
| "@username · Role" | `TeamMember.username`, `TeamMember.role` | `string` | The signed-in person's own row says "@username · You". **⚠ gap:** link `TeamMember.userId` ↔ signed-in user. |
| Status word | `TeamMember.status` | `enum(ACTIVE\|PAUSED)` | |
| "N services" | number of `Service` whose `Service.teamMemberIds` holds this member | `int` | |
| Invite row | `TeamInvite.id`, `TeamInvite.username`, `TeamInvite.state = PENDING`, `TeamInvite.invitedAt` | | "Invited · waiting for an answer". Newest first. |

**Inputs:** none.

**Actions**
- A person → TM3 with `teamMemberId`.
- **Invite to team** → TM2.
- **Cancel** on an invite → `TeamInvite.state = CANCELLED`.

### Screen 2 · Invite to team (sheet) (`TM2-invite`, board *2 · Invite to team (sheet)*)

**Opens with:** `businessId` (over TM1).

**Inputs**

| Input | Type | Notes |
|---|---|---|
| Username search | `string` | Opens with the keyboard; clear (X). **⚠ gap:** minimum characters, debounce, privacy of usernames (open question #25). |

**Elements displayed:**
- result count ("2 people");
- each result: avatar (`avatarUrl` / initial), `name`, `@username`, and its invite state:
  - can invite → **Invite**;
  - already has a PENDING invite → "✓ Invited".
- People already in the team are not listed (proposal).

**Actions**
- Search users by username → `{ userId, name, username, avatarUrl?, inviteState }[]`.
- **Invite** → create `TeamInvite { businessId, userId / username }`, state PENDING. It appears under **Invites** on TM1.
- **⚠ gap:** how the invited person receives and accepts the invite (open question #23).

### Screen 3 · Team member (`TM3-team-member`, board *3 · Team member (status, services)*)

**Opens with:** `teamMemberId`.

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Avatar + status dot | `TeamMember.avatarUrl` / `.initials` / `.avatarColor`, `TeamMember.status` | | |
| Name, username | `TeamMember.name`, `TeamMember.username` | `string` | |
| Status chip | `TeamMember.status` | `enum` | |
| "Joined Mar 2025" | `TeamMember.joinedAt` | `datetime` | |
| "Customers can book <name>" | `TeamMember.name` (first name) | `string` | Inside the Active card. |
| Services · N of M | every `Service` of the business: `Service.id`, `.name`, `.durationMin`, `.price` (+ `.price.from`), and whether `Service.teamMemberIds` holds this member | list | "Haircut · 60 min · 120 RON" ✓ |

**Inputs**

| Input | Type | Notes |
|---|---|---|
| Status | `enum(ACTIVE\|PAUSED)` | Radio cards. The owner's screen hides Paused (proposal). |
| Services checklist | `Service.id[]` this member does | The same data as "Who does it" on HS3 / HS4. |

**Actions**
- **Save changes** → update `TeamMember.status` and the member's services (adds / removes this member in each `Service.teamMemberIds`).
- **Remove from team** → remove the member (hidden for the owner). The confirmation is not designed.
- **⚠ gap:** what happens to their future reservations (open question #22).
- **⚠ gap:** role / experience / specialties / languages are not edited here (#24).

---

## Page: Host · Customers & rewards

### Screen 1 · Customers · People tab (`CR1-customers`, board *1 · Customers · People tab (pick people)*)

**Opens with:** `businessId`.

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Subtitle | `BusinessProfile.name` + number of `Customer` | `string`, `int` | "Maestro Host · 24 people" |
| Group tiles | count of `Customer` per `Customer.groups`: `ALL`, `REGULAR`, `NEW`, `AWAY` | `int` | *All 24 · Regulars 8 · New 10 · Away 6* |
| Group line | the selected group + its rule + selected count | | "Regulars · 3+ visits · 2 selected". **⚠ gap:** group rules (proposal: Regulars 3+ visits, New 1 visit, Away no visit in 60 days; #26). |
| Customer row | `Customer.id`, `.avatarUrl` / `.initials` / `.avatarColor`, `.name`, `.visitsCount`, `.lastVisitAt` | | "6 visits · last 12 Oct". No phone or email in the list. |
| Unused reward chip | `Customer.unusedRewardIds` → that `Reward.discount` (from this business) | | "10 RON OFF · not used" |

**Inputs**
- Group filter.
- Select / unselect people (`customerIds[]`).
- **Select all** (everyone in the group).

**Actions:** **Send reward to N people** (disabled when nobody is selected) → CR2 with `customerIds[]` + group.

**⚠ gaps:** list order (the sample looks like newest visit first), paging for big lists, search.

### Screen 2 · New reward (`CR2-new-reward`, board *2 · New reward*)

**Opens with:** `customerIds[]` (+ the group they were picked from).

**Elements displayed:**
- **recipients:** the first 2 avatars, the names ("Elena and Mihai"), and "2 people · Regulars"; **Change** → CR1;
- **live ticket preview:**
  - discount value + unit;
  - business name;
  - message;
  - "Single use · until <date>" (`validUntil` = today + Valid for, computed in the app).

**Inputs**

| Input | Field | Type | Required | Notes |
|---|---|---|---|---|
| Discount type | `Reward.discount.type` | `enum(PERCENT\|AMOUNT)` | yes | % / RON toggle. |
| Discount value | `Reward.discount.value` | `number` | yes | Presets 10 · 15 · 20 · 25 % or **Other**. **⚠ gap:** the custom value input and the RON presets (#30). |
| Message | `Reward.title` | `string` | **⚠** | Max **40** characters, "22 / 40" counter. The host's own text, not translated. |
| Valid for | `validFor` (the backend sets `Reward.validUntil`) | `enum(1_WEEK\|2_WEEKS\|3_WEEKS\|1_MONTH)` | yes | "Until <date>" next to it. |

**Actions:** **Send to N people** → create `Reward { businessId, title, discount, validFor, source: MANUAL, customerIds[], audienceGroup? }` (the backend sets `sentAt` and `validUntil`). The backend creates one grant per person (NOT_USED). The app goes to CR3.

**⚠ gaps:**
- the group label shown later ("Regulars" on CR10) has no field on `Reward`;
- the reward's scope (any service? combined with a coupon? #27).

### Screen 3 · Reward sent (`CR3-reward-sent`, board *3 · Reward sent*)

**Opens with:** the created `rewardId`.

**Elements displayed:**
- the recipients' names ("Elena and Mihai");
- `validUntil`;
- the ticket (discount, business name, title, `validUntil`).

**Actions:**
- **See rewards** → CR4;
- **Done** / **X** → CR1.

### Screen 4 · Customers · Rewards tab (`CR4-rewards-tab`, board *4 · Customers · Rewards tab (automatic + sent)*)

**Opens with:** `businessId`.

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Subtitle and tabs | as CR1 | | "Maestro Host · 24 people", People · Rewards |
| "Automatic · N on" | count of `RewardRule.on = true` | `int` | |
| Rule card | `RewardRule.id`, `.title`, `.dayOfMonth`, `.on`, `.discount`, `.validForDays`, `.visits { count, mode }` | | "Come back soon · Every month on the 15th · 10% OFF · valid 5 days · Exactly 1 visit in the month before" |
| Rule status | `RewardRule.nextSendAt`, `RewardRule.matchingNow` (people) | `date`, `int` | "Next: Sun, 15 Nov · 10 people". Computed by the backend. |
| Idea to start | template: `title`, `discount`, `visits { count, mode }` | | "VIP thank you · 20 RON OFF · 5 or more visits in the month before". **⚠ gap:** ideas fixed in the app, or sent by the backend? |
| Sent · this month | `Reward[]` with `sentAt` this month: `Reward.id`, `.discount`, `.title`, `.source`, count of `grants` USED / all `grants`, `.validUntil` ("ended" when past) | list | "Come back soon · Auto · Used by 4 of 9 · ended 20 Oct"; "Thanks for coming back · By you · Used by 3 of 8 · until 22 Nov" |

**Inputs:** the **on / off switch** on each rule.

**Actions**
- Switch → update `RewardRule.on`. Off stops future sends; rewards already sent stay valid.
- A rule → CR9.
- A sent reward → CR10.
- **New automatic reward** → CR5.
- **Add** on an idea → CR5 pre-filled.
- **⚠ gap:** earlier months' rewards (only "this month" is designed).

### Screen 5 · New automatic reward · When (`CR5-auto-when`, board *5 · New automatic reward · When*)

**Opens with:** nothing (new draft), or a template from "Idea to start".

**Elements displayed:**
- the month of the visible week ("First send · November 2026");
- the week strip (future dates);
- "Then every month on the **15th**";
- **Next sends:** the first 3 send dates. The rule: a month without that day sends on its last day. Computed in the app or by the backend.

**Inputs:** the first send date (`firstSendAt`); `dayOfMonth` is taken from it.

**Actions:** **Next** → CR6. Nothing is saved until CR8.

**⚠ gaps:** the earliest allowed first send (today or tomorrow); the send time of day (#33).

### Screen 6 · New automatic reward · Who (`CR6-auto-who`, board *6 · New automatic reward · Who*)

**Opens with:** the draft rule from CR5 (`firstSendAt`, `dayOfMonth`).

**Elements displayed:**
- the counting period for the first send ("15 Oct – 14 Nov"; computed);
- **live match preview:** the number of people who match today + up to 3 avatars + names ("10 people match today · Cristina, Dan, Ioana and 7 more").

**Inputs**

| Input | Field | Type | Notes |
|---|---|---|---|
| Visits in that month · mode | `RewardRule.visits.mode` | `enum(EXACTLY\|AT_LEAST)` | "Exactly" / "Or more" |
| Visits in that month · number | `RewardRule.visits.count` | `int 1–5` | |
| A person can get it | `RewardRule.repeat` | `enum(ONCE\|EVERY_MONTH)` | |
| Skip people with an unused reward | `RewardRule.skipIfUnused` | `bool` | Switch, on by default. |

**Actions:**
- the live preview → backend `{ visits, repeat, skipIfUnused, firstSendAt }` → `{ count, people: [{ name, avatarUrl / initials }] (first 3) }`;
- **Next** → CR7.

### Screen 7 · New automatic reward · Reward (`CR7-auto-reward`, board *7 · New automatic reward · Reward*)

**Opens with:** the draft rule from CR5–CR6.

**Elements displayed:** the live ticket (discount, business name, message, "Single use · valid 5 days").

**Inputs**

| Input | Field | Type | Notes |
|---|---|---|---|
| Message | `RewardRule.title` | `string` | Max 40, "14 / 40" counter. |
| Discount type | `RewardRule.discount.type` | `enum(PERCENT\|AMOUNT)` | |
| Discount value | `RewardRule.discount.value` | `number` | Presets 5 · 10 · 15 · 20 % or **Other** (⚠ #30). |
| Valid for | `RewardRule.validForDays` | `enum(3\|5\|7\|30)` | "3 days · 5 days · 1 week · 1 month", counted from the day it is sent. |

**Actions:** **Next** → CR8.

### Screen 8 · New automatic reward · Check and turn on (`CR8-auto-check`, board *8 · New automatic reward · Check and turn on*)

**Opens with:** the full draft rule from CR5–CR7.

**Elements displayed:**
- the rule as one sentence (built in the app from the draft);
- "First send: Sun, 15 Nov · 10 people" (match preview);
- **When / Who / Reward** summaries;
- the ticket.

**Actions**
- **Change** → the step.
- **Turn on** → create `RewardRule { title, discount, validForDays, dayOfMonth, firstSendAt, visits { count, mode }, repeat, skipIfUnused, on: true }` → CR4.
- **Backend job:** run each rule on its day (see §A).

### Screen 9 · Edit automatic reward (`CR9-auto-edit`, board *9 · Edit automatic reward*)

**Opens with:** `ruleId`.

**Elements displayed**

| Element | Field | Type |
|---|---|---|
| Title | `RewardRule.title` | `string` |
| State line | `RewardRule.on`, `.nextSendAt`, `.matchingNow` | "On · next send Sun, 15 Nov · 10 people" |
| Stats | `RewardRule.stats.timesSent`, `.stats.people`, `.stats.used` | `int` ×3 |
| Ticket preview | `RewardRule.discount`, `BusinessProfile.name`, `RewardRule.title`, `RewardRule.validForDays` | |
| Rule rows | When (`RewardRule.dayOfMonth`), Who (`.visits`, `.repeat`, `.skipIfUnused`), Discount (`.discount`), Valid for (`.validForDays`), Message (`.title`) | |

**Inputs:**
- the on / off switch;
- each rule row opens that step to change it (CR5–CR7 in edit mode).

**Actions**
- **Save changes** → update the `RewardRule`. Changes apply from the next send.
- Delete (trash) → delete the rule (confirmation not designed; #31).

### Screen 10 · Reward details (`CR10-reward-details`, board *10 · Reward details (who used it)*)

**Opens with:** `rewardId`.

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Ticket | `Reward.discount`, `BusinessProfile.name`, `Reward.title`, `Reward.validUntil`, group label | | "Single use · until Sun, 22 Nov · Regulars". **⚠ gap:** the group label is not on `Reward`. |
| Stats | count of `Reward.grants`: all, USED, NOT_USED | `int` ×3 | "8 Sent · 3 Used · 5 Not used yet" |
| People · N | each `Reward.grants[]`: `Customer.avatarUrl` / `.initials`, `Customer.name`, `grant.state`, `grant.usedAt?` | list | Sorted **used first**. "Used · 14 Oct" / "Not used yet". The first 5, then "Show all 8". |

**Actions**
- **Show all** → the full list (not designed).
- **Stop reward** → NOT_USED grants become STOPPED (`stoppedAt`). The confirmation is not designed.

---

## Page: Host · Reservations

### Screen 1 · Reservations tab (`RV1-reservations`, board *1 · Reservations tab…*)

**Opens with:** `businessId` (the calendar tab of HP).

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Tab badge | count of `Reservation` with `state = WAITING` | `int` | Hidden at 0. |
| Requests banner | count of WAITING, the oldest `Reservation.requestedAt` | `int`, `datetime` | "2 requests to answer · Oldest: 2 h ago". Hidden at 0. |
| Day headings | today and tomorrow (business time zone) | `date` | "Today · Fri, 23 Oct" |
| Day counts | count of `Reservation` that day; count with `state = DONE` | `int` | "3 reservations · 1 done" |
| Reservation row | `Reservation.id`, `.from`, `.to`, `Customer.name`, `.state`, `.what`, `.people` | | State bar + chip: CONFIRMED green, DONE grey. |

**Actions**
- Banner → RV2.
- A confirmed row → RV5.
- A past row → RV6 (`reservationId`).

**⚠ gap:** how NO_SHOW looks in the list, and later days (#40, #41).

### Screen 2 · Requests to answer (`RV2-requests`, board *2 · Requests to answer…*)

**Opens with:** `businessId`.

**Elements displayed** (WAITING, oldest first)

| Element | Field | Type | Notes |
|---|---|---|---|
| Count | count of `Reservation` with `state = WAITING` | `int` | "Requests · 2" |
| Date tile | `Reservation.date` | `date` | Weekday, day, month. |
| Time | `Reservation.from – Reservation.to` | `time` | |
| Requested ago | `Reservation.requestedAt` | `datetime` | "2 h ago", "20 min ago" |
| Customer | `Customer.name` | `string` | |
| What · people | `Reservation.what`, `Reservation.people` | | "Haircut · 1 person", "Table · 6 people" |
| Offer sticker | `Reservation.offer` (coupon `discount`, or event `title`) | | "15% OFF" |
| Visits chip | `Customer.visitsCount` (with this business) | `int` | "6 visits", or **New customer** at 0 DONE visits. |
| Note | `Reservation.specialRequests` | `string?` | 1 line here. |

**Actions:**
- **Accept** → `state = CONFIRMED` (`answeredAt`), the customer is told → RV5;
- **Decline** → RV4;
- the card head → RV3.

**Backend job:** a WAITING request past `answerBy` (requestedAt + 24 h) → DECLINED with `declineReason = NO_ANSWER`, and the customer is told.

### Screen 3 · Reservation request (`RV3-request`, board *3 · Reservation request…*)

**Opens with:** `reservationId`.

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Summary | `Reservation.date`, `.from – .to`, `.state`, `.what`, `.people`, `.durationMin?`, `.price?`, `TeamMember.name?` (via `.teamMemberId`) | | Each fact shows only when it exists ("With Andrei"). |
| Offer strip | coupon: `Reservation.offer.discount`, `.offer.pays`, `.price` · event: `Offer.title`, the sitting `from – to` | | "15% OFF coupon · Pays 102 RON instead of 120 RON" |
| Customer | `Customer.avatarUrl` / `.initials` / `.avatarColor`, `.name`, `.visitsCount`, `.lastVisitAt` | | "6 visits · last 12 Oct" |
| Phone | `Customer.phone` | `string` | **Call** → dialer. |
| Email | `Customer.email` | `string` | **Copy**. |
| Special requests | `Reservation.specialRequests` | `string?` | Full text. |
| Requested at | `Reservation.requestedAt` | `datetime` | "Requested in the app today at 12:31." |

**Actions:**
- **Accept** → CONFIRMED;
- **Decline** → RV4.

### Screen 4 · Decline (reason sheet) (`RV4-decline`, board *4 · Decline (reason sheet)*)

**Opens with:** `reservationId` (over RV3).

**Elements displayed:** customer first name, `date`, `from`, `what` ("Mon, 26 Oct · 14:30 · Haircut").

**Inputs**

| Input | Field | Type | Notes |
|---|---|---|---|
| Reason | `Reservation.declineReason` | `enum(FULLY_BOOKED\|CLOSED_THAT_DAY)` | Required. Fully booked is pre-selected. **No message field.** |

**Actions:**
- **Decline request** → `state = DECLINED`, `declineReason`, `answeredAt`; the customer is told the reason;
- close → nothing is sent.

### Screen 5 · Accepted / confirmed reservation (`RV5-confirmed`, board *5 · Accepted / confirmed reservation*)

**Opens with:** `reservationId`.

**Elements displayed:**
- "Accepted. <first name> got a confirmation." — only right after Accept;
- the RV3 summary with **Confirmed**;
- the offer strip;
- the customer with phone and email;
- special requests.

**Actions**
- **Cancel reservation** → `state = CANCELLED`, `cancelledBy = BUSINESS`, `cancelledAt`; the customer gets a message.
- **⚠ gap:** the confirmation dialog, and whether a cancel reason is asked (#39).
- Call / Copy email.

### Screen 6 · After the visit (`RV6-after-visit`, board *6 · After the visit: did they come?*)

**Opens with:** `reservationId` (a past CONFIRMED / DONE reservation).

**Elements displayed:**
- the summary: date ("Today"), `from – to`, `what`, `people`, `durationMin`, `price`;
- the customer: avatar, name, `visitsCount`, `lastVisitAt`;
- "Did <first name> come?".

**Inputs:** attendance — **Yes, done** (`DONE`) or **No-show** (`NO_SHOW`).

**Actions:**
- update `state` + `checkedAt`;
- **backend job:** CONFIRMED reservations still unanswered at the start of the day after `date` → DONE;
- only DONE counts in `visitsCount` / `lastVisitAt`, which feed CR1 groups and the reward rules.

---

## Page: Customer · My activity

### Screen 1 · Upcoming tab (`MA1-upcoming`, board *1 · Upcoming tab*)

**Opens with:** the signed-in customer (`userId`).

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Tab counts | `MyActivity.upcoming.length`; `MyActivity.rewards.ready.length` | `int` ×2 | "Upcoming · 2", "Rewards · 2" (hidden at 0). History has no count. |
| Day headings | `Reservation.date` | `date` | "Tomorrow · Sat, 24 Oct", "Mon, 26 Oct" |
| Reservation row | `Reservation.id`, `.from`, `.to`, `.place.name`, `.state(WAITING\|CONFIRMED)`, `.what`, `.people`, `.offer?` | | Bar + chip: Confirmed green / Waiting amber. Offer sticker "15% OFF". |

**Actions:**
- a WAITING row → MA4;
- a CONFIRMED row → MA5 (`reservationId`);
- tabs → MA2 / MA3.

**⚠ gap:** empty state (#43).

### Screen 2 · Rewards tab (`MA2-rewards`, board *2 · Rewards tab (ready to use, used or ended)*)

**Opens with:** the signed-in customer (`userId`). Same top bar and tabs as MA1.

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Ready to use · N | `MyActivity.rewards.ready[]` (grants NOT_USED, not past `validUntil`) | list | **Ending soonest first.** |
| Ticket (ready) | `RewardGrantView.rewardId`, `.discount`, `.place.name`, `.title`, `.validUntil` | | "10 RON OFF · Maestro Bistro · See you again soon · Single use · until Wed, 28 Oct" |
| Used or ended · N | `MyActivity.rewards.usedOrEnded[]` (USED / ENDED / STOPPED) | list | Newest first. |
| Ticket (faded) | `RewardGrantView.discount`, `.place.name`, `.title`, `.state`, `.usedAt` or `.validUntil` | | "Used · 12 Oct", "Ended · 30 Sep" |

**Actions:** a ready ticket → MA6 (`rewardId` / grant id).

### Screen 3 · History tab (`MA3-history`, board *3 · History tab (rate, book again)*)

**Opens with:** the signed-in customer (`userId`). Same top bar and tabs as MA1.

**Elements displayed** (grouped by month, newest first)

| Element | Field | Type | Notes |
|---|---|---|---|
| Month heading | month of `Reservation.date` | | "October" |
| Date, time | `Reservation.date`, `Reservation.from` | | "20 Oct · 19:00" |
| Place | `Reservation.place.name` | `string` | |
| What · people (DONE) | `Reservation.what`, `Reservation.people` | | |
| State + reason (DECLINED / CANCELLED) | `Reservation.state`, `.declineReason` / `.cancelledBy` | `enum` | "Declined · Fully booked", "Cancelled · By you" |
| Your rating | `Reservation.myRating` | `int 1–5` | "★ 5" when already rated. |

**Inputs / Actions**
- **Rate** (DONE, not rated) → VR1, the video review for this `reservationId` (`docs/23-video-review.md`). Afterwards `myRating` is set and the row shows ★ N.
- **Book again** (DECLINED / CANCELLED) → the place's booking start (`place.businessId`).

### Screen 4 · Reservation · waiting (`MA4-reservation-waiting`, board *4 · Reservation · waiting for an answer*)

**Opens with:** `reservationId`.

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Banner | `Reservation.place.name` | `string` | "Waiting for Maestro Host · They answer within 24 hours." |
| Summary | `Reservation.date`, `.from – .to`, `.state`, `.what`, `.people`, `.durationMin?`, `.price?`, `TeamMember.name?` | | |
| Coupon strip | `Reservation.offer.discount`, `.offer.pays`, `.price` | | "15% OFF coupon · You pay 102 RON instead of 120 RON" (or the event strip). |
| Place card | `Reservation.place.avatarUrl` (or initial + `.avatarColor`), `.place.name`, `.place.type`, `.place.address`, `.place.phone`, `.place.businessId` | | Head → the place's profile. |
| Your special requests | `Reservation.specialRequests` | `string?` | Hidden when empty. |

**Actions**
- **Cancel request** → `state = CANCELLED`, `cancelledBy = CUSTOMER`; the place is told. The confirmation is not designed (#46).
- Copy address, Call.

### Screen 5 · Reservation · confirmed (`MA5-reservation-confirmed`, board *5 · Reservation · confirmed*)

**Opens with:** `reservationId` (state CONFIRMED).

As MA4 (same fields) with:
- the green banner "Confirmed · <place> is expecting you.";
- the dark date tile and the **Confirmed** chip;
- *Table · 2 people · 1 h 30 min* (no price, no team member).

**No Add to calendar.**

**Actions:**
- **Cancel reservation** → CANCELLED (`cancelledBy = CUSTOMER`);
- Copy address, Call, the place card → its profile.

### Screen 6 · Reward (`MA6-reward`, board *6 · Reward (how to use it)*)

**Opens with:** `rewardId` (this customer's grant).

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Ticket | `RewardGrantView.discount`, `.place.name`, `.title`, `.validUntil` | | |
| From | `RewardGrantView.place.name`, `.place.type`, `.place.city` | | "From Maestro Host · Barber & salon · Brașov" |
| Days left | `RewardGrantView.validUntil` − today | `int` | "30 days left · Until Sun, 22 Nov" (red at Today / 1 day). |
| Single use | `RewardGrantView.place.name` | | "For one booking at Maestro Host" |

**Actions:**
- **Book with <place>** → the place's booking start;
- **⚠ gap:** picking the reward at the last booking step is not designed (#45). The booking request will need a `rewardGrantId?`.

## Page: Public · Search

Opens from the **Search** tab of the bottom navigation, for anyone (signed in or not ⚠ #54). One request shape serves every tab: `SearchRequest { q, tab, dealType?, cursor? }` → `SearchPage { blocks[], nextCursor }` (see `docs/06-data-model.md` → *Search*). **No result counts** are shown anywhere, so the backend does not need to send totals.

### Screen 1 · Before you type (`SR1-start`, board *1 · Before you type: recent searches*)

**Opens with:** nothing (the Search tab); the signed-in `userId` for recent searches.

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Recent list | `RecentSearch.query`, `.searchedAt` | list | This person's, **newest first**. *maestro · haircut brașov · wine tasting*. Hidden when empty. **⚠ gap:** stored on the device or the account, how many (proposal 10), signed-out people (#54). |

**Inputs**

| Input | Type | Rules |
|---|---|---|
| Search field | `q: string` | Trimmed. **⚠ gap:** max length (proposal 100) and when the request is sent (proposal: from 2 characters, 300 ms after the last key; #50). |

**Actions:**
- typing → search `{q, tab: ALL}` → SR3, or SR2 when nothing matches;
- a recent row → the same search with that `query`;
- **X** on a row → delete that recent search `{query}`;
- **Clear all** → delete all recent searches;
- a search is **saved to recents** when its results are shown (A19).

### Screen 2 · No results (`SR2-no-results`, board *2 · No results*)

**Opens with:** `q`.

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Query echo | `SearchRequest.q` | `string` | "No results for “sushi brașov”", as typed. |
| When shown | `SearchPage.blocks` is empty on the first page of tab ALL | | No tabs on this screen. |

**Actions:** clear **X** → SR1; editing the query → a new search.

### Screen 3 · All (`SR3-all`, board *3 · All (one mixed feed: places, videos, deals; keeps loading)*)

**Opens with:** `q` (tab ALL).

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Feed | `SearchPage.blocks[]` | `SearchBlock[]` | **In the order received** (the backend ranks, best match first; #51). `PLACE` = one row; `VIDEOS` / `DEALS` = one row of 1–2 cards. |
| Place row | `PlaceResult.businessId`, `.name`, `.verified`, `.category`, `.subcategoryLabel`, `.city`, `.avatarUrl?` | | Initial on the place's colour when there is no logo (B28). "Barber & salon · Brașov". No icon. |
| Place status line | `PlaceResult.openingHours` + now (A4), or `.checkIn` / `.checkOut` (ACCOMMODATION) | | "**Open now** · Closes 20:00", "**Closes soon** · Until 22:30", "**Closed** · Opens 09:00", "**Check-in 14:00** · Check-out 11:00". |
| Video card | `VideoResult.itemId`, `.itemType`, `.title`, `.businessName`, `.price{amount, currency, from}`, `.priceUnit?`, `.people`, `.durationMin?`, `.thumbnailUrl` | | *Haircut · Maestro Host · 120 RON · 1 · 60 min*; *Double Room · 250 RON / night · 2 · Details* (rooms have no duration). |
| Deal card | `DealResult.offerId`, `.type`, `.title`, `.discount?`, `.businessName`, `.businessCategory`, `.endsAt`, `.quantityLeft`, `.nextSitting?{date, from}`, `.thumbnailUrl?` | | The colour and label from `type` (COUPON green, EVENT purple). Coupon: the discount "15% OFF" and the time left from `endsAt`. Event: `nextSitting` ("SAT 24 OCT · 19:00") and `quantityLeft` ("34 seats left" / "3 spots left"). |
| Loading more | `SearchPage.nextCursor` | `string \| null` | Shown while the next page loads; `null` = last page (#53). |

**Inputs:** tabs (All · Videos · Places · Deals; the query stays); the query.

**Actions:**
- near the end of the list → next page `{q, tab: ALL, cursor: nextCursor}`;
- a place → its profile by `category`: SERVICES → PS1, FOOD_BEVERAGE → PF1, ACCOMMODATION → PA1 (`businessId`);
- a video → SERVICE → F2 (`serviceId` = `itemId`, no team member), ROOM → PA2 (`roomId` = `itemId`);
- a deal → the booking with the deal picked: SERVICES coupon → F4C, event → F4E; FOOD_BEVERAGE coupon → TB2C, event → TB2E (`businessId`, `offerId`, date = `firstDate`). **⚠ gap:** F4C / F4E also need a `serviceId`; which one when the offer applies to several services (B30).

### Screen 4 · Videos tab (`SR4-videos`, board *4 · Videos tab*)

**Opens with:** `q` (tab VIDEOS).

**Elements displayed:** `SearchPage.blocks[]` of `VIDEOS` (rows of 2) — the video card fields as SR3. Loading more from `nextCursor`.

**Actions:** next page `{q, tab: VIDEOS, cursor}`; a video → F2 / PA2 as SR3. **⚠ gap:** empty tab while All has results (#56).

### Screen 5 · Places tab (`SR5-places`, board *5 · Places tab*)

**Opens with:** `q` (tab PLACES).

**Elements displayed:** `SearchPage.blocks[]` of `PLACE` — the place row and status line fields as SR3, all rows in one card. Loading more from `nextCursor`.

**Actions:** next page `{q, tab: PLACES, cursor}`; a place → PS1 / PF1 / PA1 as SR3. **⚠ gap:** location / distance is not designed (#52).

### Screen 6 · Deals tab (`SR6-deals`, board *6 · Deals tab (coupons and events)*)

**Opens with:** `q` (tab DEALS), `dealType: ALL`.

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Filter tiles | — | | All · Events · Coupons, **no counts**. |
| Deal cards | `SearchPage.blocks[]` of `DEALS` (rows of 2): the deal card fields as SR3 | | **Ending soonest first** (`endsAt` ascending). Only bookable deals: not ended, `quantityLeft > 0` (A19). |

**Inputs**

| Input | Type | Rules |
|---|---|---|
| Filter | `dealType: enum(ALL\|EVENT\|COUPON)` | One selected; default ALL. Changing it reloads the list from the first page. |

**Actions:** next page `{q, tab: DEALS, dealType, cursor}`; a deal → F4C / F4E / TB2C / TB2E as SR3. **⚠ gap:** deals at accommodation places (Call only) — proposal: not returned (#59).

## Page: Profile · New post

Opens from the **+** in the bottom navigation, for any signed-in person; the post goes on **their own profile**. Requests: `CreatePostRequest` (NP3), `UpdatePostRequest` (EP1) and `DeletePost` (EP2) (see `docs/06-data-model.md` → *Post*). No hashtags, no people tags and no location exist, so the backend needs none.

### Screen 1 · Pick a video (`NP1-pick-video`, board *1 · The + button: pick a video*)

**Opens with:** nothing (the + button).

**Elements displayed:** the device gallery (thumbnails, durations); no backend data.

**Inputs**

| Input | Type | Rules |
|---|---|---|
| Clip | one video from the device | Single selection; **up to 100 MB**. |

**Actions:** **Next** → NP2 with the picked clip. The clip is uploaded when the post is published.

### Screen 2 · On the video, empty (`NP2-empty`, board *2 · On the video: title and description still empty*)

**Opens with:** the picked clip.

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Poster | `User.name`, `User.username`, `User.avatarUrl?` | | The signed-in person: "Ana Ionescu · @ana.ionescu". Initial on a colour without a photo (B28). |
| Counters | length of the title / description | `int` | "0 / 30", "0 / 100" (computed in the app). |
| Tag tool | `PostTag?` | | Dark without a tag. |

**Inputs**

| Input | Type | Rules |
|---|---|---|
| Title | `string` | **Required, 1–30 characters**; at least one non-space character. Typing stops at 30. |
| Description | `string?` | **0–100 characters.** Typing stops at 100. |

**Actions:** Tag → NP4; Change video → NP1; X → the profile. Publish is disabled.

### Screen 3 · Written and tagged (`NP3-written`, board *3 · Written at the caps (title 30, description 100) and tagged*)

**Opens with:** the clip, the typed title and description, the tag.

**Elements displayed:** as NP2, with "30 / 30", "100 / 100" and the Tag tool white with the count badge ("1" = `tag` set).

**Actions:**
- **Publish** → `CreatePostRequest{ videoUploadId, title, description?, tag? }` → the profile. The server enforces the caps too.
- Tag → NP4; Change video → NP1 (keeps the text and the tag).

### Screen 4 · Tag a place (`NP4-tag-place`, board *4 · Tag a place (sheet): from your visits or search*)

**Opens with:** the current `PostTag?` (its row is checked).

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| From your visits | `VisitForTag[]` = this person's **DONE** reservations, newest first, one row per place | list | `BusinessProfile.name`, `.verified`, `.avatarUrl?` (initial on a colour) · `Reservation.what` ("Haircut", "Table for 2", "Double Room") · `Reservation.date` ("20 Oct"). |
| Check | whether the row is the current tag | `bool` | |
| Search places | the Search PLACES results (A19) + each place's services / rooms (`Service.name`, `Room.name` with their facts) | list | Shown in the same list while typing. Any place in the app can be tagged. |

**Inputs**

| Input | Type | Rules |
|---|---|---|
| Visit row | check | Tags `{ businessId, itemType, itemId }` of what was booked; FOOD_BEVERAGE → the place only. Tap again to remove. **One tag per post.** |
| Search | `string` | Filters places, services and rooms. |

**Actions:** **Done** → back to the editor (NP3 or EP1) with the tag. Nothing is sent until Publish / Save.

**Viewer side:** a published post opens in the existing video overlay with the title, the full description, like and, when it has a `tag`, the Tag icon on the side rail. The icon opens the service / room video (`itemId`) or the place's profile (`businessId`). The viewer reads `Post` + the tagged item's name; if the item was deleted, the tag falls back to the place (A20).

### Screen 5 · Edit post (`EP1-edit-post`, board *5 · Edit post (More on your own post): title, description, tag · Delete video*)

**Opens with:** `postId` (More → Edit on your own post; only the author).

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Video | `Post.video.thumbnailUrl` / `url` | `url` | Full screen. **Cannot be changed** (no Change video). |
| Poster | `User.name`, `User.username`, `User.avatarUrl?` | | |
| Title / description | `Post.title`, `Post.description?` | `string` | Prefilled, with the counters. |
| Tag tool | `Post.tag?` | | White with "1" when set. |

**Inputs:** title (1–30), description (0–100), tag (via NP4; removing it sends `tag: null`).

**Actions:**
- **Save** → `UpdatePostRequest{ title, description?, tag? | null }` → back to the post;
- **Delete video** → EP2;
- X → back to the post without saving.

### Screen 6 · Delete video (`EP2-delete-video`, board *6 · Delete video (sheet): the video and everything linked to it*)

**Opens with:** `postId`.

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Title and description | `Post.title` | `string` | 1 line, ellipsis. |
| The tag | `Post.tag` → `BusinessProfile.name` + `Service.name` / `Room.name` | | "Maestro Host · Haircut". Row hidden without a tag. |
| Engagement | — | | Fixed label "Views and likes": **no counts are read**. |

**Actions:**
- **Delete video** → `DeletePost{ postId }`. This permanently deletes the video file, the title, the description, the tag and the engagement (views and likes) for everyone. Then → the profile.
- X / dim → back to EP1, nothing deleted.

---

## Page: Account · Create or sign in

Signed out, people use the app without an account; the **Profile tab** shows AU1. Email only (no Apple / Google). Requests: `EmailCheck`, `UsernameCheck`, `SignUpRequest` (see `docs/06-data-model.md` → *Account*).

### Screen 1 · Profile tab, signed out (`AU1-profile-signed-out`, board *1 · Profile tab, signed out (the main display)*)

**Opens with:** no session (signed out).

**Elements displayed:** fixed copy only; no backend data.

**Actions:** **Create account** / **Sign in** → AU2; **Privacy & data** → the privacy screen.

### Screen 2 · Continue with email (`AU2-email`, board *2 · Continue with email*)

**Inputs**

| Input | Type | Rules |
|---|---|---|
| Email | `string` (email) | Required, valid email format. |

**Actions:** **Continue** → `EmailCheck{ email }` → `{ exists: bool }`: `false` → AU3; `true` → sign in with the password.

### Screen 3 · Create account (`AU3-create-account`, board *3 · New email: create account (date of birth checks the age)*)

**Opens with:** the email from AU2.

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Email | the email from AU2 | `string` | With **Change** → AU2. |
| Username availability | `UsernameCheck.available` | `bool` | "✓ Available" while typing; taken → not shown and Create account disabled. |

**Inputs**

| Input | Type | Rules |
|---|---|---|
| First name | `string` | Required. |
| Last name | `string` | Required. |
| Username | `string` | Required, unique. |
| Date of birth | `date` | Required; picked in AU4. Age on the sign-up day ≥ `MIN_AGE` (16). Never shown on the profile. |
| Password | `string` | Required, at least 8 characters. |

**Actions:** **Create account** → `SignUpRequest{ email, firstName, lastName, username, dateOfBirth, password }` → signed in → the person's profile.

### Screen 4 · Date of birth (`AU4-date-of-birth`, board *4 · Date of birth (dialog): Day · Month · Year wheels, Cancel / Confirm*)

**Opens with:** the current date of birth, or 2000-01-01 when empty.

**Inputs:** day, month, year wheels (valid dates only; years back to 100 years ago).

**Actions:** **Confirm** → the date goes into AU3 (nothing is sent yet); **Cancel** / outside → unchanged.

### Screen 5 · Under the minimum age (`AU5-too-young`, board *5 · Age check: under the minimum age, Create account disabled*)

**Elements displayed:** the date in red and "You need to be 16 or older to create an account." (`MIN_AGE` in the text).

**Actions:** none until an old-enough date is picked; the server must refuse a sign-up under `MIN_AGE` too.

## Page: Account · Notifications

What a signed-in person gets from Merg. Requests: `NotificationSettings`, `NotificationSettingsUpdate`, `QuietHoursUpdate` (see `docs/06-data-model.md` → *Notifications*). Spec: `docs/28-notifications.md`.

### Screen 1 · Notifications (`NT1-notifications`, board *Notifications — Always on, You choose, Quiet hours*)

**Opens with:** the signed-in account.

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Booking updates | — | fixed | Always on, no switch. |
| Reminders | `NotificationSettings.reminders` | `bool` | One hour before the booking starts. |
| Review requests | `NotificationSettings.reviewRequests` | `bool` | After a DONE reservation. |
| Rewards & offers | `NotificationSettings.rewardsOffers` | `bool` | When a business sends this person a reward. |
| Quiet hours | `NotificationSettings.quietHours.enabled` | `bool` | Off greys the bar, the times and the time zone. |
| Start / End, day bar | `quietHours.start`, `quietHours.end` | `time` | 24-hour; end before start = the next day. The bar is computed in the app. |
| Time zone | `quietHours.timeZone` | IANA zone | "Europe/Berlin". |

**Inputs**

| Input | Type | Rules |
|---|---|---|
| Reminders · Review requests · Rewards & offers | `bool` | Saved when flipped. |
| Quiet hours | `bool` | Saved with Save quiet hours. |
| Start · End | `time` | Platform time picker, 24-hour. Saved with Save quiet hours. |
| Time zone | IANA zone | From the list of time zones. Saved with Save quiet hours. |

**Actions:** a switch → `NotificationSettingsUpdate` with that one field; **Save quiet hours** → `QuietHoursUpdate{ enabled, start, end, timeZone }`.

## Page: Admin · Dashboard (web)

The platform team's web app (1440 × 900). Every page and action checks the admin's role on the server (`AdminRole`: MODERATOR sees Reviews and Analytics; SUPER_ADMIN everything). See `docs/19-admin.md` §2 and `docs/06-data-model.md` → *Admin*.

### Screen 1 · Reviews (`AD1-reviews`, board *1 · Reviews: one queue, the video in the middle, decide with A / R*)

**Opens with:** the admin session; selects the oldest pending video.

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Tab badges | count of PENDING `ReviewItem`, count of PENDING `HostApplication` | `int` ×2 | Reviews 12 · Platform Users 3 |
| List switch | counts: pending; approved / rejected today | `int` ×3 | "Pending Reviews 12", "128 today", "9 today" |
| Oldest | the oldest pending `uploadedAt` | `datetime` | "Oldest: 1 h" |
| Queue row | `ReviewItem.postId`, `.title`, `.author.username`, `.uploadedAt`, `.tag.label?` + the video thumbnail | | No tag → "No tag" |
| Player | the post's video `url`, `thumbnailUrl`, title, description, author | | As people see it |
| Uploader | `.author.name`, `.username`, `.role`, `.memberSince`, `.approvedBefore`, `.rejectedBefore` | | |
| Post | `.tag.label`, `.uploadedAt`, `.fileSizeMb`, `.resolution`, waiting time | | |

**Inputs:** the decision (A / R / J), the reject reason (one of four).

**Actions:** `ReviewDecision{ postId, decision: APPROVE | REJECT, reason? }` (reason required for REJECT) → Audit Log entry; undo within a few seconds; the uploader is told the outcome.

### Screen 2 · Analytics (`AD2-analytics`, board *2 · Analytics grouped by category, with a period switch*)

**Opens with:** `period = 24H`.

**Elements displayed:** `AnalyticsSummary` for the period: `videos { pending, approved, rejected, timeToReviewMin }`, `people { newUsers, newHosts, hostApplicationsWaiting }`, `reservations { requests, confirmed, declined, noShows }`, `health { playbackErrors, uploadFailures, uptimePct }`; the change lines from `previous`; the sparklines from `series`.

**Inputs:** period 24H / 7D / 30D.

**Actions:** none (each section links to its page).

### Screen 3 · Platform Users · Host Approval (`AD3-host-approval`, board *3 · Platform Users: the Super Admin menu in groups; Host Approval*)

**Opens with:** SUPER_ADMIN only.

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Menu badges | count of PENDING applications; System Health status | `int`; `enum(OK\|WARNING\|DOWN)` | Amber badge; green / amber / red dot |
| Tabs | counts per state | `int` | "Pending 3" |
| Row | `HostApplication.business.name`, `.business.category`, `.business.type`, `.business.city`, `.appliedAt`, `.owner.name`, `.owner.email` | | |
| Detail | `.owner.phone`, `.business.address`, `.documents[] { name, url }` | | Personal data: host approvers only; `url` short-lived; each view logged. |

**Actions:** **Refresh** (re-reads the list); `HostDecision{ applicationId, decision, reason? }` → the business becomes a host (APPROVE) or not; the owner is told; Audit Log entry.

The other menu pages (User Management, Host Management, Reservations, Categories, General, Platform Settings, System Health, Audit Log pages) have no board yet: their data is listed when they are designed.

---

## Page: Host · Coupons & events (create)

A host creates a coupon or an event on its video promo, with a checklist of six items. Everything stays a draft in the app until **Create Coupon** / **Create Event** on the check sheet sends one `OfferCreateRequest` (see `docs/06-data-model.md` → *Create a coupon or an event (host)* and `docs/20-coupons-events.md`).

### Screen 1 · Upload Video Promo (`OF1-pick-video`, board *1 · Upload Video Promo: pick one clip (15-30s works best)*)

**Opens with:** the Coupons tile in the host profile's Quick Actions; the signed-in host and their business.

**Elements displayed:** the device gallery (clips with their length from the device); no backend data.

**Inputs:** one clip.

**Actions:** **Next** → OF2 (Coupon); **X** → HP. The clip is uploaded with Create (`videoUploadId`).

### Screens 2 and 8 · The editor, empty (`OF2-coupon-empty`, `OF8-event-empty`, boards *2 · On the video, empty…* and *8 · Event, empty…*)

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Checklist | derived from the draft | `int` 0–6 + six states | "n of 6 done"; rules in `docs/20` §3 |
| Rail values | the draft's `discount`, `usageLimit`, `schedule` / `capacity`, `bookingChannel`, `schedule` | | Missing = amber dot and the name |
| Sticker | `discount` (coupon) | | "20% OFF" / "10 RON OFF" once set; event: "Event" |

**Inputs**

| Input | Type | Rules |
|---|---|---|
| Type | `COUPON \| EVENT` | The switch; keeps video, title, description, schedule. |
| Title | `string` | Required, 1–100 characters. |
| Description | `string` | Required, 10–500 characters. |

**Actions:** each rail button or checklist item → its sheet or field; **Create** disabled until the checklist is done.

### Screens 3, 4, 9, 10 · Value, Usage Limit, Capacity, Booking channel (sheets) (`OF3-value`, `OF4-usage-limit`, `OF9-capacity`, `OF10-booking-channel`)

**Inputs**

| Input | Type | Rules |
|---|---|---|
| Value (coupon) | `number` + unit `PERCENT \| AMOUNT` | Above 0; PERCENT at most 100; AMOUNT in the business currency (RON in the designs). No default. |
| Usage Limit (coupon) | `int \| null` | null = Unlimited (default); else 1 or more. Claims in total. |
| Capacity (event) | `int \| null` | null = Unlimited (default); else 1 or more. People who can book. |
| Booking channel (event) | `IN_APP \| PHONE` | Required, no default. PHONE shows `BusinessProfile.phone` on the event. |

**Actions:** **Done** keeps the value in the draft and opens the next setting; X / outside keeps the previous value.

### Screens 5 and 11 · Active Schedule (sheet) (`OF5-coupon-schedule`, `OF11-event-schedule`)

**Inputs**

| Input | Type | Rules |
|---|---|---|
| Start Date | `date` | Required; today or later (business time zone). |
| End Date | `date` | Required; on or after Start Date. |
| Start Time | `time` (24 h) | Required. |
| End Time | `time` (24 h) | Required; after Start Time. |

**Elements displayed:** the schedule sentence, built in the app from the four fields.

### Screens 6 and 12 · All set (`OF6-coupon-ready`, `OF12-event-ready`)

**Elements displayed:** the draft as above, with "Checklist: all 6 done". **Actions:** **Create Coupon** / **Create Event** → the check sheet.

### Screens 7 and 13 · Check your coupon / event (`OF7-coupon-check`, `OF13-event-check`)

**Elements displayed:** the six items of the draft with their values ("Your clip", the title, the description and its length, the value or capacity, the usage limit or booking channel, the schedule).

**Actions:** tap a line → its field or sheet; **Create Coupon** / **Create Event** → `OfferCreateRequest` → the new `Offer` → CE1.

---

## Page: Account · Convert to Business

A signed-in person who is not a host yet sends an application to become one. Full spec: `docs/21-business-conversion.md`. The answers stay in a draft until **Create Business Account**.

### Screens 1 and 11 · Overview (`BC1-overview`, `BC7-ready`, boards *Overview — start* and *Overview — ready to submit*)

**Opens with:** the person's account; the draft, if there is one (⚠ B31).

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Step cards | done / next / upcoming per step | derived | A step is done when its required fields are filled. |
| Counter, progress bar | the step being worked on | derived | 1/3 … 3/3. |
| Terms of Service | `termsVersion`, link to the Terms page | `string` | The text is fixed copy. |

**Inputs**

| Input | Type | Rules |
|---|---|---|
| We will notify you… | `bool` | Required to send, as designed. |
| I agree to the business rules… | `bool` | Required to send. |

**Actions:** **Create Business Account** (only when every step is done and both boxes are ticked) → `BusinessApplicationRequest` → `HostApplication{state: PENDING}` in Host Approval (AD3). What the person sees next is not designed.

### Screen 2 · Legal Documents (`BC2-legal`, board *1 · Legal Documents*)

**Inputs**

| Input | Type | Rules |
|---|---|---|
| CUI (Tax ID) | `string` | Required. Digits with an optional "RO" prefix (format ⚠ B31). |
| Company Certificate | photo upload → `certificateUploadId` | Required. Camera or library; file types and size ⚠ B31. |

**Actions:** **Continue to Business Info** → BC3.

### Screens 3–8 · Business Category and Kind of place (`BC3*-category`, `BC4*-place-type`)

**Inputs**

| Input | Type | Rules |
|---|---|---|
| Business Category | `FOOD_BEVERAGE \| SERVICES \| ACCOMMODATION` | Required, one. Shown as Food & Beverage, Entertainment, Accommodation. Changing it clears the place type and the offers. |
| What kind of place is it? | `placeType` (fixed list per category, `21` §5) | Required, one. |
| What do you offer? | `offers[]` (fixed list per category) | Optional, 0–6. Food & Beverage and Accommodation only. |

**Actions:** **Continue** → BC4 → BC5.

### Screen 9 · Business details (`BC5-details`, board *2.3 · Business details (full scroll)*)

**Inputs**

| Input | Type | Rules |
|---|---|---|
| Business Name | `string` | Required. |
| Phone Number | `{ countryCode, number }` | Optional in the sketch; +40 by default. Format ⚠ B31. |
| Price Range | `priceLevel` 1–4 | Required; options ⚠ B31. |
| Business Address | `{ line, city, lat, lng }` | Required; picked on the map. |
| Max Capacity per Reservation | `int` ≥ 1 | Required. |
| Venue capacity | `int` ≥ 1 | Required. Proposal: ≥ Max Capacity per Reservation. |
| Services Offered | `string` | Required, 10–1000 characters. |

**Actions:** **Continue** → BC5B. (The reference still shows How do you take bookings? and Continue to Hours; that question is now BC5B.)

### Screen 9b · How do you take bookings? (`BC5B-bookings`, board *Merg cards — Convert to Business, In-app in front*; `BC5BP-bookings-phone`, board *Merg cards — Convert to Business, By phone in front*)

**Elements displayed:** fixed copy on the two Merg cards and the list under them (`21-business-conversion.md` §6a); nothing comes from the backend but the phone from BC5.

**Inputs**

| Input | Type | Rules |
|---|---|---|
| How do you take bookings? | `IN_APP \| PHONE` | The Merg card in front. In-app is in front when the step opens. |
| Phone number people will call (By phone in front only) | `{ countryCode, number }` | Required when `PHONE`. Same field as BC5's Phone Number (filled from it; edits it). Format ⚠ B31. |

**Actions:** **Continue with In-app** / **Continue with By phone** → BC6.

### Screen 12 · Bookings (`BK1-bookings-settings`, board *Merg cards — Bookings settings, By phone now, In-app in front*) — the host, after approval

**Opens with:** the host's business (from **Bookings** in HP's Quick Actions).

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Now (on the current plan's card) | `BusinessProfile.bookingChannel` | `IN_APP \| PHONE` | The other plan's card is in front when the screen opens (the reference: By phone now, In-app in front). |
| "Once a month · last change on <date>" | `BusinessProfile.bookingChannelChangedAt` | `datetime` | Date formatted in the app. |
| The cards and What you get | — | fixed | As on BC5B. |

**Actions:** **Switch to <plan>** → `BookingChannelChange{ bookingChannel }` (once a month, A31); with the current plan in front the button is greyed out ("<plan> is your plan now"). **No bookings** → not designed (open question #62).

### Screen 10 · Operating hours (`BC6-hours`, board *3 · Operating hours*)

**Inputs**

| Input | Type | Rules |
|---|---|---|
| A day's switch | `bool` | Off = closed. Every day starts open. |
| Opens / closes | `"HH:mm"` ×2 | 24-hour; `to > from` (one range per day). Default 09:00–17:00. |

**Actions:** **Continue** → the overview (BC7 when every step is done).

## Page: Customer · Video review

A customer reviews a done visit from **Rate** in My activity › History: stars (required) → what they liked / didn't like (optional) → one video (optional) → a title and description on the video (optional). One request, `ReviewCreateRequest`, is sent when they post (see `docs/06-data-model.md` → *Review*).

### Screens 1–2 · Stars, liked / didn't like (`VR1-stars`, `VR2-details`)

**Opens with:** the visit's `reservationId` (DONE, not reviewed by this person).

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Place card | `Reservation.place.name`, `.place.avatarColor`, `.what`, `.date` | | "Maestro Bistro · Table · 20 Oct" |
| Aspects | the six aspects of `place.category` | `Aspect[]` | Fixed per category (§7 of the spec); labels localised in the app. |

**Inputs**

| Input | Type | Rules |
|---|---|---|
| Stars | `int` 1–5 | Required; Next waits for it. |
| Liked | `Aspect[]` | Optional. |
| Didn't like | `Aspect[]` | Optional; never an aspect that is in Liked. |

### Screens 3–4 · One video, optional (`VR3-add-video`, `VR4-video-added`)

**Inputs:** one clip from the phone, up to 100 MB (optional). Change replaces it, Remove drops it.

**Actions:**
- **Post review** / **Post without video** → `ReviewCreateRequest{ reservationId, stars, liked, disliked }` → VR6;
- **Next** (with a video) → VR5.

### Screen 5 · On the video (`VR5-on-video`)

**Inputs**

| Input | Type | Rules |
|---|---|---|
| Title | `string` | Optional, 0–30 characters (only with a video). |
| Description | `string` | Optional, 0–100 characters (only with a video). |

**Actions:** **Publish** → upload the clip (as New post, A20), then `ReviewCreateRequest{ …, videoUploadId, title?, description? }` → VR6.

### Screen 6 · Posted (`VR6-posted`)

**Elements displayed:** MA3 with `Reservation.myRating` on the visit (★ 4) and "Review posted".

---

## Page: Public · Profile reviews

The reviews a place received, on its profile (the Reviews tab), for everyone and for the place itself. One request lists them, `ReviewsQuery`, and one reports a review, `ReportReview` (see `docs/06-data-model.md` → *Reviews on a profile*).

### Screen 1 · Reviews tab (`RP1-reviews-tab`, board *1 · Reviews tab*), with its states `RP1S-sort`, `RP1F-filtered`, `RP1N-no-match`

**Opens with:** `businessId` (the profile).

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Rating (header) | `BusinessProfile.stats.rating?`, `.reviewsCount` | `number?`, `int` | "★ 4.6 · 38 reviews"; the only place the rating shows. |
| Count line | `ReviewsPage.total` | `int` | Only with a filter on: "<n> reviews" / "<n> reviews with a video". |
| Review card | `ReviewView.author{name, avatarUrl?, avatarColor}`, `.stars`, `.liked[]`, `.disliked[]`, `.visit{what, date}`, `.video?{thumbnailUrl}`, `.title?` | | With a video: the poster, stars, name, title, +/-. Without: stars + word, +/- rows, what · date. |

**Inputs**

| Input | Type | Rules |
|---|---|---|
| Sort | `NEWEST \| OLDEST \| HIGHEST \| LOWEST` | One at a time; NEWEST by default; equal scores keep the newest first. |
| With video | `bool` | Toggle. |
| Score | `int` 1–5 or none | One at a time; tap again to clear. |

**Actions:** a card → RP2 / RP3; **Clear all** / **Clear filters** → no filters (the sort stays); scrolling loads the next page (`nextCursor`).

### Screens 2–3 · The review viewer (`RP2-video-review`, `RP3-review-no-video`)

**Elements displayed:** one `ReviewView` at a time, in the list's order and filters; with a video, its `video.url` plays with the rating, +/-, title and description on it.

**Actions:**
- swipe up → the next review;
- **Book** → the profile's main action (TB1 for Food & Beverage; the booking start for Services; Call for Accommodation);
- **Report** → confirm → `ReportReview{ reviewId }`.

---

## Page: Public · Map

The labels pill over the map and the places sheet of one label. Only these two components are designed; the map, its pins and the bottom nav are the app's existing Map tab. Two requests feed them, `MapLabelsQuery` and `MapPlacesQuery` (see `docs/06-data-model.md` → *Map: labels and places*).

### Screen 1 · Labels pill (`MP1-pill`, board *B1 · The pill*), with its states `MP1O-pill-one`, `MP1T-pill-two`

**Opens with:** the visible part of the map (`MapBounds`).

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Label | `MapLabel.category` | `FOOD_BEVERAGE \| ACCOMMODATION \| SERVICES` | Shown as Food & Drinks · Accommodations · Entertainment, in that order; only the ones returned. |
| Count | `MapLabel.count` | `int` | Places of that label in view; "99+" from 100. |

**Actions:** a label → MP2 for that category. With no labels returned, the pill is hidden. It reloads when the map stops moving.

### Screen 2 · Places sheet (`MP2-places`, board *B2 · Food & Drinks*), with its states `MP2L-places-20`, `MP2U-places-up`

**Opens with:** `category`, the visible map (`bounds`) and `from` (the person's location, or the map centre when it is off).

**Elements displayed**

| Element | Field | Type | Notes |
|---|---|---|---|
| Header | the label of `category` | | Its icon, tinted circle and name. |
| Avatar | `MapPlace.avatarUrl?`, `.initials`, `.avatarColor` | | The photo, or else the initials on the colour; ring in the label's colour. |
| Sticker | `MapPlace.offer?{kind, label}` | | One at most: the biggest active coupon ("20% OFF"), else an event ("Event"). |
| Name | `MapPlace.name` | `string` | One line, ellipsis. |
| Rating | `MapPlace.rating?` | `number?` | One decimal; hidden without reviews. |
| Distance | `MapPlace.distanceMeters` | `int` | "350 m" up to 999 m, then "1.2 km". |

**Actions:** a place → its profile (PF1 / PS1 / PA1 by `category`); scrolling loads the next page (`nextCursor`); dragging up → MP2U; × or dragging down → back to the first height; ← → MP1.

---

## Page: Public · Areas

Areas (county, city, town, commune, village) in Search, with one profile each. Requests: `NearYouQuery`, the area blocks of `SearchPage`, `AreaInsideQuery`, `AreaPlacesQuery` (see `docs/06-data-model.md` → *Areas*). Open map uses the map requests of `docs/25-map.md`, limited to the area.

### Screen 1 · Near you (`AR1-near-you`, board *1 · Search: Near you*)

| Element | Field | Type | Notes |
|---|---|---|---|
| Area | `Area.name`, `Area.path` (the area it is in) | | "Râșnov · Brașov County"; opens the profile. |
| Picture | `pictureUrl` | image | A static map image around the person (not a live map). |
| Label counts | `Area.counts{FOOD_BEVERAGE, ACCOMMODATION, SERVICES}` | `int` | Food & Drinks · Accommodations · Entertainment. |

### Screens 2 and 5 · Areas in the results (`AR2-search-town`, `AR5-search-same-name`)

| Element | Field | Type | Notes |
|---|---|---|---|
| Area row | `Area.name`, `.kind`, `.path`, `.counts.total`, `.inside` | | "Town · Brașov County"; "County · 58 areas inside · 3,430 places". |
| Part of | `partOf: Area` | | The area one level up. |
| Same name | `AREA_GROUP{name, areas[]}` | | "<n> areas named <name>", the smaller first. |

### Screens 3, 4, 6 · The area profile (`AR3-town`, `AR4-county`, `AR6-city`)

| Element | Field | Type | Notes |
|---|---|---|---|
| Header | `Area.name`, `.kind`, `.path`, `.pictureUrl`, `.counts` | | Kind badge, "<Kind> · <area it is in>", the labels added up. |
| Inside | `AreaInsideQuery` → `sections[{kind, total, top[2]}]` | | Only when `inside` is not empty; See all lists one kind by places. |
| Places | `AreaPlacesQuery` → `PlaceResult[]` | | The smallest areas open on Places. |

**Actions:** an area → its profile; a place → its profile; **Open map** → the area's map (fitted to `Area.outline`); scrolling loads the next page.

### Bottom bar without Map (`NB1-bar-activity`, `NB2-bar-reservations`)

Option A puts **Activity** (My activity) in the Map slot, option B **Reservations**. The dot shows when something waits: an unseen change in My activity (A) or a request to answer (B).

---

## Page: Website · Landing page

The MVP website: one static page (1440 × 900 on a computer, full scroll on a phone) that sends people to the stores. **It reads no data and sends nothing to the app's API.** See `docs/22-landing-page.md`.

### Screens 1–2 · Landing page (`LP1-landing-desktop`, board *Landing · Desktop*; `LP2-landing-phone`, board *Landing · Phone*)

**Elements displayed:** fixed copy (RO / EN), the store badges, the QR (LP1) and the phone picture. Nothing comes from the backend.

**Settings (build time)**

| Setting | Type | Notes |
|---|---|---|
| `appStoreUrl`, `playStoreUrl` | `url` | The badges link here. |
| `iosAppId` | `string` | Smart App Banner on iPhone Safari. |
| `downloadLink` | `url` | `https://<site>/get`; encoded in the QR, used by **Get the app** on phones (A25). |
| `supportEmail`, `termsUrl`, `privacyUrl` | `string` / `url` | Footer links; the same Terms and Privacy as the app. |

**Actions:** App Store / Google Play → the store page · **Get the app** → the download block (computer) or `/get` (phone) · **For businesses** → the same, with `?for=business`.

---

## A. Rules and jobs the screens rely on (backend logic, not one screen)

| # | Rule / job | What the screens expect | Screens |
|---|---|---|---|
| A1 | **Service availability** | Per team member and day: `OPEN \| CLOSED \| FULLY_BOOKED` and `Slot { start, state FREE\|TAKEN }`, with the slot length = service duration. Also `nextFree(member, service)` and "Anyone" = the earliest free across the service's members. Week by week. | R3, F3, F4, F4C, F4E |
| A2 | **Table availability** | Per day `FREE \| FEW_LEFT \| FULL \| CLOSED` (month and week). Per service period, `TimeSlot { start, FREE\|TAKEN }` **for a given guest count**. `capacity`, `tableHoldMin`, `bookingHorizonMonths`, `services[]`. | TB1, TB2 |
| A3 | **Offers per day** | For a date (and service, for salons): coupons with that day's `windows[]`; events with `sittings[] { id, from, to, seatsLeft }`. A month list for TB1. `quantityLeft` and `endsAt` for CE1. | TB1, TB2*, TB3*, F4*, CE1 |
| A4 | **Opening status** | From `openingHours` + now in the business time zone: open / closes soon (< 60 min, proposal) / closed + the next opening time. Can be computed in the app if the hours are sent. | PS1, PF1, SR3, SR5 |
| A5 | **Reservation lifecycle** | Every booking creates a `Reservation` in WAITING with `answerBy = requestedAt + 24 h`. Accept → CONFIRMED; Decline + reason → DECLINED; the customer can cancel (WAITING or CONFIRMED); the host can cancel CONFIRMED. | RV1–RV6, MA1–MA5, TB3, F4, R3 |
| A6 | **Auto-decline job** | WAITING past `answerBy` → DECLINED with `NO_ANSWER`, and the customer is told. | RV2, MA3 |
| A7 | **Auto-done job** | CONFIRMED still unanswered at the start of the day after `date` → DONE. | RV6 |
| A8 | **Visits** | `visitsCount` and `lastVisitAt` per customer per business count **DONE only**. They feed the "N visits" chips, the CR1 groups and the reward rules. | RV2, RV3, RV6, CR1, CR6 |
| A9 | **Customer groups** | REGULAR / NEW / AWAY with counts (rules to confirm, see B). | CR1 |
| A10 | **Manual reward** | Create one `Reward` with one grant per chosen customer (NOT_USED). `validUntil` = send date + length. | CR2, CR3 |
| A11 | **Reward rule scheduler** | On `dayOfMonth` every month (the last day for shorter months) from `firstSendAt`, at a fixed time (proposal 10:00, business time zone): <br>1. count each customer's DONE visits from the same day last month to the day before; <br>2. match `visits { count, mode }`; <br>3. apply `repeat` (ONCE = never again for this rule) and `skipIfUnused`; <br>4. create one `Reward` (source = rule) with grants; <br>5. update `stats`. | CR4, CR8, CR9 |
| A12 | **Rule preview** | For a draft or saved rule: people matching **now** (count + the first 3 names / avatars) and `nextSendAt`. | CR4, CR6, CR8, CR9 |
| A13 | **Grant end and stop** | A grant past `validUntil` → ENDED; **Stop reward** → NOT_USED grants become STOPPED. A grant is USED when a booking uses it (`usedAt`, `bookingId`). | CR4, CR10, MA2 |
| A14 | **Notifications** | To the customer: accepted / declined (with the reason) / cancelled / auto-declined; the reward received. To the host: a new request; the customer cancelled. **Channels and design are not decided** (open question #37). | RV*, MA*, CR* |
| A15 | **Media** | Video upload → `url`, `thumbnailUrl`, `durationSec`. Views counting; likes per viewer. | HS2, HR2, PA2, R2, F2 |
| A16 | **Social** | Follow / unfollow, posts / followers / following counts, rating + reviews count, `myRating` per DONE reservation. | HP, PA1, PS1, PF1, MA3 |
| A17 | **Team** | Search users by username; invites PENDING → ACCEPTED / DECLINED / CANCELLED; PAUSED members are excluded from R1 / F1 filters, F3, "Can replace" and "Anyone" (their existing reservations stay). The salon boards still show Maria, who is Paused on TM1: that sample data is older than the Team page, so follow the rule. | TM1–TM3, R1, F1, F3, R3, F4 |
| A18 | **My activity** | Across all businesses for the signed-in customer: upcoming (WAITING + CONFIRMED, from now on), history (DONE, DECLINED, CANCELLED; newest first), reward grants (ready ending soonest first; used / ended newest first). | MA1–MA6 |
| A19 | **Search** | One query over place names, types and cities, video titles and deal titles (diacritics and small typos: #60). **Ranks** the results (best match first, #51) and returns **blocks**: a place = one block; videos and deals in blocks of 1–2 (one grid row). ALL mixes the three types; each tab returns only its own. **Cursor paging** (`nextCursor`, null on the last page; page size #53). Deals: only bookable ones (not past `endsAt`, `quantityLeft > 0`, at a business that takes bookings in the app), `endsAt` ascending in the Deals tab; `firstDate` = the first day the deal applies. **Recent searches**: saved when results are shown, newest first, delete one / all (#54). No totals are needed. | SR1–SR6 |
| A20 | **Posts** | Create a post on the author's profile: store the clip (`url`, `thumbnailUrl`, up to 100 MB; its length is not measured), `title` 1–30 and `description` 0–100 characters (enforced on the server), and an optional **single** `tag { businessId, itemType?, itemId? }` that must point to an existing place / service / room (FOOD_BEVERAGE: the place only). **From your visits** = the author's DONE reservations, newest first, with `what` and the booked service / room. A tag whose item is deleted falls back to the place. **Update**: only the author; title, description and tag (`null` removes it); the video can't change. **Delete**: only the author; permanently removes the video file, title, description, tag and engagement (views and likes) for everyone. | NP1–NP4, EP1, EP2 |
| A21 | **Accounts** | `EmailCheck` (exists or not); `UsernameCheck` (free or not, while typing); `SignUpRequest` creates the account and signs the person in. **Age**: years between `dateOfBirth` and today ≥ `MIN_AGE` (16), checked on the server too; `dateOfBirth` is private (never on the profile). Signed out, actions that need an account (+, Book, Like) open AU1 and return to where the person was after signing in. | AU1–AU5 |
| A22 | **Admin** | `AdminRole` checked on every admin request (MODERATOR: Reviews, Analytics; SUPER_ADMIN: everything). `ReviewDecision` / `HostDecision` update the item, tell the author or owner, and append to the **read-only** Audit Log (who, what, when, reason). Undo within a few seconds. Two-factor sign-in for admins; password again before rejecting a host, Platform Settings changes and User Management actions. Host application personal data and documents only for host approvers, documents through short-lived links, every view logged. | AD1–AD3 |
| A23 | **Create offers** | `OfferCreateRequest` creates an `Offer` for the host's business. **Checks:** title 1–100 and description 10–500 characters; a coupon needs a `discount` (above 0, PERCENT at most 100), an event a `bookingChannel`; `usageLimit` / `capacity` null (unlimited) or 1 or more; `startDate` today or later, `endDate ≥ startDate`, `endTime > startTime`. **Schedule:** coupons get one `windows[]` entry per day from `startDate` to `endDate` (`startTime`–`endTime`); events get one `sittings[]` entry per day with `seatsLeft = capacity`; `startsAt` / `endsAt` come from the first and last day. **Limits:** `quantityLeft` starts at the limit (null = ∞); the offer stops at the end or when the limit is reached. **Booking channel:** IN_APP bookings arrive in Reservations; PHONE shows the business phone. **Visibility:** listed in the business's Coupons & Events tab and in Search Deals (A19). | OF1–OF13, CE1, SR6 |
| A24 | **Host application** | `BusinessApplicationRequest` creates a `HostApplication` (`PENDING`) with `business { name, category, type = placeType, city, address }`, `owner` from the account + `phone`, `documents` = the certificate. **Checks:** every required field (`phone` too when `bookingChannel = PHONE`), `servicesOffered` 10–1000, capacities whole numbers ≥ 1, `to > from` on open days, `termsAccepted`, one pending application per person. Counts in `hostApplicationsWaiting`. **Approve** (AD3) makes the account a host with a `BusinessProfile` (category, `subcategoryLabel` = place type, phone, address, `openingHours`, `priceLevel`, booking default); **Reject** tells the person the reason. | BC1–BC7, AD3 |
| A25 | **Download link** | `GET /get` is a server redirect (no page, no cookies): iPhone / iPad user agents → `appStoreUrl`, Android → `playStoreUrl`, anything else → the landing page at `#download`. Keeps the query (`?for=business`, campaign values) and counts each redirect by target store and source (QR, button, business link) for the store-click numbers. Cacheable per user-agent class at the CDN edge. | LP1, LP2 |
| A26 | **Reviews** | `ReviewCreateRequest` creates a review of a DONE reservation. **Checks:** the reservation is the author's, DONE and not reviewed yet (one review per visit); `stars` 1–5 is required; `liked` / `disliked` are aspects of the place's category, never the same aspect in both; `title` (0–30) and `description` (0–100) only with a video; the video is one clip up to 100 MB, uploaded as in A20. **After:** `Reservation.myRating = stars` (MA3 shows ★ N instead of Rate). | VR1–VR6, MA3 |
| A27 | **Reviews on a profile** | `ReviewsQuery` lists a business's reviews. **Sort:** NEWEST = `createdAt` newest first (the default), OLDEST, HIGHEST = `stars` high to low then newest, LOWEST = low to high then newest. **Filters:** `withVideo`, `stars` (one value); they combine with the sort. **Paging:** cursor, `total` = how many match. **Rating:** `stats.rating` = the average of `stars`, one decimal; `stats.reviewsCount` = the number of reviews. **Report:** `ReportReview` records the report for the platform team; the review stays visible. | RP1–RP3, PF1, PS1, PA1 |
| A28 | **Map labels and places** | `MapLabelsQuery` counts the approved businesses whose location is inside `bounds`, per category, and returns only the categories with at least one. `MapPlacesQuery` lists the approved businesses of one category inside `bounds`, nearest to `from` first (then by name), with a cursor. **Offer on a place:** its active coupon with the biggest discount, else its next active event, else none. **Rating:** as A27. The client runs both again when the map stops moving. | MP1–MP2U |
| A29 | **Areas** | Areas come from official administrative boundaries, loaded per country with its kinds (RO: județ → COUNTY, municipiu → CITY, oraș → TOWN, comună → COMMUNE, sat → VILLAGE). Each approved business gets the smallest area that contains its location (at approval and when its address changes); `counts` add up over everything inside. **Search:** case- and accent-insensitive on `name` and `altNames`; areas before places in the All tab; only areas with places; the same name grouped, the smaller first, each with the area it is in. **Near you:** the smallest area with places that contains the person. **Inside:** per kind, the two with the most places; See all by places with a cursor. | AR1–AR6 |
| A30 | **Notifications** | Booking updates (accepted, declined, auto-declined, cancelled) are always sent, at any hour. **Reminders** (one hour before `start`), **Review requests** (after a reservation becomes DONE) and **Rewards & offers** (a reward grant created for the person) are sent only when the matching `NotificationSettings` field is on. While `quietHours.enabled`, none of these three is sent between `start` and `end` in `quietHours.timeZone` (end before start = overnight). | NT1, RV*, MA*, CR* |
| A31 | **Booking plan, once a month** | `BookingChannelChange` sets `BusinessProfile.bookingChannel` (`IN_APP` → Book, `PHONE` → Call on the profile and videos) and `bookingChannelChangedAt`. Allowed when the last change was a month or more ago; the server refuses an earlier change (what BK1 shows then is open question #62). Changing to `PHONE` needs `BusinessProfile.phone`. | BK1, BC5B |
| A32 | **Pins** | For each place: `kind`, `name`, `location`; with any filter on, the price for its kind (`priceLevel`; the cheapest room per night; the cheapest service; the cheapest ticket). Places too close to show apart come as one `PinGroup` with `count`. | Pins (`29-pins.md`) |

---

## B. Gaps to decide (data the designs need that is missing or undecided)

| # | Gap | Screens | Proposal / note |
|---|---|---|---|
| B1 | User roles on a business (owner, team member, customer) and the link `TeamMember.userId` ↔ signed-in user ("You") | all host screens, TM1 | Add `userId` on `TeamMember` and a role per business. |
| B2 | Business time zone | RV1, A6, A7, A11, opening status | Add `BusinessProfile.timeZone`. |
| B3 | `stats.following` | HP | Add to `stats`. |
| B4 | Viewer state: `isFollowing`, `hasLiked` (per video) | PA1, PS1, PF1, PA2, R2, F2 | Return with the profile / video. |
| B5 | Video upload: endpoint, formats, max length / size, thumbnail; view counting rule | HS2, HR2, PA2, R2, F2 | |
| B6 | Service form limits: name and description max length, description required?, duration steps and max, people max, at least one team member? | HS3, HS4 | Name 40, description 120 (proposals). |
| B7 | `Service.category` (and category tile images) and `Service.price.from`: used publicly, but not set on HS3 / HS4 | R1, F1, PS1, HS3 | Add both to the service form. |
| B8 | Room included items need a `group` (Bedroom, Bathroom, …); HR3 adds plain chips | HR3, HR4, PA3 | A group picker or an amenity checklist. |
| B9 | Deleting a service or room: what happens to future reservations and linked offers | HS4, HR4 | |
| B10 | Services list order | HS1, PS1, R1, F1 | Creation order, or manual reorder. |
| B11 | A customer's usual stylist (regular path) | R1 | The team member of their last DONE reservation. |
| B12 | Service booking after **Confirm** (customer details, sign-in) | R3, F4 | Reuse TB3 (open question #1). |
| B13 | Availability endpoints and booking horizon for services | R3, F4 | |
| B14 | F4 "Any time · All times 13:00 – 20:00": the source of the range | F4 | The member's working hours that day. |
| B15 | Event spots for services: `seatsLeft` vs `spotsLeft` naming | F4E | One field, two labels. |
| B16 | CE1: card without video; how a coupon / ticket is claimed; what `quantityLeft` counts | CE1 | Open question #3. |
| B17 | "Few left" threshold; "free to book" vs deposits | TB1, TB2 | ≤ 20 % (open question #17); #19. |
| B18 | TB3 form: validation, phone format, country list, prefill from the account, booking without an account | TB3* | Open question #16. |
| B19 | TB4 title while the reservation is WAITING ("Request sent") and Add to calendar (dropped on MA5) | TB4 | Open questions #15, #36. |
| B20 | Username search rules and privacy; how an invite is received and accepted | TM2 | Open questions #23, #25. |
| B21 | Remove from team: future reservations; who edits role / experience / specialties / languages | TM3, F3 | Open questions #22, #24. |
| B22 | Customer group rules, list order, paging, search | CR1 | Regulars 3+, New 1, Away no visit in 60 days (#26). |
| B23 | Reward: custom "Other" value and RON presets; scope (which services, combine with a coupon); the group label shown on CR10 (not on `Reward`) | CR2, CR7, CR10 | #27, #30; add `Reward.audienceGroup?`. |
| B24 | "Idea to start" templates: fixed in the app or from the backend | CR4 | |
| B25 | Rule send time, earliest first send, rewards history beyond this month | CR4, CR5 | 10:00 business time (#33). |
| B26 | Reservation: no-show display, later days on RV1, cancel confirmation and reason, auto-accept, the answer deadline for requests that start soon, holding the time while WAITING | RV1–RV6 | Open questions #34–#42. |
| B27 | My activity: empty states, picking a reward at booking (`rewardGrantId` on the booking request), cancel rules, no-show visibility, the entry point | MA1–MA6 | Open questions #43, #45–#49. |
| B28 | Avatar fallback colour: stored or derived | all people / places | Derive in the app from the id. |
| B29 | Search: when the request is sent, ranking, location / distance, page size and the end of a list, where recent searches are kept (and how many, signed-out people), one tab empty, matching (diacritics, typos), deals at accommodation places, query max length | SR1–SR6 | Open questions #50–#60; query max 100 (proposal). |
| B30 | A deal opens F4C / F4E, which also need a **service**: an offer's `appliesTo.serviceIds` can list several | SR3, SR6 | Open question #61. Proposal: `DealResult.serviceIds`; with one service open on it, with several open the services list (F1) showing only those. |
| B31 | Convert to Business: the draft (kept on the device or on the server, and for how long), the price levels, the CUI / certificate / phone checks, booking channel for accommodation, the after-send screen and the rejection message | BC1–BC7 | Proposal: keep the draft on the device until sent; price levels = `BusinessProfile.priceLevel`. |

---

## C. Entity and field index (what each object must carry, and where it is used)

| Entity | Fields used by the screens | Used on |
|---|---|---|
| **BusinessProfile** | `id`, `handle`, `name`, `verified`, `category`, `subcategoryLabel?`, `avatarUrl?`, `stats { posts, followers, following⚠, rating?, reviewsCount }`, `phone`, `address { line, city, lat, lng }`, `openingHours`, `checkIn?`, `checkOut?`, `priceLevel`, `timeZone⚠`, currency, `bookingChannel IN_APP\|PHONE`, `bookingChannelChangedAt?` | HP, PA1, PS1, PF1, PA2, R1–R3, F1–F4, TB1–TB4, MA4–MA6, SR3, SR5, NP4 |
| **Viewer state** | `isFollowing⚠`, `hasLiked⚠` (per video), signed-in `userId` + role⚠ | PA1, PS1, PF1, PA2, R2, F2, TM1 |
| **Video** | `id`, `url`, `thumbnailUrl`, `durationSec`, `views`, `publishedAt`, `likes` | HS1–HS4, HR1–HR4, PA1, PA2, PS1, R1, R2, F1, F2, CE1, SR3, SR4, SR6 |
| **Service** | `id`, `name`, `shortDescription`, `category⚠ form`, `price { amount, currency, unit VISIT\|PERSON, from⚠ form }`, `durationMin`, `peoplePerBooking`, `included[]`, `notIncluded[]`, `notAllowed[]`, `teamMemberIds[]`, `video?`; categories list for R1 / F1 tiles: `{ category, count, imageUrl⚠ }` | HS1–HS4, PS1, R1–R3, SV, F1–F4, TM3, RV*, MA*, SR3, SR4, NP4 |
| **Room** | `id`, `name`, `shortDescription`, `pricePerNight`, `guestsMax`, `included[] { group⚠, item }`, `notIncluded[]`, `notAllowed[]`, `video?` | HR1–HR4, PA1–PA3, SR3, SR4, NP4 |
| **TeamMember** | `id`, `userId⚠`, `name`, `initials`, `avatarUrl?`, `avatarColor`, `username`, `status ACTIVE\|PAUSED`, `isOwner`, `joinedAt`, `role`, `yearsExperience`, `specialties[]`, `languages[]`, `rating`, `reviewsCount`; derived: services count, `nextFree` | HS3, HS4, TM1–TM3, PS1, R1–R3, F1–F4, RV3, RV5, MA4 |
| **TeamInvite** | `id`, `username` / `userId`, `invitedAt`, `state PENDING\|ACCEPTED\|DECLINED\|CANCELLED` | TM1, TM2 |
| **User search result** | `userId`, `name`, `username`, `avatarUrl?`, invite state | TM2 |
| **Service availability** | `DayAvailability { date, state OPEN\|CLOSED\|FULLY_BOOKED }`, `Slot { start, end, state FREE\|TAKEN }`, `nextFree(member, service)`, "Any time" range⚠ | R3, F3, F4* |
| **RestaurantBookingSettings** | `capacity`, `bookingHorizonMonths`, `tableHoldMin`, `slotStepMin`, `services[] { name, from, to }` | TB1, TB2*, TB3* |
| **Table availability** | `DayAvailability { date, state FREE\|FEW_LEFT\|FULL\|CLOSED }`, `TimeSlot { start, state }` per guest count | TB1, TB2* |
| **Offer** (coupon / event) | `id`, `type`, `title`, `description`, `discount?`, `bookingChannel?` (events), `startsAt?`, `endsAt`, `quantityLeft`, `video?`, `appliesTo`, `windows[] { date, from, to }`, `sittings[] { id, date, from, to, seatsLeft }`, `minGuests?`, `maxGuests?` | OF7, OF13, CE1, TB1, TB2*, TB3*, F4*, RV2, RV3, MA1, MA4, SR3, SR6 |
| **OfferCreateRequest** (host) | `businessId`, `type`, `videoUploadId`, `title` (1–100), `description` (10–500), `discount?` (coupon), `usageLimit? \| null` (coupon), `capacity? \| null` (event), `bookingChannel?` IN_APP\|PHONE (event), `schedule { startDate, endDate, startTime, endTime }` | OF1–OF13 → creates Offer |
| **TableBookingRequest** (table booking) | `businessId`, `date`, `from`, `to`, `guests`, `offerId?`, `sittingId?`, `firstName`, `lastName`, `phone { country, number }`, `email`, `specialRequests?` (max 1000), `rewardGrantId?⚠` | TB3* → creates Reservation |
| **ServiceBookingRequest** (service booking) | `businessId`, `serviceId`, `teamMemberId \| ANY`, `date`, `from`, `to`, `offerId?`, `sittingId?`, customer details⚠, `rewardGrantId?⚠` | R3, F4* → creates Reservation |
| **Reservation** | `id`, `businessId`, `customerId`, `kind SERVICE\|TABLE\|EVENT`, `what`, `people`, `date`, `from`, `to`, `durationMin?`, `price?`, `teamMemberId?` (+ name), `offer? { COUPON: discount, pays } \| { EVENT: title, sittingId }`, `specialRequests?`, `requestedAt`, `answerBy`, `state WAITING\|CONFIRMED\|DECLINED\|CANCELLED\|DONE\|NO_SHOW`, `declineReason? FULLY_BOOKED\|CLOSED_THAT_DAY\|NO_ANSWER`, `answeredAt?`, `cancelledAt?`, `cancelledBy? CUSTOMER\|BUSINESS`, `checkedAt?`, `myRating?`, `place { businessId, name, type, city, address, phone, avatarUrl?, avatarColor }` | RV1–RV6, MA1–MA5, TB4, HP badge, NP4 (visits) |
| **Customer** (host side) | `id`, `name`, `initials`, `avatarUrl?`, `avatarColor`, `visitsCount` (DONE), `lastVisitAt`, `groups[]`, `unusedRewardIds[]` (→ `Reward.discount`, this business only), `phone`, `email` (RV3 / RV5 only) | CR1, CR2, CR3, CR6, CR10, RV1–RV6 |
| **Reward** | `id`, `businessId`, `title` (max 40), `discount`, `validFor` (input: 1_WEEK \| 2_WEEKS \| 3_WEEKS \| 1_MONTH), `sentAt`, `validUntil`, `source MANUAL \| { ruleId }`, `audienceGroup?⚠`, `grants[] { customerId, state NOT_USED\|USED\|ENDED\|STOPPED, usedAt?, bookingId? }`, `stoppedAt?`; derived: used / total | CR2–CR4, CR10, MA2, MA6 |
| **RewardRule** | `id`, `on`, `title`, `dayOfMonth`, `firstSendAt`, `visits { count 1–5, mode EXACTLY\|AT_LEAST }`, `repeat ONCE\|EVERY_MONTH`, `skipIfUnused`, `discount`, `validForDays 3\|5\|7\|30`, `stats { timesSent, people, used }`; derived: `nextSendAt`, `matchingNow` (count + the first 3 people) | CR4–CR9 |
| **MyActivity** (customer) | `upcoming[]` and `history[]` (Reservation with `place`), `rewards.ready[]` / `rewards.usedOrEnded[]` (`RewardGrantView { rewardId, place, discount, title, validUntil, state, usedAt? }`), tab counts | MA1–MA6 |
| **Search** | `SearchRequest { q, tab ALL\|VIDEOS\|PLACES\|DEALS, dealType? ALL\|EVENT\|COUPON, cursor? }` → `SearchPage { blocks[], nextCursor }`; `SearchBlock { type PLACE\|VIDEOS\|DEALS, place \| items[] }`; `PlaceResult { businessId, name, verified, category, subcategoryLabel, city, avatarUrl?, openingHours?, checkIn?, checkOut? }`; `VideoResult { itemId, itemType SERVICE\|ROOM, title, businessId, businessName, price { amount, currency, from? }, priceUnit?, people, durationMin?, thumbnailUrl }`; `DealResult { offerId, type, title, discount?, businessId, businessName, businessCategory, endsAt, quantityLeft, thumbnailUrl?, firstDate, serviceIds⚠ }` | SR1–SR6 |
| **RecentSearch** | `query`, `searchedAt` (this person's, newest first; storage⚠) | SR1 |
| **Post** | `id`, `authorUserId`, `publishedAt`, `video { url, thumbnailUrl }`, `title` (1–30), `description?` (0–100), `tag? { businessId, itemType? SERVICE\|ROOM, itemId? }` (one per post); create: `CreatePostRequest { videoUploadId, title, description?, tag? }`; update: `UpdatePostRequest { title, description?, tag? \| null }`; delete: `DeletePost { postId }` | NP1–NP4, EP1, EP2 |
| **Review** | `ReviewCreateRequest { reservationId, stars (1–5), liked[], disliked[], videoUploadId?, title? (0–30), description? (0–100) }`; `Aspect` per category (FOOD_BEVERAGE: FOOD, SERVICE, PRICE, ATMOSPHERE, CLEAN_PLACE, WAITING_TIME · SERVICES: RESULT, STAFF, PRICE, CLEAN_PLACE, ON_TIME, ATMOSPHERE · ACCOMMODATION: ROOM, CLEAN_PLACE, STAFF, LOCATION, PRICE, QUIET); sets `Reservation.myRating` | VR1–VR6, MA3 |
| **ReviewView** (on a profile) | `id`, `createdAt`, `stars`, `liked[]`, `disliked[]`, `author { name, avatarUrl?, avatarColor }`, `visit { what, date }`, `video? { url, thumbnailUrl }`, `title?`, `description?`; listed by `ReviewsQuery { businessId, sort NEWEST\|OLDEST\|HIGHEST\|LOWEST, withVideo?, stars?, cursor? }` → `{ items, total, nextCursor }`; `ReportReview { reviewId }` | RP1–RP3 |
| **MapPlace** (map) | `businessId`, `name`, `avatarUrl?`, `initials`, `avatarColor`, `category`, `placeType`, `location { lat, lng }`, `distanceMeters`, `rating?`, `reviewsCount`, `offer? { kind COUPON\|EVENT, label }`; listed by `MapPlacesQuery { bounds, category, from, cursor? }`; counted by `MapLabelsQuery { bounds } → MapLabel { category, count }[]` | MP1–MP2U |
| **Area** | `id`, `name`, `altNames[]`, `kind COUNTY\|CITY\|TOWN\|COMMUNE\|VILLAGE`, `parentId?`, `path[]`, `countryCode`, `outline`, `center`, `pictureUrl`, `counts { FOOD_BEVERAGE, ACCOMMODATION, SERVICES, total }`, `inside { kind, count }[]`; `Business.areaId`; read by `NearYouQuery`, the `AREA` / `AREA_GROUP` search blocks, `AreaInsideQuery`, `AreaPlacesQuery` | AR1–AR6 |
| **PinPlace** / **PinGroup** | `businessId`, `name`, `kind FOOD_BEVERAGE\|ACCOMMODATION\|SERVICES\|ATTRACTION`, `location { lat, lng }`, `price? { level? \| perNight? \| from? }`; `PinGroup { count, location }` | Pins (`29-pins.md`), rule A32 |
| **Account** | `EmailCheck { email } → { exists }`; `UsernameCheck { username } → { available }`; `SignUpRequest { email, firstName, lastName, username, dateOfBirth, password }`; `MIN_AGE` (16) | AU2–AU5 |
| **NotificationSettings** (per account) | `reminders`, `reviewRequests`, `rewardsOffers`, `quietHours { enabled, start, end, timeZone }`; `NotificationSettingsUpdate` (one field), `QuietHoursUpdate` | NT1; read by rule A30 |
| **BusinessApplicationRequest** | `cui`, `certificateUploadId`, `category`, `placeType`, `offers[]` (0–6), `name`, `phone? { countryCode, number }`, `bookingChannel` IN_APP\|PHONE, `priceLevel` 1–4, `address { line, city, lat, lng }`, `maxPartySize`, `venueCapacity`, `servicesOffered` (10–1000), `openingHours` (7 days `{ open, from, to }`), `notifyWhenProcessed`, `termsAccepted`, `termsVersion` | BC1–BC7 |
| **HostApplication** (from a person) | `business { name, category, type, city, address }`, `owner { name, email, phone }`, `documents`, `appliedAt`, `state` (see Admin) | BC7 → AD3 |
| **Admin** | `AdminRole`; `ReviewItem` (+ `ReviewDecision`); `AnalyticsSummary { period, videos, people, reservations, health, previous, series }`; `HostApplication` (+ `HostDecision`) | AD1–AD3 |
| **VisitForTag** | `businessId`, `name`, `verified`, `avatarUrl?`, `category`, `what`, `itemType?`, `itemId?`, `date` (DONE reservations, newest first) | NP4 |

*Screen ids with `*` cover all their states (for example, `TB2*` = TB2, TB2C, TB2E).*
