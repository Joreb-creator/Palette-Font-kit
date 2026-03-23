# 🎨 Palette Font Kit

A browser-based **random aesthetic generator** that produces cohesive color palettes and font pairings for designers and developers. No build tools, no frameworks, no dependencies — just one `index.html` file.

---

## ✨ Features

### Color Palette
- Generates curated 4–6 color palettes from a hand-picked pool of 20 themes
- **Live color explorer** — hover any swatch to instantly preview it at full scale
- **Saturation ramp** — 8-stop strip showing the full grey → vivid range of any color
- **Saturation & Lightness sliders** for fine-grained color exploration
- **WCAG 2.1 AA contrast badges** on every swatch (vs white and vs black)
- Click the large preview block to copy the hex value to clipboard

### Font Pairing
- 18 curated Google Fonts with 12 hand-picked heading + body pairings
- **Scrollable font picker** — browse and select any font for heading or body independently
- Each font option shows a live "Aa" preview rendered in that actual typeface
- **4 typography sliders** — heading size, heading weight, body size, body weight
- **Custom text inputs** — type your own headline and body text, preview updates live

### Save & Export
- **Save favorites** — stores up to 20 palette + font combinations in `localStorage`
- **Re-apply or delete** any saved combination
- **Copy CSS variables** — exports `--color-1` through `--color-n` + font family vars
- **Download JSON** — machine-readable export of the full combination

### UX
- **Dark / Light mode** toggle, persists across reloads
- **Keyboard shortcuts** — see table below
- Fully responsive down to 320px
- Smooth animations with `prefers-reduced-motion` support
- Colors rendered on `<canvas>` — immune to iframe or browser CSS overrides

---

## 🚀 Getting Started

No installation needed. Just open the file in your browser:

```bash
# Clone the repo
git clone https://github.com/your-username/palette-font-kit.git

# Open directly in browser
open index.html
```

Or serve it with any static server:

```bash
# Using VS Code Live Server extension
# Right-click index.html → Open with Live Server

# Using Python
python -m http.server 8080

# Using Node
npx serve .
```

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Space` | Shuffle palette + fonts |
| `S` | Save current combination |
| `C` | Copy CSS variables |
| `T` | Toggle dark / light mode |

---

## 📁 Project Structure

```
palette-font-kit/
└── index.html      # The entire app — HTML, CSS, and JS in one file
└── README.md       # This file
```

Everything lives in a single self-contained file with no external dependencies beyond Google Fonts (loaded lazily, only when needed).

---

## 🛠️ Tech Decisions

**Why a single HTML file?**
The goal was zero setup — anyone can download and open it instantly without installing Node, npm, or any toolchain.

**Why `<canvas>` for color swatches?**
When running inside iframes (like VS Code's Live Preview or claude.ai), the host page can inject CSS that strips `background-color` from elements. Canvas pixel data is written directly to a bitmap buffer and is completely immune to CSS overrides.

**Why curated fonts instead of the full Google Fonts library?**
Loading all of Google Fonts upfront would be slow and most pairings look bad. We keep a list of 18 high-quality families and 12 hand-picked pairings to guarantee every result looks intentional.

**Why `localStorage` instead of a backend?**
Keeping it static means no server costs, no auth, no database — and the tool works offline after the first load.

---

## 🗺️ Roadmap

- [ ] Variable font axis controls (weight, width, slant)
- [ ] ZIP export with sample HTML + CSS starter file
- [ ] Shareable URL export (encode state in URL hash)
- [ ] SCSS variable export
- [ ] Accessibility: suggested color pairings for UI use

---

## 📄 License

MIT — generated palettes and font pairings may be used freely in personal and commercial projects.

---

## 🙏 Credits

- Fonts via [Google Fonts](https://fonts.google.com)
- Color contrast formula: [WCAG 2.1](https://www.w3.org/TR/WCAG21/#dfn-relative-luminance)
- Built as part of a front-end development learning project