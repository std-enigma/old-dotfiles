# Noctalia config

Noctalia merges every `*.toml` in the config folder, so the split is native —
no build step. `config.toml` is the entry point and only carries the `[include]`
list; all settings live under `config.d/`.

```
config.toml                    entry point: include list only
config.d/
  shell/
    shell.toml                 [accessibility] [shell] screenshot privacy animation shadow panel
    launcher.toml              [shell.launcher] providers mpris window_switcher
  appearance/
    wallpaper.toml             [wallpaper] default automation
    theme.toml                 [theme] templates backdrop
  desktop/
    bar.toml                   [bar.main] dead zone per-monitor per-widget overrides
    dock.toml                  [dock] per-monitor overrides
    widgets.toml               [desktop_widgets] snap grid pinned widgets
  panels/
    notifications.toml         [notification] per-app filters
    osd.toml                   [osd] which events show a popup
    control-center.toml        [control_center] calendar media shortcuts
    lockscreen.toml            [lockscreen] lock-screen widgets
  services/
    weather.toml               [weather]
    location.toml              [location]  shared by weather, night light, theme auto
    calendar.toml              [calendar] reminders
    audio.toml                 [audio]
    bluetooth.toml             [bluetooth]
    brightness.toml            [brightness] per-monitor backends
    nightlight.toml            [nightlight]
  system/
    monitor.toml               [system.monitor]
    idle.toml                  [idle] behavior timeouts
    keybinds.toml              [keybinds]
    hooks.toml                 [hooks] lifecycle commands
```

## Finding a setting

One file per top-level table: `[bluetooth]` is in `config.d/services/bluetooth.toml`,
`[osd.kinds]` in `config.d/panels/osd.toml`. The only split table is `[shell.*]`,
where the launcher subtree gets its own file. Each fragment's opening comment
lists the tables it owns.

## Editing

Write the fragment, then validate:

```sh
$EDITOR config.d/services/audio.toml
noctalia config validate
```

No reload step is needed — Noctalia re-reads the folder. Validate is only there
to catch typos early: if a fragment is malformed, the error names the file and
line, and the rest of your config still loads.

## Adding a file

A new `*.toml` inside any existing `config.d/<area>/` folder is picked up with
no edit to `config.toml` (directory includes are sorted, non-recursive).

- `config.d/` itself is not loaded as a folder of settings — only the six area
  subfolders are listed. New areas need a line in `config.toml`.
- A loose file placed directly in `config.d/` is loaded last, so it overrides
  everything above it. Use that for one-off tweaks.
- Later files win when two fragments set the same key; within a folder that
  means alphabetical order.

## Why a setting may not apply

Precedence is: built-in defaults → `/etc/xdg/noctalia/` → this folder →
`~/.local/state/noctalia/settings.toml`. The Settings GUI writes that last file,
so a value changed in the UI beats the same key here. If an edit looks ignored,
check for the key in `~/.local/state/noctalia/settings.toml`.

`[include]` and `autoload` have no effect inside `settings.toml`.
