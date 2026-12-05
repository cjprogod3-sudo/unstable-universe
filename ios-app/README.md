# Unstable UX for iPhone & iPad

A real app (Capacitor) that opens Unstable Universe Experience full screen, with its own icon,
splash screen and an offline screen. GitHub builds it on a Mac, so no Mac or Xcode is needed.

## Get the app
1. On GitHub: **Actions** > **iPhone & iPad app** > **Run workflow** (or just push changes to `ios-app/`).
2. When it finishes (about 10 minutes), download **Unstable UX.ipa** from the **ios-latest** release
   (Releases on the repo's front page).
3. Open **Sideloadly** on the PC, plug in the iPhone/iPad, drag the .ipa in, sign in with an Apple ID
   that's allowed to sign apps, and press Start. Turn on auto-refresh so it re-signs every 7 days.
4. First launch: Settings > General > VPN & Device Management > trust the Apple ID's developer profile.
   (Developer Mode must be on: Settings > Privacy & Security > Developer Mode.)

## How it works
- `capacitor.config.json` points the app at the live site, so updates to the site show up in the app
  right away with no reinstall. The app adds `UUXApp/1` to its user agent; the site uses that to hide
  website-only things (the install button and web alerts).
- `www/offline.html` is built into the app and shows when there's no internet.
- `ios/` is the Xcode project (icon and splash in `ios/App/App/Assets.xcassets`).

Change the icon: replace `ios/App/App/Assets.xcassets/AppIcon.appiconset/AppIcon-512@2x.png` (1024×1024, no transparency).
