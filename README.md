<p align="center"><img src=".github/header.svg" alt="blood-settings: ams-term's settings.toml and its 21 themes, as data" width="100%"></p>

# blood-settings

[![BloodPkg](https://bloodpkg.org/badge/msalexms/blood-settings.svg)](https://bloodpkg.org/pkg/msalexms/blood-settings/)

[![CI](https://github.com/msalexms/blood-settings/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-settings/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-settings?color=d3202f)](https://github.com/msalexms/blood-settings/releases) ![Blood 0.0.23](https://img.shields.io/badge/Blood-0.0.23-d3202f) ![Platforms: Windows and Linux](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)

**Reads [ams-term](https://github.com/msalexms/ams-term)'s `settings.toml` and lists its 21 themes as data, in Blood.**

With it another terminal can look and behave the same: the same defaults, the same handling of bad values and the same colours. All functions are pure: no file access, you pass the text.

## Features

- `parse` never fails: a bad value costs only its own key
- The same defaults as the app, and its upgrades of older files
- 21 themes with background, foreground, accent and 16 ANSI colours
- xterm 256-colour lookup, faint colours and readable ink on the accent
- Editor rules per file name, key bindings and SFTP bookmarks

## Install

In your `package.blood`:

```blood
deps: [
    Dep { name: "settings", source: .Git { url: "https://github.com/msalexms/blood-settings", tag: "v0.6.3" } }
]
```

Then run `blood pkg lock`. Requires Blood 0.0.23. With Blood 0.0.19, use [`v0.6.2`](https://github.com/msalexms/blood-settings/tree/v0.6.2). Blood is pre-alpha, so expect this library to change with it.

## Quick start

```blood
let s = settings.parse(text)
let t = settings.theme(s.theme)

let background = t.bg_terminal.hex()   // "#070707" for Mono Ice
let red = t.ansi[1]                    // Rgb { r, g, b }
let orange = t.indexed(208u8)          // xterm 256-colour palette
```

## Guide

### Themes

A theme's `bg_terminal` is the background, `term_fg` the foreground, `accent` the accent and `ansi` the 16 colours. It also carries the cursor, selection (with straight alpha) and window colours.

### Reading rules

- Text that is not TOML gives the defaults. A byte order mark is accepted.
- Unknown keys are ignored. An unusable value keeps its default and costs nothing else.
- In `editor_rules`, `keybindings` and `sftp_bookmarks` only the bad entry is dropped.
- `icon_pack`, `dock_mode` and `backdrop_style` come as written, also when the app would not know them.
- `sessions_right`, `files_left` and `files_outer` come from `layout`, or from `sidebar_side` and `sftp_side` in older files.
- Numbers such as `font_size` and `dim_strength` are returned as written; the app limits some of them when you change them (font size 9 to 32, dim strength 0.05 to 0.6).
- When the file states an old `appearance_version`, the app's upgrades to `theme` and `font_family` are applied. A file without that key is read as written (ams-term itself would upgrade it).

## API

| API | What it does |
| --- | --- |
| `parse`, `defaults` | `Settings` from the file's text, or the app's defaults |
| `Settings.editor_rule_for`, `default_editor_rules` | Tab width, wrapping and so on for a file name |
| `theme`, `theme_names` | A `Theme`; every `ThemeName` in the app's order |
| `ThemeName.key`, `.label`, `.from_key` | Name in the file (older aliases accepted) and name on screen |
| `Theme.indexed`, `Theme.on_accent`, `Rgb.dim`, `Rgb.hex`, `rgb` | The terminal's colour rules |
| `CursorStyle.key`, `.from_key` | `bar`, `block`, `underline` |
| `Backdrop`, `Glow` | The user's own backdrop, in `custom_backdrop` |

## Platforms

Windows and Linux. The library asks for no capabilities; its only dependency is Blood's `toml` package.

## Limits

These are not read:

- Sidebar width, toolbar style, and the interface, panel, terminal and dock opacities
- Saved tabs and workspace, editor positions, first-run and "What's new" state
- `agent_token`

ams-term has no padding or line height setting.

## Development

```sh
blood pkg fetch
blood test
```

## Related

- [blood-backup](https://github.com/msalexms/blood-backup): daily backups of `settings.toml`, with the token blanked
- [blood-sessions](https://github.com/msalexms/blood-sessions): saved SSH sessions
- [blood-snippets](https://github.com/msalexms/blood-snippets): command templates and their TOML store

## Licence

MIT, see [LICENSE](LICENSE).
