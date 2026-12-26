# Adwaita theme for Clash Verge Rev

[← Back to the collection](../README.md)

CSS injection theme for **Clash Verge Rev v2.6.x** (Tauri / MUI-based UI).
Surfaces follow `adw-gtk3-dark` / libadwaita 1.8+ with the default Adwaita
blue accent (`#3584e4`).

## Files

| File | Accent |
| --- | --- |
| `adwaita-dark.css` | Blue `#3584e4` (text `#62a0ea` dark / `#1c71d8` light) |

## Install

1. In Clash Verge Rev, open the custom CSS / custom theme editor
   (Settings → Appearance / Theme; the app injects the CSS into its WebView).
2. Copy the contents of `adwaita-dark.css` into the editor and save.
3. Reload the app (or restart it) if the style does not apply immediately.

## What it styles

The stylesheet defines `--adw-*` variables and overrides MUI components:
titlebar, navigation/sidebar, buttons, dialogs, menus, tooltips, inputs,
switches, tabs, chips, tables, scrollbars, alerts, and the rule editor.
`!important` is used throughout because Clash Verge Rev sets some colors inline
and generates Emotion/MUI classes at runtime.

## Dark and light modes

Dark is the default palette. The light palette is selected automatically
from the runtime `--background-color` set inline on `<html>` when the app's
theme mode changes (`#ECECEC` for light). That is why the light override
keys off `[style*="--background-color: #ECECEC"]` rather than
`prefers-color-scheme`: WebKitGTK derives the media query from the GTK theme
name, so `adw-gtk3-dark` would otherwise force dark colors in light mode.
Surfaces follow libadwaita 1.8: dark `#222226` window, `#1d1d20` view,
`#2e2e32` header/sidebar, `#28282c` sidebar backdrop, `#36363a` dialog; light
`#fafafb` window, `#ffffff` view/header, `#ebebed` sidebar, `#f2f2f4` backdrop.

## Caveats

- Tied to Clash Verge Rev v2.6.x internals (MUI classes and DOM attributes);
  an app update may change selectors and require adjusting the CSS.
