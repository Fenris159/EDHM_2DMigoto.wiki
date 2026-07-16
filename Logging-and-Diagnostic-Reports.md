# Logging and Diagnostic Reports

EDHM_2DMigoto can write diagnostic logs for startup problems, configuration errors, shader replacement failures, crashes, hangs, and input/keybinding troubleshooting.

Logging is configured in the `[Logging]` section of `d3dx.ini`. The log file is written beside `d3d11.dll` and `d3dx.ini` in the Elite Dangerous Odyssey product folder:

```text
d3d11_log.txt
```

When a previous log is rotated, it is renamed to:

```text
d3d11_log.txt.prev
```

Crash dumps, when generated, are written as `.dmp` files in the same runtime area.

## Normal Play Defaults

The normal EDHM_2DMigoto profile records useful startup, reload, warning, and error information without enabling high-volume Direct3D tracing:

```ini
[Logging]
enabled = 1
calls = 0
input = 0
debug = 0
max_size_mb = 32
unbuffered = 0
force_cpu_affinity = 0
debug_locks = 0
crash = 0
show_warnings = 1
```

This keeps logs small enough for routine support while avoiding the per-frame output that can hurt performance or create very large files.

With these settings, the log can include:

- EDHM_2DMigoto DLL version
- DLL startup and initialization details
- Loaded configuration files
- Current logging settings
- INI parsing problems
- Shader replacement or assembly errors
- Configuration reloads
- Important warnings and runtime errors

## Wine and Proton compatibility report

Every initialized D3D11 chain writes a host compatibility report to the normal
log. Under Wine/Proton it confirms:

- Detected Wine or Proton version label
- `wine_compat` value and whether the profile was applied
- Effective `load_library_redirect` and `check_foreground_window`
- Initialization delay value
- Whether legacy `proxy_d3d11` is configured
- Process `WINEDLLOVERRIDES`, when available
- Best-effort Flatpak environment detection
- Warnings for `PROTON_USE_WINED3D` and `PROTON_NO_D3D11`
- Loaded EDHM DLL path and game executable path

The expected automatic Linux values are:

```text
wine_compat profile applied: yes
load_library_redirect = 0
check_foreground_window = 0
```

If the log exists but the HUD remains orange, search for an inaccessible
`ShaderFixes` directory or unavailable recursive include path. This commonly
identifies a Flatpak symlink target that Steam cannot read.

If no EDHM log is created, first confirm logging is enabled and the product
folder is writable. Otherwise Wine probably did not load the local
`d3d11.dll`; verify the file location and `WINEDLLOVERRIDES`.

