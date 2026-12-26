# Adwaita themes for Zed

[← Back to the collection](../README.md)

Zed theme JSON (`https://zed.dev/schema/themes/v0.2.0.json`) covering UI
surfaces, title bar, tabs, panels, scrollbars, terminal ANSI colors, syntax
highlighting, version control indicators and collab cursor colors.

Every file defines two themes: **Adwaita Dark** and **Adwaita Light**.

## Files

| File | Accent background | Text accent (dark / light) | Syntax palette |
| --- | --- | --- | --- |
| `adwaita.json` | Blue `#3584e4` | `#62a0ea` / `#1c71d8` | Adwaita semantic colors (blue, orange, purple, cyan) |
| `adwaita-jbs.json` | Blue `#3584e4` | `#62a0ea` / `#1c71d8` | `-jbs` warm multi-hue palette (`#D5B778`, `#CF8E6D`, `#C77DBB`, ...) |

`-jbs` variants keep the same Adwaita chrome and accent as the corresponding
regular file, but replace the syntax highlighting with a softer multi-hue
(JetBrains-style) set. Both files expose the same full set of syntax keys;
the `-jbs` files also carry the italic/bold weights from the JetBrains palette.

## Install

1. Copy the chosen `.json` file into `~/.config/zed/themes/` (create the
   directory if it does not exist).
2. In Zed, run **Select Theme** from the command palette (`Ctrl+Shift+P` /
   `Cmd+Shift+P`) and choose **Adwaita Dark** or **Adwaita Light**.
3. To switch between the regular and `-jbs` syntax palettes, keep only the
   desired file in `~/.config/zed/themes/` (the theme names are the same in both
   files), or rename the file and theme names.

## Details

- Dark surfaces: `#222226` background, `#2e2e32` surface / title bar / sidebar,
  `#28282c` sidebar backdrop / tab bar, `#36363a` elevated surface,
  `#1d1d20` active tab, `#454545` borders, `#ffffff` foreground,
  `#9a9996` muted text.
- Light surfaces: `#fafafb` background, `#ebebed` sidebar,
  `#ffffff` elevated surface / title bar / active tab, `#c0bfbc` borders,
  `#333334` foreground, `#3584e4` accent background, `#1c71d8` text accent.
