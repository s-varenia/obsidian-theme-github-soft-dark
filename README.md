# GitHub Soft Dark for Obsidian

> A dark theme with reduced contrast for comfortable viewing in low-light environments — faithful to GitHub's official **Primer Soft Dark** (`dark_dimmed`) design system.

![GitHub Soft Dark preview](./preview.png)

## Features

- **Authentic GitHub Soft Dark Palette**: Built directly from official `@primer/primitives` `dark-dimmed` tokens (`#212830` canvas, `#151b23` inset sidebars, `#262c36` muted surfaces, `#d1d7e0` soft primary text, `#9198a1` muted text, `#3d444d` borders).
- **Reduced Eye Strain**: Carefully balanced contrast ratios (WCAG AA/AAA compliant without stark `#000000` / `#ffffff` glare) for long reading and writing sessions in low light.
- **Native Obsidian Accent Color Support**: Defaults to GitHub Soft Dark blue (`#478be6`), automatically adapts links, tags, checkboxes, toggles, buttons, focus rings, selection, active sidebar item, and the active tab bar when you change **Settings → Appearance → Accent color** (clicking **Reset** restores `#478be6`).
- **GitHub Markdown Experience**: H1/H2 bottom borders, GitHub-style inline code pills, bordered tables with alternating rows, Primer topic-pill tags, GitHub Alerts callouts (`[!note]`, `[!tip]`, `[!important]`, `[!warning]`, `[!caution]`), and `<kbd>` keycaps.
- **Prettylights Syntax Highlighting**: Matches GitHub Soft Dark syntax colors in both **Live Preview** (CodeMirror 6) and **Reading View** (Prism).
- **Complete Workspace Coverage**: Sidebars, tabs (with an accent top bar on the active tab), modals, Quick Switcher, Command Palette, Properties/Frontmatter, Graph View, and Canvas.
- **Style Settings Support**: Optional toggles via the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin, including a one-click switch to the **Classic Dark Dimmed** palette (`#22272e` / `#1c2128` / `#adbac7`) and optional colorful headings.

## Color Palette

| Role | Token | Hex |
| :--- | :--- | :--- |
| Main Canvas / Editor | `--bgColor-default` | `#212830` |
| Sidebars / Ribbon / Inputs | `--bgColor-inset` | `#151b23` |
| Cards / Code Blocks / Headers | `--bgColor-muted` | `#262c36` |
| Modals / Popovers / Buttons | `--overlay-bgColor` | `#2a313c` |
| Borders & Dividers | `--borderColor-default` | `#3d444d` |
| Primary Text | `--fgColor-default` | `#d1d7e0` |
| Muted Text & Icons | `--fgColor-muted` | `#9198a1` |
| Faint / Syntax Punctuation | `--fgColor-disabled` | `#656c76` |
| Links, Focus & Active Tab Bar | `--fgColor-accent` | `#478be6` *(follows Accent color)* |
| Primary Accent Fill | `--bgColor-accent-emphasis` | `#316dca` *(derived from Accent color)* |
| Success / Tip | `--fgColor-success` | `#57ab5a` |
| Warning / Attention | `--fgColor-attention` | `#c69026` |
| Danger / Caution | `--fgColor-danger` | `#e5534b` |
| Done / Important | `--fgColor-done` | `#986ee2` |

## Installation

### From Obsidian Community Themes
1. Open **Settings → Appearance → Themes → Manage**.
2. Search for **GitHub Soft Dark** and click **Install and use**.
3. Ensure **Base color scheme** is set to **Dark**.

### Using BRAT (Beta / Direct from GitHub)
1. Install the [BRAT](https://github.com/TfTHacker/obsidian42-brat) community plugin.
2. Run **BRAT: Add a beta theme for testing** and enter:  
   `https://github.com/s-varenia/obsidian-theme-github-soft-dark`

### Manual Installation
1. Download `manifest.json` and `theme.css` from the latest [Release](https://github.com/s-varenia/obsidian-theme-github-soft-dark/releases).
2. Place both files into `<Your Vault>/.obsidian/themes/GitHub Soft Dark/`.
3. In Obsidian, go to **Settings → Appearance**:
   - Set **Base color scheme** to **Dark**.
   - Select **GitHub Soft Dark** under **Themes**.

### Quick Testing
Drop [`demo.md`](./demo.md) into your Obsidian vault to preview headings, callouts, code blocks, tables, tasks, links, and properties right away.

## Customization (Style Settings)

If you have the community **Style Settings** plugin installed, you can customize:
- **Classic Dark Dimmed Palette** (`#22272e` / `#1c2128` / `#adbac7`)
- **Hide Active Tab Accent Bar**
- **Hide Heading Bottom Borders**
- **Colorful Headings**
- **Use Default Obsidian Callouts**
- **Hide Code Block Borders**

## License

MIT — see [LICENSE](./LICENSE).
