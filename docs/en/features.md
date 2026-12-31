[English](../en/features.md)　·　[Русский](../ru/features.md)　·　[Flow Island](../../README.md)

# Features and compatibility

macOS 14 or later. The app contains arm64 and x86_64 code. Testing here used Apple silicon. Intel and every macOS version have not been tested. A notch is optional. Use General to select an external display.

| Source | Verification |
|---|---|
| Yandex Music desktop | Playback, track changes and metadata tested on a Mac, including a minimized window. Requires Accessibility. Player layout and interface language matter. |
| Spotify desktop | Artwork, artist, album, progress and play/pause tested. Other controls depend on the player. |
| Apple Music desktop | Automation adapter present. No active library track was available to test transport. |
| Chrome | Script loaded on Spotify, Yandex Music and Apple Music websites. Full pause path tested with local silent audio. No live site playback claim. |
| Other integrations | VK Desktop, SoundCloud, VK, YouTube and YouTube Music adapters are experimental. Safari and other Chromium browsers lack full device testing. Browser helper is separate from the DMG. |

![Compact view](../../assets/screenshots/compact.png)
![Yandex desktop player view with sample metadata](../../assets/screenshots/player.png)

The island also offers a stopwatch, notes, app shortcuts, audio output selection, battery and network notices. Unpinned shelf entries expire after about 24 hours. Calendar and Reminders are optional. Call controls depend on recognizable buttons. Flow Island does not provide a Messages inbox or replace every macOS alert. Appearance adjusts size, cover, glow and motion.

![Power](../../assets/screenshots/power.png)
![Calendar](../../assets/screenshots/calendar.png)
![Settings](../../assets/screenshots/settings.png)

## System requirements

For a MacBook or desktop Mac, use a supported, patched macOS version from 14 onward. Only the current development Mac was exercised. External screen placement is implemented but needs wider testing. Local timers and notes work offline. Streaming, artwork downloads and updates require internet access. See [permissions](permissions.md).

![Quick note](../../assets/screenshots/quick-actions.png)

## Weather

- Weather sits beside Timer. Its background follows the entire island.
- Now shows temperature and feels-like temperature. Use the arrows in Hourly for the next 24 hours. Week shows precipitation chances and temperature ranges for seven days.
- Select Choose city and enter a name. Add a country code to narrow the search, for example Paris, FR. The arrow opens Weather on your Mac.
- Forecasts come from [Open-Meteo](https://open-meteo.com/) and may differ from Apple Weather. No device location permission is required.
