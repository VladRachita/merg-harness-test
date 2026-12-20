# 08 · Content, copy and languages

## Languages
EN (default), RO, DE, IT, ES, FR. The designs were checked against the longest strings (e.g. "Habitación familiar", "Kinderhaarschnitt", "Massaggio di coppia").
Translations that already exist in the designs are in [`../strings.json`](../strings.json):
- `accommodation_rooms_list` — PA1 rooms grid (count, room names, "/ night", Details, Play video, guests).
- `salon_services_list` — R1/F1 (Team, Everyone, categories, service names, "from", Details, minutes, people).

All other copy is English in the designs and must go through the app's localisation system (no hard-coded strings).

## Overflow rules
| Element | Rule |
|---|---|
| Public/host card title | max 2 lines, ellipsis |
| Coupon ticket title | 1 line, ellipsis (tell hosts to keep titles short) |
| Post title / description (NP2, NP3) | hard caps 30 / 100 characters with counters; never ellipsized in the editor |
| Address pill | 1 line, ellipsis |
| Pills, chips, prices, times, counts | never wrap, never truncate; reduce label words instead (icons carry meaning) |
| Video caption | max 2 lines |
| Info bar on video | title 1 line, facts 1 line |
| Category tile label | 1 line, ellipsis |

## Copy used in the designs (EN)
- Profile CTAs: **Follow**, **Call**, **Book now**.
- Video: **Book**, **Call**, "+N more", "N views · <date>".
- Calendar: **Who**, "Can replace <name>", "When · <Month YYYY>", Morning / Afternoon / Evening, **Confirm**, "<Day, dd Mon> · with <name>".
- First visit: **Choose a stylist**, **Anyone**, "First free stylist", **Pick a time**, "With <name> · next free".
- What's included sheet: "What's included · N", **Not included**, **Not allowed**.
- Host: "Everything here is shown on your video", **Included · N**, **Not included**, **Not allowed**, **Add**, **Who does it**, "/ visit", "/ night", **Save service**, **Save room**, **Save changes**, **New service**, **New room**, "Start with a video", "No video yet", **Add a video**, "Pick a clip that shows the service / room", **Skip**, **Next**, "Recents".
- About: "Open now · Closes 23:59", "Closes soon · Until 22:30", "Closed · Opens 09:00", "Check-in 14:00 / Check-out 11:00", "Price level", Budget / Moderate / Expensive / Luxury, "© OpenStreetMap".
- Coupons: "All", "Events", "Coupons", "20% OFF", "10 RON OFF", "Today", "1 day", "n days".
- Customers & rewards: full list in [`13-customers-rewards.md`](13-customers-rewards.md) §10. The reward message is the host's own text (max 40 characters). Duration chips are built so "1 săptămână / 2 săptămâni / 1 lună" fit.
- Reservations: full list in [`14-reservations.md`](14-reservations.md) §10 ("N requests to answer", "Oldest: 2 h ago", **Answer**, "Waiting for you", "Confirmed", "Done", **Accept**, **Decline**, "Fully booked", "Closed that day", **Decline request**, **Cancel reservation**, "Did <name> come?", **No-show**, **Yes, done**). Copy is category-neutral ("what · N people", never "stylist" or "haircut" in fixed text).
- My activity: full list in [`15-my-activity.md`](15-my-activity.md) §10 ("My activity", "Upcoming · N", "Rewards · N", "History", "Waiting", "Confirmed", "Declined", "Cancelled", "Ready to use · N", "Used or ended · N", **Rate**, **Book again**, "Waiting for <place>", **Cancel request**, **Book with <place>**).
- Search: full list in [`16-search.md`](16-search.md) §11 ("Search places, videos, coupons…", "Recent", **Clear all**, "No results for “<query>”", "Check the spelling or try fewer words.", "All", "Videos", "Places", "Deals", "Events", "Coupons", "Tap a deal to book with it: the coupon or event is already picked.", "Loading more"). No result counts in any label.
- Admin dashboard: full list in [`19-admin.md`](19-admin.md) §9; every page name exactly as in §1 there. The admin is English-only unless decided otherwise.
- Account: full list in [`18-account.md`](18-account.md) §8 ("Your profile", "Sign in to post videos, book and keep your rewards.", **Create account**, **Sign in**, "Privacy & data", "Continue with email", **Continue**, "Available", "Date of birth", **Change** / **Pick date**, "Day", "Month", "Year", **Cancel**, **Confirm**, "You need to be 16 or older to create an account."). Months as names, localised.
- Coupons & events: full list in [`20-coupons-events.md`](20-coupons-events.md) §8. The element names from the host's sketch are kept exactly ("Upload Video Promo", "Short clips perform best (15-30s)", "Title", "Description", "Minimum 10 characters required", "Value", "Usage Limit", "Capacity", "Booking channel", "In-app", "Phone", "Active Schedule", "Start Date", "End Date", "Start Time", "End Time", **Create Coupon**, **Create Event**), plus the checklist ("To create the coupon", "<n> of 6 done", "<n> left on the checklist", "Checklist: all 6 done") and one explaining line per setting. Dates, 24-hour times, the currency and the schedule sentence are localised. The title and the description are the host's own text (100 / 500 characters).
- Video review: full list in [`23-video-review.md`](23-video-review.md) §9 ("Review", "How was it?", "Tap a star", the star words Bad · Not great · OK · Good · Great, "What you liked", "What you didn't like", the aspects per category, "Add a video?", "Optional", "People see it with your stars.", "One video · up to 100 MB", **Post review**, **Post without video**, **Change**, **Remove**, "Add a title (optional)", "Add a description (optional)", "Review posted"). The title and description are the reviewer's own text (30 / 100 characters).
- Profile reviews: full list in [`24-profile-reviews.md`](24-profile-reviews.md) §7 ("<n> reviews", "No reviews yet", "Newest", "Oldest", "Highest score", "Lowest score", "With video", **Clear all**, "Sort reviews", "No reviews match", "Try another score, or show all reviews.", **Clear filters**, "Swipe up for the next review", **Book**, **Report**, "Report this review?"). The rating keeps one decimal in the local format (4.6 / 4,6).
- Map labels and places: full list in [`25-map.md`](25-map.md) §5 ("Food & Drinks", "Accommodations", "Entertainment", "99+", "<n>% OFF", "Event", distances "350 m" / "1.2 km"). The map's labels are not the sign-up's ("Food & Beverage", "Accommodation"), which keep the owner's words.
- Areas: full list in [`26-areas.md`](26-areas.md) §7 ("Near you", "<area> is part of", "<n> areas named <name>", "Open map", "Inside", "<Kinds> · <n>", "See all <n> <kinds>", the kinds County · City · Town · Commune · Village and their RO words, "Activity" / "Reservations"). Area names are official, with diacritics.
- Notifications: full list in [`28-notifications.md`](28-notifications.md) §6 ("Notifications", "Always on", "Booking updates", "You choose", "Reminders", "Review requests", "Rewards & offers", "Quiet hours", "Quiet", "Start", "End", "Time zone", "Save quiet hours" and the line under each). The app's Romanian names stay (Notificări, Mementouri, Cereri de recenzii, Recompense & oferte, Ore liniștite, Început, Sfârșit, Fus orar, Salvează orele liniștite); the lines under them are new. Times are 24-hour.
- Merg cards (BC5B, BC5BP, BK1): full list in [`21-business-conversion.md`](21-business-conversion.md) §9. The plan names In-app, By phone and No bookings, and Book and Call, stay exactly. "You can change this anytime from booking settings" is now "You can change this once a month".
- Pins: full list in [`29-pins.md`](29-pins.md) §7 (the four kinds, "<n> RON", "<n> RON / night", "from <n> RON", Budget · Moderate · Expensive · Luxury, "<n> places" for the group). Prices use the local number format.
- Convert to Business: full list in [`21-business-conversion.md`](21-business-conversion.md) §9. The owner's texts are kept word for word ("Convert to Business", "Step 1 of 3 • Quick check first", "Step 2 of 3 • Quick & Easy", "Step 3 of 3 • Almost done!", "CUI (Tax ID)", "Company Certificate", "Before you upload", "Business Category", "What kind of place is it?", "What do you offer?", "How do you take bookings?", "Price Range", "Business Address", "Max Capacity per Reservation", "Venue capacity", "Services Offered", "When are you open for customers?", the Terms of Service text, **Continue to Business Info**, **Continue to Hours**, **Create Business Account**); only **Continue** was added. Place types and offers are a fixed list: translate the names, keep the emoji. Weekday names and 24-hour times are localised. The Terms text needs a legal translation per language.
- Website landing page: Romanian and English only (two static pages, `/ro` and `/en`); the EN copy and a proposed RO translation are in [`22-landing-page.md`](22-landing-page.md) §6, with the page title and description. Use the official App Store and Google Play badges in the page language.
- New post: full list in [`17-new-post.md`](17-new-post.md) §9 ("New post", "Pick one clip · up to 100 MB", **Change video**, "Add a title", "Add a description", "n / 30", "n / 100", "Tag", "Add a title to publish", "This is how people see it", **Publish**, "Tag a place", "Search places", "From your visits", **Done**, "Edit post", **Save**, **Delete video**, "Delete this video?", "The video and everything linked to it are deleted for everyone. You can't undo this."). The person's title and description are not translated.
- **Customers' gender is unknown**: never "he / she / his / her" in copy about a customer. Use their first name or "they" ("We let them know so they can book another time.").
- Team: full list in [`12-team.md`](12-team.md) §5 ("Team", "Invite to team", "Active · N", "Paused · N", "Invites · N", "Owner", "Invited · waiting for an answer", "Team member", "Remove from team", …).
- Table booking and offers: full list in [`11-table-booking.md`](11-table-booking.md) §9 ("Book a table", "Choose a time", "Choose an offer", "Any time", "Location maximum capacity · N", "Sittings", "N seats left", "Your details", "First name", "Last name", "Confirm reservation", …).
- Currency in samples: RON. Format prices with the user's locale.
