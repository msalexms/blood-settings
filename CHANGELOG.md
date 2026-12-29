# Changelog

## 0.6.4

For Blood 0.0.26. It does the same as 0.6.3, which is the one for Blood 0.0.23.

## 0.6.3

For Blood 0.0.23. It does the same as 0.6.2, which is the one for Blood 0.0.19.

## 0.6.2

- A size, scale or gap that can't be (`-5`, `0`, `nan`, `1e300`) keeps its default, and so does any other number that is `nan` or infinite.

## 0.6.1

For Blood 0.0.23. It does the same as 0.6.0, which is the one for Blood 0.0.19.

## 0.6.0

- The settings of ams-term 0.7: `highlight_output`, `command_spacing`, `suggest_commands`, `suggest_with_tab`, `dock_scale`, `top_bar_scale`, `editor_markdown_preview`, `collapsed_session_folders` and `agent_disabled_tools`.
- The six light themes are the new ones, light in the terminal too, and the defaults of the backdrop are those of 0.7.
- `contrast(a, b)`, as WCAG measures it. `Theme.on_accent` uses it. A test checks that text can be read in every theme.

## 0.5.0

- `backdrop_opacity` and `frosted_glass`.

## 0.4.0

- `island_gap`, `dock_pos` and `editor_show_minimap`.

## 0.3.0

- The columns beside the terminal: `sidebar_visible`, `sessions_right`, `files_left` and `files_outer`.

## 0.2.0

- How the window looks: `icon_pack`, `dock_mode`, `backdrop_style`, `custom_backdrop` and the `explorer_` settings.

## 0.1.0

First version: `parse` for ams-term's `settings.toml` and its 21 themes as data.
