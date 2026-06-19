# Accord — color systems that already work

A single-file web app for picking color schemes you can actually ship. Thirty curated five-role systems, each one a complete, accessible set of background, surface, text and accent. Click any color to copy it. Open one to watch it run a real interface, with WCAG contrast checked and one-click exports.

**Live demo:** https://rohitjz.github.io/accord-color-systems/

> No build step, no dependencies, no tracking. One `index.html` you can open offline or host anywhere.

## What makes it different

Most palette tools hand you five swatches and leave the hard part — "will this actually work as an interface?" — to you. Accord answers that for you.

- **Every scheme is a real system.** Five named roles (`base · surface · ink · accent · secondary`), so every color has a job. No arbitrary 4/5/6-color sets.
- **See it running, not just swatched.** The featured palette drives a live mini-UI on the homepage — heading, buttons, a card, a live sparkline — and recolors smoothly when you shuffle. Open any scheme to inspect the same layout up close.
- **Accessibility is built in, not bolted on.** Body text, accent buttons and secondary roles are each contrast-checked and badged (AAA / AA / Large). Derived neutrals (muted text, borders) are generated as tints so every scheme clears WCAG AA — verified across all 30.
- **Take it with you.** Export any scheme as a hex list, CSS variables, a Tailwind color object, JSON tokens, or a downloadable SVG swatch card. Every scheme has a shareable deep link (`#nord`, `#cotton-candy`, …).
- **Keyboard-friendly.** `/` to search, `s` to shuffle the feature, `Esc` to close.

## The library

Thirty systems across light, dark and pastel:

- **Developer favorites** — Nord, Gruvbox, Catppuccin, Rosé Pine, Tokyo Night, Dracula, Everforest, One Dark, Solarized.
- **Editorial & earthy** — Terracotta, Mustard Ink, Desert Clay, Orchard, Bauhaus, Cobalt & Saffron, Mono Slate.
- **Jewel & moody** — Forest Luxe, Emerald Sea, Plum Velvet, Coral Charcoal, Midnight.
- **Pastel** — Cotton Candy, Pistachio Cream, Lavender Milk, Peach Sorbet, Periwinkle Pop, Mint Macaron.
- …and more. Filter by mood (Light, Dark, Pastel, Warm, Cool, Bold, Calm, Earthy, Jewel, Soft, Editor) or search by name or hex.

## How the auto-theming works

Each palette stores its five role colors. At render time the app derives the rest of a usable theme:

- `muted` (secondary text) = `mix(ink → base, 0.34)`
- `border` = `mix(surface → ink, 0.16)`
- `on-accent` (button label) = whichever of black/white maximizes contrast on the accent

The tint amounts were parameter-searched so all 30 systems clear WCAG AA, and the shipped code was verified end-to-end (the real render path run across every palette) to confirm zero contrast failures.

## Run it

Just open `index.html` in any modern browser. That's the whole app.

```bash
git clone https://github.com/rohitjz/accord-color-systems.git
cd accord-color-systems
open index.html      # macOS — or double-click the file
```

## Tech

Vanilla HTML/CSS/JS in one file. Fraunces + Hanken Grotesk + JetBrains Mono via Google Fonts. Bespoke inline SVG icons, film grain, glass-dome card depth, a cursor spotlight that glows in each card's own accent, and a live themed product preview as the hero. All motion respects `prefers-reduced-motion`.

## Palette credits

The "developer favorites" group uses the published color values of these open-source themes, credited to their authors: [Nord](https://www.nordtheme.com/), [Gruvbox](https://github.com/morhetz/gruvbox), [Catppuccin](https://catppuccin.com/), [Rosé Pine](https://rosepinetheme.com/), [Tokyo Night](https://github.com/enkia/tokyo-night-vscode-theme), [Dracula](https://draculatheme.com/), [Everforest](https://github.com/sainnhe/everforest), [One Dark](https://github.com/atom/atom), and [Solarized](https://ethanschoonover.com/solarized/). The remaining schemes are original.

## License

[MIT](LICENSE) © Rohit Jaiswal
