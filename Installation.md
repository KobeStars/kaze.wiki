*[Version française](Installer-Kaze)*

## Requirements

Windows 10 or 11, 64-bit.

## Install

1. Download **`Kaze-Setup-x.y.z.exe`** from the [latest release](https://github.com/KobeStars/kaze/releases/latest).
2. Run it. The installer speaks English or French depending on your Windows language.
3. Read the license and privacy page, choose the install folder, then finish.

Kaze installs for your Windows account only (no administrator rights needed) and creates a desktop shortcut and a Start menu entry.

### “Windows protected your PC”

The installer is not code-signed yet, so Windows SmartScreen doesn't recognize it and shows a blue screen. Click **More info**, then **Run anyway**. You only need to do this once.

The full source code is public: you can check exactly what the installer contains, or [build it yourself](Building-from-source).

## First launch

A welcome page asks four things: your first name (optional, to greet you on the home page), a theme, where to put the tabs and your search engine. Everything can be changed later in **Settings**, and the welcome page stays available in Souffle (<kbd>Ctrl</kbd> + <kbd>K</kbd>, then type “Welcome”).

The first time you open a video protected by DRM (Netflix, Spotify…), Kaze downloads Google's Widevine module in the background. It can take a few seconds.

## Updates

Kaze checks for a new version a few seconds after starting, then every 4 hours. It downloads it in the background and installs it the next time you restart Kaze; your tabs reopen.

You can see the installed version, check now or turn automatic updates off in **Settings → About**.

## Default browser and “Open with”

The installer adds Kaze to the **Open with** menu of `.html` and `.htm` files. Kaze doesn't register itself as the Windows default browser yet.

## Uninstall

Use **Windows Settings → Apps → Installed apps → Kaze → Uninstall**. Your data (bookmarks, history, settings) stays in `%APPDATA%\Kaze`: delete that folder too if you want to remove everything.
