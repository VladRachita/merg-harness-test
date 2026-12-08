# Brand files · merg.

The logo, the app icon, the loading screen, the website icons and the store icons. **Use these files as they are.** The rules and the steps per platform are in [`docs/27-brand.md`](../../docs/27-brand.md). The references are `screenshots/reference/brand-logo.png` and `brand-icons.png`.

| Folder | What is in it | Goes in |
|---|---|---|
| `logo/` | `logo.svg` (ink, coral dot: on light), `logo-white.svg` (white, sun dot: on coral and dark), `logo-black.svg` (one colour), PNGs 960 wide; `icon.svg` / `icon-512.png` (the icon with rounded corners, for small or square places); `mark-white.svg`, `mark-black.svg` (the m and the dot alone) | the website, the admin, documents |
| `app-icon/ios/AppIcon.appiconset/` | 1024 × 1024 light (no alpha), dark (transparent), tinted (grayscale) + `Contents.json` | `Assets.xcassets` (replace `AppIcon`) |
| `app-icon/android/res/` | the adaptive icon as vectors (`mipmap-anydpi-v26`, `drawable/ic_launcher_*.xml`: background, foreground, monochrome) + PNGs for Android 7 and older (`mipmap-*dpi`, 48–192 px) | `app/src/main/res/` |
| `app-icon/svg/` | SVG masters of the three iOS looks | design tools |
| `splash/android/res/` | `drawable/splash_logo.xml` (288 dp) and `values/splash.xml` (colour + `Theme.Merg.Starting`) | `app/src/main/res/` |
| `splash/ios/` | `SplashBackground.colorset`, `SplashLogo.imageset` (160 × 64 pt, @1x–@3x), the `UILaunchScreen` keys for `Info.plist` | `Assets.xcassets`, `Info.plist` |
| `splash/splash-logo.svg` | the loading-screen logo, 160 × 64 | design tools |
| `favicon/` | `favicon.ico` (16, 32, 48), `favicon.svg`, `apple-touch-icon.png` (180), `icon-192.png`, `icon-512.png`, `icon-512-maskable.png`, `site.webmanifest` | the website root |
| `store/` | `app-store-icon-1024.png`, `google-play-icon-512.png`, `google-play-feature-graphic-en.png` / `-ro.png` (1024 × 500) | App Store Connect, Google Play Console |

Colours: Coral `#FF5A4F` → Coral deep `#E8403A` (the icon's 150° gradient), Sun `#FFC94D`, Ink `#1D1B22` (`color.logo` in `tokens.json`).

Every file comes from one drawing of the m, the dot and the letters, so they all match. To change one, change the drawing on the design canvas and export again; do not edit a single file by hand.
