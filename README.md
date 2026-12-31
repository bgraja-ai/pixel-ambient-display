# Pixel Ambient Display

A simple, touch-controlled PWA for a spare Android phone: clock, weather and microphone spectrum.

## Publish it (free, using GitHub Pages)
1. Create/sign in to a GitHub account.
2. Create a new **public** repository, e.g. `pixel-ambient`.
3. Upload the files in this folder to the repository root (not the ZIP itself).
4. In the repository open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. Open the shown `https://YOURNAME.github.io/pixel-ambient/` address on the Pixel 4a in Chrome.

## Install on the Pixel
1. Rotate the phone to landscape and connect it to Wi-Fi.
2. Open the published HTTPS URL in Chrome.
3. Tap Chrome's ⋮ menu → **Install app** (or **Add to Home screen**) → Install.
4. Launch **Ambient** from the home screen.
5. Tap **VISUALIZER → Start microphone**, then allow microphone permission.
6. Tap **Keep screen on**. If unavailable, Android Settings → Display → Screen timeout → choose the longest available.
7. Use the CLOCK / WEATHER / VISUALIZER buttons to change screens.

## Weather and privacy
- Weather uses Open-Meteo and refreshes every 15 minutes. It tries device location; if location permission is denied/unavailable, it falls back to Hubballi, Karnataka. Edit the fallback coordinates in `index.html` if desired.
- Microphone access is only requested after tapping Start. The audio stream is analysed locally with the Web Audio API; this app does not record, store, or upload audio.
- HTTPS is required for browser microphone access and screen wake lock. The first weather fetch needs internet.

## Notes
- The app is designed for landscape. Android/browser may ignore a programmatic orientation request; rotate the phone manually if needed.
- The service worker caches the app shell for repeat visits, but weather still needs internet.
- Keep the phone ventilated, use moderate brightness, and avoid leaving a charging phone in direct sunlight.
