*[Version française](Fonctions)*

Every feature in Kaze is named after a wind. Most of them can be reached from **Souffle** (<kbd>Ctrl</kbd> + <kbd>K</kbd>).

## 息 Souffle — the command palette

<kbd>Ctrl</kbd> + <kbd>K</kbd> opens a search box over everything: type an address, a search, the name of an open tab, a bookmark, a page from your history or an action (“split”, “theme”, “VPN”, “templates”…). Arrow keys to move, <kbd>Enter</kbd> to run.

<img src="https://kobestars.github.io/kaze/images/kaze-souffle.jpg" alt="The Souffle command palette open over a page" width="760">

## 縦 Tabs

- Vertical tabs in a collapsible sidebar (<kbd>Ctrl</kbd> + <kbd>B</kbd>), or tabs on the right, top or bottom (**Settings → Interface**).
- Drag and drop to reorder, middle-click to close, right-click for more (duplicate, mute, move to another Current…).
- <kbd>Ctrl</kbd> + <kbd>1</kbd> to <kbd>Ctrl</kbd> + <kbd>9</kbd> jump straight to a tab.

## 流 Currents — workspaces

A Current groups its own tabs, with a name, a color and an icon: work, projects, leisure… Switch with the icons at the bottom of the sidebar. The accent color can follow the active Current (**Settings → Themes**).

## 双 Split view

Two sites side by side (<kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>S</kbd>). Drag the divider to resize, double-click it to swap the two pages.

## 端 Responsive mode

<kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>M</kbd> shows the current page on several devices at once: iPhone SE, iPhone 15, Pixel 8, Galaxy S24, iPad mini, iPad Air, a laptop and a Full HD screen, in portrait or landscape. Scrolling, clicks and typing are synchronized across all of them.

<img src="https://kobestars.github.io/kaze/images/kaze-responsive.jpg" alt="Responsive mode: one article on an iPhone, an iPad and a laptop" width="760">

## 盾 Wind Shield — ad and tracker blocker

Built on Ghostery's blocking engine with the EasyList and EasyPrivacy lists, refreshed at most once a week. The shield icon in the toolbar shows how many items were blocked on the page; click it to turn the Shield off for that site. Allowed sites are listed in **Settings → Wind Shield**.

## 霧 Brume — the built-in VPN

Brume sends your tabs through the **Tor network**: sites no longer see your IP address or your country. It's free, with no account. You can pick the exit country (France, Switzerland, Germany, Netherlands, United Kingdom, United States, Canada, Sweden, Japan) or let Tor choose.

- It's slower than a direct connection, and some sites (Google…) may ask you to prove you're not a robot.
- Tor can use a different exit address from one site to another: that's normal.
- If Tor drops, pages stay blocked until Brume reconnects or is turned off, so your real address never leaks.

## 微 Brise — sleeping tabs

Tabs you haven't looked at for a while (20 minutes by default) go to sleep to free up memory and reload as soon as you come back. Tabs playing sound never sleep. Settings in **Settings → Brise**.

## 嵐 Storm — focus mode

Start a Storm from the toolbar or Souffle: the distracting sites in your list (YouTube, Reddit, social networks… you choose) are blocked for the length of the session (25 minutes by default). Even a restart won't end it early.

## 側 Side panel

Pin web apps on the right edge (Discord, Spotify, Claude, ChatGPT, Notion…) and open them next to your page without leaving it.

## 拡 Chrome extensions

Paste the link of an extension from the Chrome Web Store in **Settings → Extensions** (or in Souffle: “Add this extension”): Kaze downloads and installs it, with its toolbar button and popup. Extensions that work inside pages (dark mode, translation, developer tools…) run well; some advanced Chrome features aren't available yet. You can also load an unpacked extension from a folder.

## 映 Netflix, Spotify and protected content

Kaze uses castLabs' build of Electron, which includes Google's Widevine, and is signed for it: Netflix, Spotify, Disney+ and other DRM-protected services play like in Chrome.

## 筆 Kaze Studio

A code editor with live preview, built into the browser: see [Kaze Studio](Kaze-Studio).

## Find, zoom, downloads

- <kbd>Ctrl</kbd> + <kbd>F</kbd> finds text in the page.
- <kbd>Ctrl</kbd> + <kbd>=</kbd> / <kbd>Ctrl</kbd> + <kbd>-</kbd> / <kbd>Ctrl</kbd> + <kbd>0</kbd> zoom in, out and back to 100%.
- History (<kbd>Ctrl</kbd> + <kbd>H</kbd>), bookmarks (<kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>O</kbd>) and downloads (<kbd>Ctrl</kbd> + <kbd>J</kbd>) open in a drawer on the side.
