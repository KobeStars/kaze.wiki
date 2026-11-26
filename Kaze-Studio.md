*[Version française](Kaze-Studio-FR)*

Kaze Studio is a code editor built into the browser. Open it with <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>E</kbd>, the `</>` icon in the sidebar, or Souffle.

<img src="https://kobestars.github.io/kaze/images/kaze-studio.jpg" alt="Kaze Studio: file tree, editor and preview with the console" width="760">

## Projects

- **New project**: creates a folder in `Documents\Kaze Studio` with an `index.html`, a `style.css` and a `script.js`.
- **Open a folder or a file** from your PC; recent projects are listed on the start screen.
- **Open in Kaze Studio**: right-click a web page (or use the Studio button) to copy that page into a local project and experiment with it. Scripts are removed; images and links point to the original site.
- **Export** the project as a `.zip`.

The file tree lets you create, rename (double-click), move (drag and drop) and send files to the Recycle Bin.

## The editor

Kaze Studio uses **Monaco**, the editor behind VS Code: syntax highlighting, autocompletion, Emmet, multiple cursors, and every VS Code command with <kbd>F1</kbd>.

- <kbd>Ctrl</kbd> + <kbd>S</kbd> saves, <kbd>Ctrl</kbd> + <kbd>W</kbd> closes the file.
- **Format** the file with Prettier, or turn on *Format on save*.
- **Snippets**: ready-made blocks (navigation bar, card grid, contact form, flexbox centering, dark theme…). Select code and save it as your own snippet; snippets also show up in autocomplete with the 風 prefix.

## Live preview

- The preview updates **as you type** (with an adjustable delay) or **on save**. CSS is hot-reloaded without reloading the page.
- It's served by a small local server (127.0.0.1, protected by a token): relative paths, `fetch` and ES modules work like on a real site.
- Choose a desktop, tablet, mobile or custom size, and rotate it.
- Put the preview on the right, at the bottom, or in a separate window.
- The **console** shows the page's logs and errors.

## Settings

**Settings → Kaze Studio**: preview mode and delay, layout, editor theme (like Kaze, Ink, Washi, VS Code dark or light, high contrast), minimap, word wrap, format on save. The editor font is set in **Settings → Fonts**.