See [Linux, Wine & Proton](Linux-Wine-and-Proton#confirm-that-the-dll-loaded).

## Logging Options

| Key | Normal | Use |
|-----|--------|-----|
| `enabled` | `1` | Opens `d3d11_log.txt` for startup, reload, warning, and error information. |
| `calls` | `0` | Legacy full API-style logging marker. Leave off for normal play. |
| `input` | `0` | Logs recognized 3Dmigoto key/input actions when enabled. |
| `debug` | `0` | Enables very verbose shader, resource, frame-analysis, and context logging. Use only briefly. |
| `max_size_mb` | `32` | Rotates an existing log at startup when it is at least this size. |
| `unbuffered` | `0` | Uses normal buffered file writes for live play. Set to `1` for crash capture when final log lines matter. |
| `force_cpu_affinity` | `0` | Forces single-CPU scheduling for specialized threading diagnostics. |
| `debug_locks` | `0` | Enables lock/deadlock diagnostics. Use only for hang investigations. |
| `crash` | `0` | Enables the custom crash handler and minidump generation for real unhandled faults. |
| `show_warnings` | `1` | Shows INI parser warnings visibly and with an alert sound. |

### `enabled`

`enabled = 1` creates the normal diagnostic log. Unlike older 3Dmigoto behavior, EDHM_2DMigoto does not require `calls = 1` just to open a useful log.

### `calls`

`calls = 1` marks the session as a more detailed API-call logging session and ensures the log is opened. It does not replace `debug`; most high-volume output is controlled by `debug`.

Leave `calls = 0` unless a developer specifically asks for it.

### `debug`

`debug = 1` is the common cause of enormous logs. It may include shader creation, texture override matches, resource descriptions, frame-analysis context, and other high-volume rendering diagnostics.

Use it only for a short controlled reproduction:

1. Close Elite Dangerous.
2. Set `debug = 1`.
3. Start the game.
4. Reproduce the problem quickly.
5. Close the game.
6. Restore `debug = 0`.
7. Collect `d3d11_log.txt`.

### `input`

Use `input = 1` when a shortcut or hunting key is not responding. It can help diagnose:

- Reload shortcuts
- Hunting-mode shortcuts
- Frame-analysis shortcuts
- EDHM key bindings
- Conflicting key combinations

Restore `input = 0` after the test.

### `max_size_mb`

`max_size_mb` is checked when the log is opened at startup. It does not cap the size of a log that is actively growing during the same game session.

Only one `.prev` log is retained. A newly rotated log replaces the older `.prev` file. Rotation is best-effort; if another process holds the log open, Windows may prevent the rename.

### `unbuffered`

For normal play, `unbuffered = 0` is preferred.

For crash reproduction, set `unbuffered = 1` so recent log lines are flushed immediately. This can add I/O overhead, especially with `debug = 1`, so do not leave it enabled for normal sessions unless you need that extra crash evidence.

### `crash`

`crash = 1` enables the 3Dmigoto crash handler. For real unhandled faults it can produce:

- SOS audio tones
- Crash details in `d3d11_log.txt`
- A `.dmp` minidump file

Do not normally combine `crash = 1` with a Debug build of the DLL. Visual Studio Debug builds can enable the Direct3D debug layer and raise non-fatal debug exceptions. EDHM_2DMigoto filters known non-fatal exception codes, including Direct3D debug exception `0x87A`, but Debug builds remain much slower and can behave differently from Release builds.

### `debug_locks`

`debug_locks = 1` enables lock/deadlock diagnostics. This is for hangs or suspected threading problems, not ordinary visual bugs.

For a hard hang that does not generate an EDHM crash dump, use Windows Task Manager, Process Explorer, Windows Error Reporting, or ProcDump to create a dump of `EliteDangerous64.exe` while the process is still hung.

### `force_cpu_affinity`

`force_cpu_affinity = 1` restricts execution to one CPU as a specialized debugging aid for timing and synchronization issues. It can significantly change performance and timing. Do not enable it for normal play.

## Diagnostic Presets

### Normal Error Reporting

Use for startup failures, configuration errors, theme problems, and general support:

```ini
[Logging]
enabled = 1
calls = 0
input = 0
debug = 0
max_size_mb = 32
unbuffered = 0
force_cpu_affinity = 0
debug_locks = 0
crash = 0
show_warnings = 1
```

Collect:

```text
d3d11_log.txt
```

### Shortcut or Input Problem

Use when a 3Dmigoto shortcut is not responding:

```ini
[Logging]
enabled = 1
calls = 0
input = 1
debug = 0
max_size_mb = 32
unbuffered = 0
debug_locks = 0
crash = 0
show_warnings = 1
```

Reproduce the key press, close the game, collect the log, then restore `input = 0`.

### Detailed Shader or Rendering Investigation

Use only for a short test:

```ini
[Logging]
enabled = 1
calls = 0
input = 0
debug = 1
max_size_mb = 32
unbuffered = 0
debug_locks = 0
crash = 0
show_warnings = 1
```

Reproduce the visual problem quickly, close the game, then restore:

```ini
debug = 0
```

Collect:

```text
d3d11_log.txt
```

### Crash Investigation

Use for repeatable crashes:

```ini
[Logging]
enabled = 1
calls = 0
input = 0
debug = 0
max_size_mb = 32
unbuffered = 1
debug_locks = 0
crash = 1
show_warnings = 1
```

Collect:

```text
d3d11_log.txt
d3d11_log.txt.prev
*.dmp
```

Restore `crash = 0` and `unbuffered = 0` after testing.

### Hang or Suspected Deadlock

Use when Elite hangs instead of crashing:

```ini
[Logging]
enabled = 1
calls = 0
input = 0
debug = 0
max_size_mb = 32
unbuffered = 1
debug_locks = 1
crash = 1
show_warnings = 1
```

If the process remains hung, create a Windows dump of `EliteDangerous64.exe` externally before killing the process. Then collect the log and dump.

Restore:

```ini
unbuffered = 0
debug_locks = 0
crash = 0
```

## What to Include in an Error Report

When reporting an EDHM_2DMigoto issue, include:

1. A clear description of the problem.
2. Steps required to reproduce it.
3. Whether it happens with EDHM disabled.
4. EDHM_2DMigoto version or release tag.
5. Whether the DLL is Release or Debug.
6. Relevant `[Logging]` settings.
7. `d3d11_log.txt`.
8. `d3d11_log.txt.prev`, when present.
9. Any generated `.dmp` file for a crash or hang.
10. Screenshots or video when the problem is visual.
11. Shader hash or shader-fix filename when known.
12. Whether the problem began after an Elite Dangerous update.
13. On Linux, the host compatibility report and whether Steam is native or
    Flatpak.
14. For Proton startup failures, a short `PROTON_LOG=1` capture when requested.

Before uploading logs, review them for local file paths or account-related information you may not want to share publicly.

Compress large logs and dump files into a ZIP archive before attaching them to an issue.

## Settings to Avoid During Normal Play

Do not leave these enabled without a specific diagnostic reason:

```ini
calls = 1
debug = 1
debug_locks = 1
crash = 1
force_cpu_affinity = 1
```

For everyday use, keep:

```ini
enabled = 1
calls = 0
debug = 0
crash = 0
```

## Related

- [Troubleshooting](Troubleshooting)
- [Configuration Reference](Configuration-Reference)
- [Linux, Wine & Proton](Linux-Wine-and-Proton)
- [Frame Analysis](Frame-Analysis)
- [Advanced Hunting & Export](Advanced-Hunting-and-Export)
