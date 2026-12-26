# Adwaita Vibe Themes

A collection of Adwaita / libadwaita-inspired themes for desktop apps on Linux.
All variants share the same libadwaita 1.8+ light/dark surfaces and use the
default Adwaita blue accent:

| Accent background | Text accent (dark / light) | On-accent |
| --- | --- | --- |
| `#3584e4` | `#62a0ea` / `#1c71d8` | `#ffffff` |

## Themes

| App | Folder | Format | Files |
| --- | --- | --- | --- |
| Chromium / Brave | [`chromium/`](chromium/README.md) | Chrome/Chromium theme extension (`manifest.json`) | `adwaita-dark`, `adwaita-light` |
| Discord (Web/PWA) | [`discord/`](discord/README.md) | MV3 unpacked CSS-injection extension | `adwaita-dark` (dark and light palettes) |
| Clash Verge Rev | [`clash-verge-rev/`](clash-verge-rev/README.md) | CSS injection | `adwaita-dark.css` (dark and light palettes) |
| Luciole | [`luciole/`](luciole/README.md) | TOML color palette (`colors.toml`) | `adwaita.toml` |
| Telegram Desktop | [`telegram/`](telegram/README.md) | `.tdesktop-theme` palette | `adwaita-dark`, `adwaita-light` |
| Zed | [`zed/`](zed/README.md) | Zed theme JSON (`v0.2.0`) | `adwaita`, plus the `-jbs` syntax variant |
| VS Code | [`vscode/`](vscode/README.md) | Color theme extension (`package.json` + JSON) | 4 themes: dark/light × regular/`-jbs` |

## Shared dark palette

| Role | Hex |
| --- | --- |
| Window / frame background | `#222226` |
| View / editor background | `#1d1d20` |
| Header / sidebar | `#2e2e32` |
| Sidebar backdrop / inactive frame | `#28282c` |
| Dialog / popover / hover | `#36363a` |
| Dialog card / hovered dialog card | `#424246` / `#4b4b50` |
| Raised / thumbnail | `#39393d` |
| Primary text | `#ffffff` |
| Muted text | `#9a9996` |
| Secondary text | `#deddda` |
| Borders | `#39393d` / `#454545` |

Light-scheme surfaces follow GNOME Adwaita: `#fafafb` window, `#ffffff`
view/header, `#ebebed` sidebar, `#f2f2f4` sidebar backdrop, `#fafafb` dialog,
`#ffffff` popover, `#deddda` raised/selection, with `#333334` text and a
`#3584e4` accent background (`#1c71d8` text accent).

## Foundation

For a cohesive desktop, pair these themes with:

- GTK theme: `adw-gtk3` / `adw-gtk3-dark`
- Font: `Adwaita Sans` (fallback `Cantarell`)

## How deep each theme goes

Customization depends on what the app allows, not on this collection:

- **Telegram Desktop** — full palette of internal color constants (no custom CSS).
- **Clash Verge Rev** — arbitrary CSS injection into its WebView UI.
- **Luciole** — native TOML color palette (`~/.config/luciole/colors.toml`)
  with `[colors]` (Automatic), `[dark]` and `[light]` tables; widget shape,
  corner roundness, icons and fonts are controlled separately in Settings.
- **Zed** — native JSON theme covering UI, terminal, syntax and collab cursors.
- **VS Code** — unpacked color theme extension (`package.json` contributing 4
  JSON themes) covering workbench UI, editor, terminal ANSI, git/diff
  decorations, TextMate and semantic syntax tokens; ported from Zed.
- **Chromium / Brave** — palette-only theme extension (frame, toolbar, omnibox, tabs, NTP);
  Chromium/Brave have no `userChrome.css`, so UI shape and browser-internal pages
  cannot be restyled.
- **Discord (Web/PWA)** — MV3 content-script CSS overriding Discord's semantic
  design tokens (`--app-frame-background`, `--chat-background-default`, etc.)
  for `chromium --app=`; the native window frame stays managed by Chromium/WM.

Each folder has its own README with installation steps and caveats. App updates may
change internal IDs or CSS classes and require re-applying or adjusting a theme.

## License

Distributed under the [MIT License](LICENSE).
