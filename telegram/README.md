# Adwaita theme for Telegram Desktop

[← Back to the collection](../README.md)

`.tdesktop-theme` palettes for **Telegram Desktop**, based on the official
`night-custom-base` (dark) and `day-custom-base` (light) palettes (all color
constants) with `adw-gtk3` / libadwaita surfaces.

## Files

| File | Scheme | Accent | Text accent | On-accent text |
| --- | --- | --- | --- | --- |
| `adwaita-dark.tdesktop-theme` | Dark | `#3584e4` | `#62a0ea` | `#ffffff` |
| `adwaita-light.tdesktop-theme` | Light | `#3584e4` | `#1c71d8` | `#ffffff` |

## Install

1. **Settings → Chat Settings → Choose from file** and select a
   `.tdesktop-theme` file, **or** open/double-click the file to import it into
   Telegram Desktop.
2. Restart Telegram Desktop if needed — the palette is reloaded on each launch.

Only one palette can be active at a time; pick the dark or light file.

## Details

- Plain palette only: no wallpaper image is bundled, so the chat background
  falls back to `windowBg` (`#222226` dark / `#fafafb` light).
- Key colors: `windowBg: #222226`, `windowBgOver: #36363a`,
  `windowBgRipple: #424246`, `windowFg: #ffffff`,
  `windowSubTextFg: #9a9996`, `windowBgActive` = accent.
- Surfaces follow libadwaita 1.8: `dialogsBg` (chat list / sidebar) `#222226`,
  `topBarBg` `#222226`, `sideBarBg` (filter rail) `#1d1d20`, `boxSearchBg`
  `#222226`, hover `#36363a` and ripple `#424246` (lighter `#4b4b50` /
  `#55555a` steps for buttons and menus). `windowBg`, `boxBg`, `contactsBg`,
  `menuBg`, `mainMenuBg` and `boxDividerBg` all share `#222226`: Telegram
  paints the Settings layer with `boxBg` but its rows and popup-menu items
  with `windowBg`, so keeping them equal gives one uniform background across
  settings, boxes, popups and the main menu.
- The light file follows Adwaita Light: `windowBg: #fafafb`, `dialogsBg` (chat list)
  `#ebebed`, `topBarBg`/`historyComposeAreaBg` `#ffffff`, `sideBarBg` `#f2f2f4`,
  `msgInBg` `#ffffff`, `msgOutBg` `#dceaff`,
  `boxBg`/`contactsBg`/`menuBg` `#fafafb`/`#ffffff`; text `#333334` with muted
  `#5e5c64`; hover `#ebebed` and ripple `#deddda`.
- Telegram Desktop does not support CSS theming; the palette file is the
  entire customization surface.
