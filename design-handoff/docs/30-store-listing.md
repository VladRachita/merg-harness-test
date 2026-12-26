# 30 · Store listing images

The images for the **App Store** and **Google Play** listings, in English and Romanian, and where each one goes. They are made for the stores, not built into the app. The app icons and the loading screen are in `27-brand.md`.

> Design canvas (private, owner access): https://claude.ai/artifact/5317zoDgLoVqdsUCq6HUpd, page **Store · Listing images**.

Files: [`../assets/store-listing/`](../assets/store-listing/) (screenshots) and [`../assets/brand/store/`](../assets/brand/store/) (store icons and feature graphics). Every file is a PNG without transparency.

## 1. What goes where

Upload the screenshots **in the order of their file names** (01 to 04), for each language.

| Store | Where | Size | English | Romanian |
|---|---|---|---|---|
| App Store | iPhone screenshots: **iPhone with Dynamic Island (medium display)**. Required. | 1206 × 2622 | `store-listing/app-store/en/iphone-dynamic-island-medium-1206x2622/` | `…/app-store/ro/iphone-dynamic-island-medium-1206x2622/` |
| App Store | iPhone screenshots: **iPhone with Dynamic Island (large display)** | 1320 × 2868 | `store-listing/app-store/en/iphone-dynamic-island-large-1320x2868/` | `…/app-store/ro/iphone-dynamic-island-large-1320x2868/` |
| App Store | App icon | 1024 × 1024 | from the build (`27-brand.md` §4); `brand/store/app-store-icon-1024.png` is the same image | — |
| Google Play | Main store listing → Phone screenshots | 1080 × 1920 | `store-listing/google-play/en/phone-1080x1920/` | `…/google-play/ro/phone-1080x1920/` (add Romanian under Manage translations first) |
| Google Play | Main store listing → Feature graphic | 1024 × 500 | `brand/store/google-play-feature-graphic-en.png` | `brand/store/google-play-feature-graphic-ro.png` |
| Google Play | Main store listing → App icon | 512 × 512 | `brand/store/google-play-icon-512.png` | — |

The four screenshots, the same in every set:

| # | File | Shows | Headline (EN / RO) |
|---|---|---|---|
| 1 | `01-short-videos.png` | the merg. logo; a place's video with **Book** on the side; a deal card "15% OFF" | "Discover places in short videos." / "Descoperă locuri în clipuri scurte." |
| 2 | `02-rewards-deals.png` | My activity → Rewards: three rewards from places you visited, the first one popped out | "Rewards and deals from places you love." / "Recompense și oferte de la locurile tale preferate." |
| 3 | `03-video-reviews.png` | a review in video: who wrote it, the stars, a title and one line | "Real reviews, in video." / "Recenzii reale, pe video." |
| 4 | `04-my-bookings.png` | My activity → Upcoming: three confirmed bookings (place, what, days as words, no times), and the notification "Maestro Bistro accepted your booking" | "All your bookings in one place." / "Toate rezervările tale într-un singur loc." |

## 2. What the images show, and what they leave out

- **Customer features only**, the four above. No business (host) screens.
- **The only numbers are discount badges** ("15% OFF"). No prices, durations, capacities, counts, dates, times or time limits; days are words ("Tomorrow", "Saturday").
- **No business rules:** answer times, cancellation terms, "single use", how a discount is applied.
- **No customer data:** sample names are fictional (Maestro Bistro, Maestro Host, Studio Glow, Ana Ionescu); no notes, visits or contacts.
- **Logo colours:** ink headlines with the second line in coral, a light warm background; the merg. logo on the first image and on the feature graphic.
- **4+ friendly:** no alcohol in the images (the review image shows a plate and cutlery only).

## 3. Store rules these images follow

**App Store**, checked on Apple's pages (Screenshot specifications; App Review Guidelines 2.3):
- iPhone needs at least one screenshot for **iPhone with Dynamic Island (medium display)** (1179 × 2556 or 1206 × 2622). The large-display set (1260 × 2736, 1290 × 2796 or 1320 × 2868) is optional; both are in this folder.
- Each size takes 1 to 10 screenshots, as .jpeg, .jpg or .png. They can't include alpha channels or transparencies.
- iPad screenshots (13-inch, 2064 × 2752 or 2048 × 2732) are required only if the app supports iPadOS. None are made.
- 2.3.3: screenshots show the app in use, not only title art, a login page or a splash screen; text and image overlays are allowed.
- 2.3.7: screenshots should not include prices or terms.
- 2.3.8: screenshots must suit a 4+ rating, even if the app is rated higher.
- 2.3.9: use fictional account information, not a real person's data.

**Google Play**: Google's help pages could not be read when these files were made, so check these points in Play Console when uploading:
- Phone screenshots: 2 to 8, JPEG or 24-bit PNG without transparency; each side between 320 and 3840 px, the long side at most twice the short one. These are 1080 × 1920.
- Some promoted places in Play ask for at least 4 screenshots at 1080 px or more; this set has 4, at 1080 × 1920.
- Feature graphic 1024 × 500, JPEG or 24-bit PNG without transparency. App icon 512 × 512 PNG.
- The "15% OFF" badges show the app's own deals. Check them against Play's rules for promotional text in graphics before submitting.

## 4. Also needed to publish (not images)

| Store | What | Limit or rule |
|---|---|---|
| App Store | Name | 2–30 characters |
| App Store | Subtitle | up to 30 characters |
| App Store | Promotional text (optional) | up to 170 characters |
| App Store | Description | up to 4000 characters |
| App Store | Keywords | up to 100 bytes; each keyword longer than 2 characters; no other apps' or companies' names |
| App Store | Privacy Policy URL | required for iOS apps |
| App Store | Support URL | required; it must lead to real contact information (address, email or phone) |
| App Store | App privacy answers, age rating, and a sign-in for App Review | in App Store Connect |
| Google Play | Title, short description, full description | 30, 80 and 4000 characters (check in Play Console) |
| Google Play | Privacy policy, Data safety, content rating, target audience | in Play Console |

## 5. Changing an image

Change the board on the canvas page **Store · Listing images**, then export again. App Store boards are drawn at 440 × 956 and exported at 3× (1320 × 2868), then scaled to 1206 × 2622. Google Play boards are drawn at 360 × 640 and exported at 3× (1080 × 1920); the feature graphic at 1024 × 500. Keep §2 true: a new screen must exist in the version you publish.
