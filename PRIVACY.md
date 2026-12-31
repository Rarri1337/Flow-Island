[English](README.md)　·　[Русский](README_RU.md)

# Privacy · data practices

This description covers the 1.9.9 release. To restore the player selection, the app stores the last source identifier locally. Flow Island reads enabled player metadata, playback state and artwork. Accessibility can expose UI labels in supported players, call windows and Clock. The app monitors selected system events such as audio device changes, power, network state and keyboard indicators. Calendar and reminder access can expose titles, times and meeting links. The reviewed code does not include a Messages reader, analytics SDK or an automatic crash upload service.

The recording indicator checks for the system stop button via Accessibility. Delayed notifications use window size and position. Neither feature records screen pixels or audio.

Preferences, notes and timer state use local user defaults. The shelf stores references, bookmarks and sometimes copies in Application Support/FlowIsland. Unpinned items are eligible for cleanup after 24 hours. Pins persist. A separate browser extension reads allowed pages’ media information. A local bridge exchanges track and command files. It removes stale entries during scans, so files can remain while the app is closed.

Cover art requests may contact remote image hosts and Yandex album pages, disclosing network information and album identifiers. The optional Weather tab stores your chosen city locally. When opened with a city configured, it sends the city name, optional country code and language to Open-Meteo for lookup and city coordinates to Open-Meteo for the forecast. The provider receives your IP address. Remove the city from Settings → General to stop requests. Enabled update checks contact the feed and download host. Services receive network requests under their own policies. Flow Island checks GitHub Releases daily by default. GitHub receives the request, including your IP address. Disable scheduled checks in Settings → Advanced → Updates.

Revoke access in macOS or the browser. See [removal](docs/en/uninstall.md). GitHub reports are public. Do not include personal information.
