# Adwaita theme for Luciole

[← Back to the collection](../README.md)

A TOML color palette for **Luciole** (Noctalia's native Wayland file manager),
using libadwaita-style color roles and the default Adwaita blue accent. The file
covers both dark and light schemes.

## Files

| File | Accent (dark / light) | Accent text (dark / light) | On-accent text |
| --- | --- | --- | --- |
| `adwaita.toml` | Blue `#3584e4` / `#3584e4` | `#62a0ea` / `#1c71d8` | `#ffffff` |

## Install

1. Back up your current palette if you customized it:

   ```sh
   cp ~/.config/luciole/colors.toml ~/.config/luciole/colors.toml.bak
   ```

2. Copy the theme to Luciole's palette file:

   ```sh
   cp luciole/adwaita.toml ~/.config/luciole/colors.toml
   ```

3. Luciole watches `~/.config/luciole/colors.toml` and reloads the palette
   live, so no restart is needed. If the UI does not repaint, restart Luciole.


## Color scheme behavior

The file defines three tables:

| Table | Used when |
| --- | --- |
| `[colors]` | Color Scheme is **Automatic** (follows Noctalia's theme mode) |
| `[dark]` | Color Scheme is **Dark** |
| `[light]` | Color Scheme is **Light** |

Set **Settings → Appearance → Color Scheme** to **Dark** to get the exact
dark palette below, or leave it on **Automatic** to follow the system theme.
`[colors]` is required: if `[colors]` is missing from `colors.toml`, Luciole
logs a warning and ignores the file.

## Dark palette

| Role | Hex | Used for |
| --- | --- | --- |
| `surface` | `#1d1d20` | file list / view background |
| `surface_container_low` | `#222226` | window background |
| `surface_container` | `#2e2e32` | sidebar |
| `surface_container_high` | `#36363a` | path bar / header, dialogs, popovers, hover |
| `surface_container_highest` | `#39393d` | selection / active item, raised surfaces |
| `outline_variant` | `#454545` | borders / separators |
| `on_surface` | `#ffffff` | primary text |
| `on_surface_variant` | `#9a9996` | secondary text |
| `error` | `#ff7b63` | error text; `error_container` `#c01c28` for destructive actions |

These map exactly to libadwaita 1.8's `view_bg_color`, `window_bg_color`,
`sidebar_bg_color`, `dialog_bg_color` and `thumbnail_bg_color`, matching the
shared dark palette used by the other apps in this collection.

The `[light]` tables follow Adwaita Light (`#ffffff` view, `#fafafb` window,
`#ebebed` sidebar, `#f3f3f5` secondary sidebar, `#deddda` selection,
`#333334` text, `#c0bfbc` borders). The accent background is `#3584e4`, with
`#1c71d8` for accent text.

## Caveats

- Palette-only: Luciole renders its UI directly with OpenGL ES, so these files
  cannot change widget shapes, corner roundness, icon themes or fonts. Use
  Luciole's Settings for those.
- Colors must be hex strings (`"#rrggbb"`); invalid values produce a warning
  in `~/.cache/luciole/luciole.log*` instead of applying.
- `luciole config validate` checks `settings.toml`, not `colors.toml`.
- App updates may add or rename color roles; re-copy or adjust the file if
  some element stops matching.
