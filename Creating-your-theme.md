*[Version française](Creer-son-theme)*

This tutorial takes you from an idea to a shared `.kazetheme` file: picking colors, setting them in the theme maker, keeping everything readable, then going further with shapes, fonts, the home page and CSS.

Allow 10 minutes for a first theme. Everything happens in **Settings** (<kbd>Ctrl</kbd> + <kbd>,</kbd>).

## Contents

1. [Before you start: theme or template?](#1-before-you-start-theme-or-template)
2. [Find your idea](#2-find-your-idea)
3. [Open the theme maker](#3-open-the-theme-maker)
4. [The 9 colors, one by one](#4-the-9-colors-one-by-one)
5. [Pick colors from elsewhere](#5-pick-colors-from-elsewhere)
6. [Check readability](#6-check-readability)
7. [Save, edit, delete](#7-save-edit-delete)
8. [A matching light and dark theme](#8-a-matching-light-and-dark-theme)
9. [Shapes, blur and icons](#9-shapes-blur-and-icons)
10. [Fonts](#10-fonts)
11. [Match the home page](#11-match-the-home-page)
12. [Going further with CSS](#12-going-further-with-css)
13. [Share your theme](#13-share-your-theme)
14. [Two complete palettes to copy](#14-two-complete-palettes-to-copy)

---

## 1. Before you start: theme or template?

Kaze separates two things:

| | What it changes | Where |
|---|---|---|
| **Theme** | The interface's 9 colors | Settings → Themes |
| **Template** | A complete style: a theme, plus shapes, blur, fonts and a bit of CSS | Settings → Templates |

A template is a great starting point: apply the one closest to your idea (Sumi-e, Neon Tokyo, Frosted glass, Synthwave…), then adjust its colors in the theme maker. If you don't like the result, **Go back to my previous style** in Templates undoes everything.

## 2. Find your idea

Before touching any color, decide three things:

- **Light or dark?** Kaze works it out from the background color and passes it on to websites: sites with a dark mode will follow.
- **A mood**: one word is enough (“matcha tea”, “summer night”, “kraft paper”, “terminal”).
- **A single strong color**: that's your accent. Keep the rest of the palette calm, or the eye won't know where to look.

A photo, poster or wallpaper you like is the best source: the theme maker can pick colors from it (step 5).

## 3. Open the theme maker

1. **Settings → Themes**.
2. In **Theme choice**, pick the theme closest to your idea: it will be your base (Ink and Tokyo Night for a dark theme, Washi and Sakura for a light one).
3. Click **Create a theme** (or **Edit this theme** if it's already one of yours).

The maker opens with a name field and the 9 colors. **The preview is live**: the whole Kaze interface changes while you work, and goes back to its theme if you cancel.

## 4. The 9 colors, one by one

Click a box to select it, then set its color.

| Color | Where it shows | Tip |
|---|---|---|
| **Page background** | Behind pages and large areas | Choose it first: it decides whether the theme is light or dark. |
| **Sidebar and title bar** | Sidebar, title bar, tab strip | One step darker than the background (dark theme) or a bit deeper (light theme). |
| **Panels** | Settings, Souffle, drawers, menus | Slightly different from the background so floating windows stand out. |
| **Active tab** | The selected tab | Lighter than the sidebar in dark themes, white or nearly white in light ones. |
| **Address bar** | The address and search field | Often the same as the panels. |
| **Borders** | Separators and outlines | Very close to the background: you should sense it, not see it. |
| **Text** | All main text | As much contrast with the background as possible. |
| **Secondary text** | Hints, shortcuts, dates | Between text and background, but still readable (see step 6). |
| **Accent** | Main buttons, switches, selection, active tab | Your strong color. Kaze picks white or black text on top of it by itself. |

**Suggested order**: background → text → secondary text → sidebar → panels → active tab → address bar → borders → accent. Big surfaces first, details last.

> **Tip**: for a harmonious theme, keep the same hue for the background, sidebar, panels and borders and only change the lightness. For example, a very dark green for the sidebar, slightly lighter for the background, lighter still for the panels.

## 5. Pick colors from elsewhere

- **The eyedropper** next to each color picks a color **anywhere on screen** (a website, a photo open in another window…).
- **Colors from an image…**: choose an image on your PC; it appears in the maker. Select a box (say *Accent*), then click the image where you want: the box takes that color.

Quick method from a photo: the largest, calmest area gives the **background**, the darkest one the **sidebar**, the brightest detail the **accent**.

## 6. Check readability

A beautiful theme you can't read is useless. Targets (WCAG accessibility guidelines):

| Pair | Minimum contrast ratio |
|---|---|
| Text / background | **4.5:1** (aim for 7:1 or more) |
| Secondary text / background and panels | **4.5:1** |
| Accent / background (when the accent is used as text: links, selection) | **3:1** |

To measure, paste your two colors into a contrast checker (for example WebAIM's: search “WebAIM contrast checker”).

Also check for real:

- open **Souffle** (<kbd>Ctrl</kbd> + <kbd>K</kbd>) and **Settings**: do the panels stand out from the background?
- hover the tabs: is the active tab clearly different?
- look at a light web page: the sidebar shouldn't feel glaring next to it.

## 7. Save, edit, delete

- **Save and apply** stores the theme under its name and applies it. It then shows up in **Theme choice** with the built-in themes.
- To tweak it: select it, then **Edit this theme**.
- To delete it: the small trash icon next to its name (**Delete this theme**).

## 8. A matching light and dark theme

In **Settings → Themes → Theme choice**:

- **By time of day**: a light theme during the day, a dark one at night, at the hours you choose.
- **Like Windows**: follows Windows light or dark mode.

Either way you choose a **Light theme** and a **Dark theme**. For a real pair, create the dark version first, then start from it for the light one, keeping **the same accent** (maybe a little darker in light mode so it stays readable) and the same background hue.

**Accent color per Current** replaces the accent with each workspace's color: handy to see at a glance which Current you're in.

## 9. Shapes, blur and icons

**Settings → Interface** completes the colors:

- **Corner rounding**: 0 for a sharp style (Terminal, Brutalist), large for a soft one (Frosted glass, Pastel).
- **Blur strength** and **Panel transparency**: panels become translucent and let the page show through. With high transparency, keep panel colors that contrast well with the text.
- **Shadows**: none, soft or strong.
- **Density**: compact, normal or airy.
- **Icon size** and **style**: line, filled or brush.

## 10. Fonts

**Settings → Fonts** sets three fonts: **Interface**, **Headings** and **Code editor (Kaze Studio)**, with size, weight, line height and spacing.

- Import a `.ttf`, `.otf` or `.woff2` file, or type the exact name of a **Google Fonts** font (for example “Noto Sans JP”): it's downloaded and kept on your PC.
- A good rule: a plain font for the interface, one with character for the headings.

## 11. Match the home page

**Settings → Home page**:

- pick a background that goes with your colors: one of the 20 gallery backgrounds, a solid color, a gradient (two colors from your palette), your own image or video;
- adjust **Dim the background** so the clock and widgets stay readable;
- adapt the **search bar style** (glass, filled, outline, underlined).

## 12. Going further with CSS

**Settings → Advanced → Kaze custom CSS** applies your own CSS to the browser interface (not to websites, nor to the home page). The theme colors are available as variables:

| Variable | Content |
|---|---|
| `--accent`, `--bg`, `--chrome`, `--surface`, `--text`, `--muted`, `--border`, `--tab`, `--address` | The theme's 9 colors |
| `--on-accent` | White or black, readable on the accent |
| `--accent-soft` | The accent, very transparent (selection backgrounds) |
| `--radius`, `--radius-s`, `--radius-l` | Corner radii |
| `--ui-family`, `--titres-family`, `--code-family` | The fonts |

The active theme is also exposed as `:root[data-theme='sombre']` (dark) or `:root[data-theme='clair']` (light).

Useful elements: `.sidebar` (sidebar), `.tab` and `.tab.is-active` (tabs), `.address__field` (address bar), `.toolbar` (toolbar), `.titlebar` (title bar), `.page-slot__frame` (the page frame).

**Example**: an active tab underlined with the accent and a pill-shaped address bar.

```css
.tab.is-active {
  box-shadow: inset 0 -2px 0 var(--accent);
}
.address__field {
  border-radius: 999px;
  border: 1px solid var(--border);
}
:root[data-theme='sombre'] .sidebar {
  background: color-mix(in srgb, var(--chrome) 88%, var(--accent));
}
```

Learn from the templates: when you apply one, its CSS is copied into this field, with comments.

> To change how a **website** looks (rather than Kaze), use **CSS / JS per site**, just below.

## 13. Share your theme

**Settings → Sharing → Export…** creates a `.kazetheme` file containing:

- the active theme's colors;
- the chosen fonts, the interface (shapes, blur, icons, toolbar), the animations;
- the home page (except your own image or video) and the custom CSS.

**Not** included: imported font files, your images, your custom cursor and your per-site rules. If your theme uses an imported font, tell people which one to add (ideally a Google Fonts font, easy to find).

To install a theme you received: **Settings → Sharing → Import…**, then pick the file. The theme is added to your list and applied.

Feel free to share your creations in an [issue](https://github.com/KobeStars/kaze/issues): the best ones could become templates.

## 14. Two complete palettes to copy

Create a theme, then copy these values into each box. Contrasts have been checked.

**Matcha (light)**: cream paper and tea green.

| Color | Value |
|---|---|
| Accent | `#4F6E24` |
| Page background | `#F3F1E7` |
| Sidebar and title bar | `#E7E4D3` |
| Panels | `#FBFAF4` |
| Text | `#1E2419` |
| Secondary text | `#5E6655` |
| Borders | `#D6D2BE` |
| Active tab | `#FFFFFF` |
| Address bar | `#FBFAF4` |

Text on background 14:1, secondary text 5.3:1, accent 5.2:1.

**Yoru (dark)**: bluish night and an amber lantern.

| Color | Value |
|---|---|
| Accent | `#E0A43A` |
| Page background | `#10131A` |
| Sidebar and title bar | `#0C0F14` |
| Panels | `#171B24` |
| Text | `#E8ECF2` |
| Secondary text | `#8B93A3` |
| Borders | `#252B37` |
| Active tab | `#1E2430` |
| Address bar | `#171B24` |

Text on background 15.7:1, secondary text 6:1, accent 8.4:1.

Together they make a pair for **By time of day**: Matcha during the day, Yoru at night.
