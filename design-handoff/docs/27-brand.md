# 27 · Brand — the logo, app icon, loading screen, favicon and store icons

Merg's logo is **merg.**, Idea 1 on the **Brand · Logo ideas** page of the design canvas. The other ideas stay on the canvas for the record; only Idea 1 is in this handoff.

Every file is in [`../assets/brand/`](../assets/brand/) (map of the folder: [`assets/brand/README.md`](../assets/brand/README.md)). Use the files as they are: do not redraw the logo, retype it in a font or recolour it.

References:
- `screenshots/reference/brand-logo.png`: the logo, the icon and the mark, clear space, smallest sizes, colours, what not to do.
- `screenshots/reference/brand-icons.png`: the app icon on iOS and Android, the store icons, the website icons and the loading screen.
- `screenshots/{small,medium,large}/sp1-loading.png`: the loading screen (`SP1`) at 360 × 640, 390 × 844 and 430 × 932.

## 1. The idea

- In Romanian **“Merg.”** is a whole sentence: *I walk. I'm going.*
- The **m** is you on your way. The **dot** is where you arrive: a café, a salon, a deal near you. It is the full stop of the sentence.
- One letter and one dot: the icon reads at 16 px and works in one colour.

## 2. The logo

The letters are drawn, not typed: one line weight, round ends and joins, no font. The dot is the full stop.

| File | Use it on | Letters · dot |
|---|---|---|
| `logo/logo.svg` · `logo.png` (960 × 381) | white and light colours | Ink `#1D1B22` · Coral `#FF5A4F` |
| `logo/logo-white.svg` · `logo-white.png` | coral, dark, and photos with a dark scrim | White · Sun `#FFC94D` |
| `logo/logo-black.svg` | one-colour print, stamps, embossing | Ink · Ink |
| `logo/icon.svg` · `icon-512.png` | anywhere the logo must be small or square: avatars, the admin top bar | the app icon (§4) with rounded corners |
| `logo/mark-white.svg` | coral surfaces only | the m and the dot, no letters |
| `logo/mark-black.svg` | one-colour uses of the mark | Ink · Ink |

- **The box.** The logo files' box is centred on the letters' x-height. The g's tail uses the space at the bottom; the same space is left at the top. Centre the file and the letters look centred.
- **Size by width.** Give the logo a width, never a height. Smallest: **64 px wide** on screens, **20 mm** in print. Smallest icon: **16 px**.
- **Clear space:** `x` on every side, where `x` is the height of the m. Nothing else goes inside it.
- **Don't:**
  - put the sun dot on white (it is hard to see; use `logo.svg`, which has a coral dot);
  - use any other colour for the letters or the dot;
  - stretch the logo, rotate it, or add shadows or outlines;
  - type "merg." in a font in place of the file;
  - put the logo on a busy photo without a dark scrim.

## 3. Colours

The logo has its own colours, in `tokens.json` under `color.logo`:

| Token | Value | Used for |
|---|---|---|
| `logo.coral` | `#FF5A4F` | the app icon, the loading screen, the dot on light |
| `logo.coralDeep` | `#E8403A` | the end of the icon's gradient (150°, from `logo.coral` top-left to `logo.coralDeep` bottom-right) |
| `logo.sun` | `#FFC94D` | the dot on coral and on dark |
| `logo.ink` | `#1D1B22` | the letters on light (the same value as `text.primary`) |

These colours are **only** for the logo, the app icon, the loading screen, the favicon and the store graphics. Buttons, links and accents in the app keep the app's tokens (`brand.accent` `#7155E0`, `action.primary`).

## 4. The app icon

One design everywhere: the coral gradient, the white m and the sun dot. The mark is about 69 % of the icon's width and optically centred: its box sits slightly right of the middle, because the dot weighs less than the m.

### iOS

Copy `app-icon/ios/AppIcon.appiconset/` into `Assets.xcassets`, replacing the existing `AppIcon`. It uses Xcode's single-size format: one 1024 × 1024 file per look, and Xcode makes the other sizes.

| Look | File | Notes |
|---|---|---|
| Light (default) | `AppIcon-1024.png` | opaque, no alpha channel, square corners (iOS rounds them) |
| Dark | `AppIcon-1024-dark.png` | transparent background: iOS puts its dark background behind; the m is coral, the dot sun |
| Tinted | `AppIcon-1024-tinted.png` | grayscale on black: iOS applies the person's tint |

`Contents.json` already lists the three looks. It needs Xcode 16 or later for the dark and tinted looks; older versions show only the light one.

### Android

The adaptive icon (Android 8+) is made of vectors. Copy `app-icon/android/res/` into the app module's `src/main/res/`:

| File | What it is |
|---|---|
| `mipmap-anydpi-v26/ic_launcher.xml`, `ic_launcher_round.xml` | the adaptive icon: background + foreground + monochrome |
| `drawable/ic_launcher_background.xml` | the coral layer, 108 dp, with the same 150° gradient |
| `drawable/ic_launcher_foreground.xml` | the white m and the sun dot, **50 dp wide**, centred inside the 66 dp safe zone |
| `drawable/ic_launcher_monochrome.xml` | the same shapes in one colour, for themed icons (Android 13+) |
| `mipmap-{mdpi…xxxhdpi}/ic_launcher.png`, `ic_launcher_round.png` | PNGs for Android 7 and older (48–192 px) |

