*[Version française](Confidentialite)*

## What stays on your PC

Kaze has **no account, no ads, no telemetry and no usage statistics**. Your bookmarks, history, cookies, settings and tabs are stored in `%APPDATA%\Kaze` and never sent to Kordix Studio.

## What Kaze connects to on its own

| Service | Why | When |
|---|---|---|
| GitHub | Check for and download Kaze updates | A few seconds after starting, then every 4 hours (can be turned off in *Settings → About*) |
| Ghostery | Download the Wind Shield's filter lists | At most once a week |
| Google | Download the Widevine module (Netflix, Spotify…) | On first use, then to keep it up to date |

## What only happens when you ask

Visiting sites and searching, Brume (Tor, plus `check.torproject.org` and Onionoo to show your exit country), the weather widget (Open-Meteo), Bing's image of the day, Google Fonts, Chrome extensions from the Web Store.

## How Kaze protects you

- **Isolated pages**: every site runs in Chromium's sandbox, with no access to Windows or your files.
- **Permissions on request**: camera, microphone, location, notifications, clipboard, screen capture… Kaze asks you for each site and remembers your choice if you want.
- **Brume** sets the Tor proxy *before* Tor starts: if Tor isn't ready or drops, nothing leaves with your real address.
- **Clear your data** in *Settings → Privacy*: history (last hour, 24 h or everything), and browsing data (cookies, cache, site storage, permissions).

## What the installer changes

It installs Kaze for your Windows account, creates shortcuts and adds Kaze to the **Open with** menu of `.html` and `.htm` files. It doesn't change your default browser.

The full policy, including the code signing policy, is on the [website](https://kobestars.github.io/kaze/politique.html) (in French).
