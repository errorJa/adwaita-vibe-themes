# Adwaita themes for VS Code

VS Code color theme JSON (`colors`, `tokenColors`, `semanticTokenColors`), ported
from the Adwaita themes for Zed. Covers workbench UI, editor, terminal ANSI
colors, git/diff decorations, bracket-pair rainbow, inlay hints and syntax
highlighting.

Each Zed file defines two appearances (dark and light), so this folder has four
standalone themes with distinct names in the theme picker.

## Files

| File | Theme name | Accent background | Text accent (dark / light) | Syntax palette |
| --- | --- | --- | --- | --- |
| `adwaita-dark.json` | Adwaita Dark | `#3584e4` | `#62a0ea` / `#1c71d8` | Adwaita semantic colors |
| `adwaita-light.json` | Adwaita Light | `#3584e4` | `#62a0ea` / `#1c71d8` | Adwaita semantic colors |
| `adwaita-dark-jbs.json` | Adwaita Dark (JBS) | `#3584e4` | `#62a0ea` / `#1c71d8` | `-jbs` warm multi-hue palette |
| `adwaita-light-jbs.json` | Adwaita Light (JBS) | `#3584e4` | `#62a0ea` / `#1c71d8` | `-jbs` warm multi-hue palette |

## Install

This folder is an unpacked VS Code color theme extension: `package.json`
contributes all four themes via `contributes.themes`.

1. Copy or symlink the `vscode/` folder into your extensions directory so that
   `package.json` lands at `<extensions-dir>/adwaita-vibe-themes/package.json`:

   - Linux (VS Code): `~/.vscode/extensions/`
   - Linux (Code - OSS / VSCodium): `~/.vscode-oss/extensions/`
   - macOS: `~/.vscode/extensions/`
   - Windows: `%USERPROFILE%\.vscode\extensions\`

   Alternatively, package it with `npx @vscode/vsce package --allow-missing-repository`
   and install the resulting `.vsix` with
   `code --install-extension adwaita-vibe-themes-1.0.0.vsix`.
2. Reload VS Code, then run **Preferences: Color Theme** (`Ctrl+K Ctrl+T` /
   `Cmd+K Cmd+T`) and pick the desired theme name from the table above.

Copying the JSON files into `User/themes/` does not work — VS Code only loads
color themes contributed by extensions. Unlike Zed (where both files share
the theme names `Adwaita Dark` / `Adwaita Light`), every VS Code variant has a
unique name so all four can be installed at once.

## Details

- Surfaces match Zed with one VS Code-specific tweak: the activity bar shares
  the side bar / panel background (`#2e2e32` dark, `#ebebed` light) so the
  extensions strip blends with the Explorer/Extensions view. Dark uses
  `#1d1d20` editor, `#28282c` tab bar, `#222226` inactive title bar, `#2e2e32`
  side bar / panel / title bar / activity bar, `#36363a` menus and widgets,
  `#ffffff` foreground, `#9a9996` muted text. Light uses `#ffffff` editor /
  title bar / active tab, `#fafafb` window / inactive title bar, `#ebebed`
  side bar / activity bar, `#333334` foreground.
- Light accents use `#3584e4` background with `#1c71d8` text accent; `-jbs`
  variants keep the same chrome.
- Translucent highlights keep `#RRGGBBAA` alpha values from the Zed themes
  (selection, line highlight, find matches, diff and word highlights).
- Terminal ANSI colors are copied verbatim from the Zed palettes.
- `tokenColors` maps TextMate scopes and `semanticTokenColors` maps VS Code
  semantic token types onto the Zed syntax palettes, including `fontStyle`
  (italic/bold) from the `-jbs` variants. Semantic `comment.documentation`
  maps to Zed's `comment.doc`.

## Caveats

- Zed uses Tree-sitter syntax nodes while VS Code uses TextMate grammars and
  semantic tokens; scopes are mapped by role, so individual language tokens may
  differ slightly from Zed.
- The extension has no activation code; it only contributes the four JSON
  color themes. Adding the `-color-theme.json` suffix to a theme file enables
  VS Code's JSON schema hovers and color pickers when editing it.
- If the extension was previously uninstalled, VS Code remembers it in
  `~/.vscode/extensions/.obsolete` and keeps hiding the folder; remove that
  entry and restart VS Code to see the themes again.