In `AndroidManifest.xml`: `android:icon="@mipmap/ic_launcher"` and `android:roundIcon="@mipmap/ic_launcher_round"`. Delete the old `ic_launcher*` files first (the template's `mipmap-*/ic_launcher*.webp` and `drawable-v24/ic_launcher_foreground.xml`) so they do not clash with or override these.

The launcher picks the shape (circle, squircle, rounded square); the mark stays inside every one of them (`brand-icons.png`, *Any launcher mask*).

SVG masters of the three iOS looks: `app-icon/svg/`.

## 5. The loading screen (SP1)

What people see while the app starts: **coral `#FF5A4F` filling the screen and the white logo (sun dot) in the middle, 160 × 64 pt**. It is the same size on every phone and the same on iOS and Android, in light and dark mode. No spinner, no text, no animation.

### Android

The system draws it with the SplashScreen API (`androidx.core:core-splashscreen`, so it also works below Android 12):

1. Copy `splash/android/res/drawable/splash_logo.xml` and `splash/android/res/values/splash.xml`.
   - `splash_logo` is the logo as a 288 dp vector, 160 dp wide, inside the 192 dp circle the system keeps.
   - `splash.xml` has the colour `splash_background` and the theme `Theme.Merg.Starting`.
2. In `splash.xml`, set `postSplashScreenTheme` to the app's own theme (it says `Theme.Merg`).
3. Give the launcher activity `android:theme="@style/Theme.Merg.Starting"`.
4. In that activity, call `installSplashScreen()` before `super.onCreate()`.

### iOS

The loading screen is defined in `Info.plist`, without a storyboard (iOS 14+):

1. Copy `splash/ios/SplashBackground.colorset` and `splash/ios/SplashLogo.imageset` into `Assets.xcassets`.
   - The image set has PNGs at @1x, @2x and @3x, 160 × 64 pt, with the logo centred on its x-height.
2. Add the `UILaunchScreen` dictionary from `splash/ios/Info.plist-UILaunchScreen.xml` to `Info.plist`, replacing any `UILaunchStoryboardName`.

### How long it stays

- Only while the app starts. Never add a delay to show it longer.
- If the first screen needs data before it can draw (the session, the first videos), keep the loading screen up until then:
  - Android: `setKeepOnScreenCondition`;
  - iOS: the first SwiftUI view draws the same coral screen with `SplashLogo` at the same size and place, so nothing jumps.
- If it is still not ready after **3 s**, show the first screen with its own loading state.
- Leave with the system's default transition.

## 6. The website favicon

For the landing page ([`22-landing-page.md`](22-landing-page.md) §7). Serve the files in `favicon/` from the site root and add to every page's `<head>`:

```html
<link rel="icon" href="/favicon.ico" sizes="32x32">
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
<link rel="manifest" href="/site.webmanifest">
```

| File | What it is |
|---|---|
| `favicon.ico` | 16, 32 and 48 px, each drawn at its own size |
| `favicon.svg` | the icon with rounded corners, for browsers that take SVG |
| `apple-touch-icon.png` | 180 × 180, opaque, square corners (iOS rounds them) |
| `icon-192.png`, `icon-512.png` | the icon with rounded corners, for Android home screens (listed in `site.webmanifest`) |
| `icon-512-maskable.png` | full bleed, the mark smaller, for launchers that cut their own shape |

## 7. The stores

| Store | Where it goes | File |
|---|---|---|
| App Store | the app icon comes from the build (§4) | `store/app-store-icon-1024.png` is the same image (1024 × 1024, no alpha), for App Store Connect pages and marketing |
| Google Play | Main store listing → App icon | `store/google-play-icon-512.png` (512 × 512, square corners; Play rounds them) |
| Google Play | Main store listing → Feature graphic, per language | `store/google-play-feature-graphic-en.png`, `-ro.png` (1024 × 500, no alpha) |

The feature graphics are the ones on the canvas's **Store** page with the logo in place of the typed "merg"; nothing else changed. The store screenshots do not show the logo, so they are not part of this update.

## 8. Where the logo goes in other designs

| Place | Was | Now |
|---|---|---|
| Website top bar (LP1, LP2), [`22-landing-page.md`](22-landing-page.md) §3 | `merg` typed in Roboto 700 | `logo/logo.svg`: 72 wide on computers, 68 on phones, in a 44-tall link |
| Admin top bar (AC1), [`19-admin.md`](19-admin.md) §3 | red **M** mark 28 (`#E5383B`) | `logo/icon.svg` at 28 × 28 |

The LP and AD references still draw the old version. Build them with the logo files above.

## 9. Definition of done

- [ ] iOS: `AppIcon` is the coral m. in light, dark and tinted; no older icon files remain.
- [ ] Android: the adaptive icon shows the coral m. in every launcher shape; themed icons show the m and the dot; Android 7 shows the PNG.
- [ ] The loading screen is coral with the white logo, 160 × 64, in the middle on small, medium and large phones, on iOS and Android, in light and dark mode. It matches `screenshots/*/sp1-loading.png`.
- [ ] The loading screen stays only until the first screen is ready (at most 3 s, then the first screen with its own loading state); no extra delay; no jump between the system's screen and the app's first view.
- [ ] The website serves `favicon.ico`, `favicon.svg`, `apple-touch-icon.png` and `site.webmanifest` with the four `<head>` tags; the browser tab shows the icon.
- [ ] The website and admin top bars use `logo.svg` / `icon.svg` (§8), never typed text.
- [ ] Google Play has the 512 icon and the EN and RO feature graphics; App Store Connect shows the 1024 icon.
- [ ] Nowhere is the logo redrawn, retyped, recoloured or stretched; coral and sun are not used for app buttons or accents.
