---
title: GitHub Soft Dark Theme Showcase
tags:
  - obsidian
  - theme
  - github-soft-dark
  - primer
status: active
created: 2026-12-11
---

# GitHub Soft Dark — Theme Showcase

A dark theme with reduced contrast for comfortable viewing in low-light environments, based on GitHub's official **Primer Soft Dark** (`dark_dimmed`) palette.

## Typography & Inline Elements

Regular body text uses `#d1d7e0` on `#212830` for crisp legibility without harsh glare. Here is **bold text**, *italic text*, ==highlighted text==, ~~strikethrough~~, `inline code`, and a keyboard shortcut <kbd>Ctrl</kbd> + <kbd>P</kbd>.

- Internal link: [[GitHub Soft Dark]]
- Unresolved link: [[Uncreated Note]]
- External link: [GitHub Primer Design System](https://primer.style)
- Inline tags: #github #soft-dark #low-light

### Heading Level 3
#### Heading Level 4
##### Heading Level 5
###### Heading Level 6

---

## Callouts (GitHub Alerts Style)

> [!note] Note
> Useful information that users should know, even when skimming content.

> [!tip] Tip
> Helpful advice for doing things better or more easily.

> [!important] Important
> Key information users need to know to achieve their goal.

> [!warning] Warning
> Urgent info that needs immediate user attention to avoid problems.

> [!caution] Caution
> Advises about risks or negative outcomes of certain actions.

> [!quote] Blockquote
> "Reduced contrast in low-light environments makes long reading and writing sessions far easier on the eyes."

## Code & Syntax Highlighting

```typescript
// GitHub Soft Dark — Primer Prettylights syntax colors
interface ThemePalette {
  canvas: string;
  inset: string;
  foreground: string;
  accent: string;
}

const softDark: ThemePalette = {
  canvas: "#212830",
  inset: "#151b23",
  foreground: "#d1d7e0",
  accent: "#478be6",
};

export function describeTheme(palette: ThemePalette, contrast = 9.7): string {
  const isComfortable = contrast >= 7.0 && palette.canvas !== "#000000";
  return isComfortable ? `Soft Dark (${palette.canvas})` : "High Contrast";
}
```

## Tables

| Surface | Primer Token | Hex Code | Usage |
| :--- | :--- | :--- | :--- |
| Canvas | `--bgColor-default` | `#212830` | Editor & main reading area |
| Inset | `--bgColor-inset` | `#151b23` | Sidebars, ribbon, inputs |
| Muted | `--bgColor-muted` | `#262c36` | Code blocks, cards, headers |
| Overlay | `--overlay-bgColor` | `#2a313c` | Modals, menus, buttons |
| Border | `--borderColor-default` | `#3d444d` | Dividers & container outlines |

## Tasks & Lists

- [x] Map official GitHub Primer `dark_dimmed` tokens
- [x] Configure CodeMirror 6 & Prism syntax highlighting
- [x] Style GitHub Alerts callouts and tables
- [ ] Enjoy comfortable late-night note-taking in Obsidian
