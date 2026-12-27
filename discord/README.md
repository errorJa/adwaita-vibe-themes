# Adwaita theme for Discord (Web / PWA)

[← Back to the collection](../README.md)

A Manifest V3 unpacked extension that injects CSS into the Discord web app,
typically launched as a PWA with `chromium --app=https://discord.com/app`.
Surfaces follow the shared `adw-gtk3-dark` / libadwaita 1.8+ palette, with the
same blue accent as the other themes in this collection.

## Files

| Folder | Accent |
| --- | --- |
| `adwaita-dark/` | Blue `#3584e4` (text `#62a0ea` dark / `#1c71d8` light) |

The folder is a self-contained unpacked extension (`manifest.json` + `adwaita.css`)
with both dark and light palettes.

## Install

1. `chrome://extensions` in the **same Chromium profile** used by the Discord
   PWA (`--app=` without `--user-data-dir` shares the default profile).
2. Enable **Developer mode**.
3. **Load unpacked** → select `discord/adwaita-dark`.
4. Reload the Discord PWA window. Developer mode must stay enabled or Chromium
   will disable unpacked extensions.

Alternatively, pass the folder directly at launch:

```sh
chromium --app=https://discord.com/app \
  --load-extension=/path/to/adwaita-vibe-themes/discord/adwaita-dark
```

Caveat: recent Chromium versions ignore `--load-extension` when Enhanced Safe
Browsing is enabled; use **Load unpacked** in that case. If you use a separate
`--user-data-dir`, install the extension into that profile (check
`chromium --app=chrome://version` for the active profile path).

### Quick check

In Discord DevTools (`Ctrl+Shift+I`) console:

```js
getComputedStyle(document.documentElement).getPropertyValue('--chat-background-default').trim()
```

Expected: `#28282c` for dark mode, `#ffffff` for light mode.

## What it styles

Discord (2025/2026 builds) defines ~648 semantic CSS tokens on `.theme-*`
of `<html>` instead of the old `--background-primary` / `--text-normal` set.
The stylesheet overrides those tokens: frame, channel sidebar, chat view,
popovers, inputs, buttons, switches/checkboxes/radios, mentions, hover/selected states,
borders, text, status colors and scrollbars, plus `Adwaita Sans` typography.

| Discord appearance | Classes on `<html>` |
| --- | --- |
| Ash | `theme-dark` |
| Dark | `theme-dark theme-darker` |
| Midnight | `theme-dark theme-midnight` |
| Light | `theme-light` |

All four are covered; switching Discord to Ash is not required. Discord re-declares
these tokens on nested `.theme-dark` containers (for example the channel sidebar),
so the overrides also target `.theme-*` elements, including the
`--background-gradient-low/high` tokens used by sidebar backgrounds,
`--background-gradient-chat` used by chat, Active Now and the member list, and
`--background-gradient-lower` used by chat/server headers. Dark surfaces
use the canonical libadwaita 1.8+ palette, only re-assigned to follow Discord
Dark's hierarchy (channel sidebar darker than chat): `#1d1d20` frame/titlebar and
channel sidebar, `#28282c` chat view (message input `#2e2e32`), `#2e2e32` cards and dialogs, `#36363a`
hover, `#39393d` raised/selected, `#454545` outline; light uses
`#ffffff` frame/header/view, `#ebebed` sidebar and `#f2f2f4` sidebar backdrop.
`html.theme-*` selectors and `!important` are needed because `adwaita.css` is
injected via `content_scripts` with `run_at: document_start`, before Discord's
stylesheets.

## Caveats

- The native window frame, titlebar and rounded corners are drawn by
  Chromium / the window manager, not by the page; CSS cannot restyle them.
- A few rules target hashed classes (`bar_3zSH5d`, `sidebarList_pog62O`,
  `container_*`/`tabBody_*`/`tabBar_*`/`nowPlayingColumn_*`/`chatGradient_*`) to
  remove the dark seam under the titlebar and to keep the main content, Friends
  header and Active Now cards lighter than the sidebar; those hashes may change
  on Discord updates, while the token-based palette remains stable.
- Content scripts run in an isolated world: this is a pure CSS theme, not a
  client mod (no access to Discord's internal JS modules).
