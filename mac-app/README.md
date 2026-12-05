# Unstable UX for Mac

A small native Mac app (Swift + Apple's WebKit, about 1 MB) that opens Unstable Universe Experience
in its own window. Sign-in and progress are kept between launches, the video player can go full screen,
links to other sites open in your browser, and there's a built-in offline screen.

GitHub builds it on a Mac (`.github/workflows/mac.yml`) and publishes **Unstable UX.dmg** to the
**mac-latest** release. It runs on Apple silicon and Intel Macs with macOS 12.3 or newer.

## First launch
The app isn't signed with a paid Apple developer account, so macOS asks once:
1. Open the .dmg and drag **Unstable UX** into **Applications**.
2. Open it. When macOS says it can't verify the app, click **Done** (or OK).
3. Go to **System Settings > Privacy & Security**, scroll down, click **Open Anyway**, and confirm.
After that it opens normally.
