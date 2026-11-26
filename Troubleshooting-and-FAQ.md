*[Version française](Depannage-et-FAQ)*

## Troubleshooting

**Windows shows “Windows protected your PC” when I install Kaze.**
The installer isn't code-signed yet. Click **More info**, then **Run anyway**. See [Installation](Installation).

**Netflix or Spotify won't play.**
On first use, Kaze downloads Google's Widevine module: wait a few seconds and reload the page. Make sure you have the latest version (*Settings → About*).

**A site doesn't work properly.**
Turn the Wind Shield off for that site (click the shield icon in the toolbar), then reload. If you use Brume, try without it: some sites block the Tor network.

**Brume is slow, or Google asks me to prove I'm not a robot.**
That's how Tor works: your traffic goes through three relays around the world, and sites see an address shared by many people. Use **New address** in the Brume window, or turn Brume off for that site.

**A Chrome extension doesn't work.**
Kaze supports extensions that act inside pages (dark mode, translation, developer tools…). Some advanced Chrome APIs aren't available yet. You can [open an issue](https://github.com/KobeStars/kaze/issues) with the extension's name.

**An update doesn't install.**
Updates install when Kaze restarts. Check *Settings → About*: it shows the update status, or the error if the check failed.

**Where are my data?**
In `%APPDATA%\Kaze` (button **Open the data folder** in *Settings → About*).

## FAQ

**Is Kaze free?** Yes, completely, with no ads.

**Is it open source?** Yes, under the [MIT license](https://github.com/KobeStars/kaze/blob/main/LICENSE). Only the name “Kaze” and the logo are reserved: a modified version must use another name and logo.

**What is it built on?** Electron (castLabs build, for Widevine), so Chromium renders the pages: sites work like in Chrome. The interface is written in TypeScript and React.

**Is it available in English?** Yes: Kaze follows your Windows language (English or French); switch in *Settings → General → Language*.

**Is there a version for macOS or Linux?** Not for now: Kaze is made for Windows 10 and 11.

**Can I import my bookmarks from Chrome or Firefox?** Not yet.

**How do I report a bug or suggest an idea?** Open an [issue](https://github.com/KobeStars/kaze/issues) with what happens and your Kaze version (*Settings → About*). English and French are both fine.
