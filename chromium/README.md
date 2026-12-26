# Adwaita themes for Chromium and Brave

[← Back to the collection](../README.md)

Chrome/Chromium/Brave themes are **palettes, not CSS skins**: `manifest.json`
declares colors for the window frame, toolbar, omnibox, tabs and New Tab Page
(plus optional images). There is no `userChrome.css` in Chromium/Brave, so widget
shape, spacing and browser-internal pages cannot be restyled by a theme.

## Install

1. `chrome://extensions` (`brave://extensions` in Brave) → enable **Developer mode**.
2. **Load unpacked** → select `chromium/adwaita-dark` (dark) or
   `chromium/adwaita-light` (light).
3. `chrome://settings/appearance` (`brave://settings/appearance` in Brave):
   - **Theme** → `GTK` so the window frame and dialogs use your system GTK theme
     (`adw-gtk3-dark` / `adw-gtk3` recommended; otherwise `Classic` keeps the
     theme's frame colors).
   - **Mode** → `Dark` for the dark variant, `Light` for the light variant.
   - **Brave Colors** / the browser's own color controls → `Custom color` close
     to `#222226` (dark) or `#fafafb` (light) if you want the Button/UI accents
     to match; the browser's own color setting takes precedence over the
     extension for some UI elements.
4. Install `Adwaita Sans` (or leave `Cantarell`) as the system UI font.

## Palette

The dark variant shares the `adw-gtk3-dark` surfaces from `clash-verge-rev/` and `zed/`:

| Role | Hex |
| --- | --- |
| Frame / inactive frame / NTP background | `#222226` |
| Sidebar backdrop | `#28282c` |
| Toolbar / header / sidebar | `#2e2e32` |
| Omnibox / view | `#1d1d20` |
| Raised / separator | `#39393d` |
| Primary text | `#ffffff` |
| Muted text / inactive tab | `#9a9996` |
| Button icons | `#deddda` |
| Accent (dark) | `#3584e4` / text `#62a0ea` |

The light variant uses `adw-gtk3` / Adwaita Light surfaces: frame, inactive frame
and NTP `#fafafb`, incognito frame `#f2f2f4`, toolbar/omnibox/header `#ffffff`,
button background `#deddda`, primary text `#333334`, muted text and inactive
tab `#5e5c64`, bookmarks and toolbar icons `#241f31`.

The accent is used for `ntp_link` (dark `#62a0ea`, light `#1c71d8`);
Chromium and Brave control tab highlights and active indicators
themselves, so they may not pick up the extension's accent color everywhere.
