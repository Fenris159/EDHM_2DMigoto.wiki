# Configuration Reference

Primary config file: **`d3dx.ini`** next to `d3d11.dll` (and the game).  
EDHM splits most content into included files under **`EDHM-ini/`**.

This page summarizes **2Dmigoto / 3Dmigoto** options relevant to EDHM and this DLL. Full comment dumps also live in:

- This repo: `Dependencies/d3dx.ini` (EDHM-oriented, upstream-shaped template)
- EDHM package: root `d3dx.ini` + `EDHM-ini/*`

Sources: [bo3b/3Dmigoto](https://github.com/bo3b/3Dmigoto), [XXMI-Libs-Package](https://github.com/SpectrumQT/XXMI-Libs-Package), [EDHM](https://github.com/psychicEgg/EDHM).

---

## `[Include]`

Load additional ini files:

```ini
[Include]
include = EDHM-ini/Startup-Profile.ini
include_recursive = EDHM-ini/3rdPartyMods
exclude_recursive = DISABLED*
```

| Key | Meaning |
|-----|---------|
| `include` | Single file relative to DLL / ini path |
| `include_recursive` | Directory tree of `.ini` files |
| `exclude_recursive` | Skip matching names |

**EDHM_2DMigoto:** includes load on first parse by default (`skip_early_includes_load=false`). XXMI-style deferred load remains available if set explicitly.

---

## `[Constants]`

IniParams variables (float components `xN`/`yN`/`zN`/`wN`, globals `$name`, etc.) exposed to shaders via the **IniParams** texture (slot from `ini_params`, EDHM uses **120**).

EDHM stores theme colours and mode switches here (and in included profile inis). Changing values requires **reload_config** (F11 in EDHM) or auto-refresh.

---

## `[Logging]`

| Key | Typical EDHM | Notes |
|-----|--------------|--------|
| `enabled` | `1` | Open normal startup/reload/error log |
| `calls` | `0` | Log API volume |
| `input` | `0` | Key/input diagnostics |
| `debug` | `0` | Verbose debug |
| `max_size_mb` | `32` | Startup log rotation threshold |
| `unbuffered` | `0` | Set to `1` for crash capture |
| `debug_locks` | `0` | Hang/deadlock diagnostics |
| `crash` | `0` | Minidump crash handler |
| `show_warnings` | `1` | Overlay/ini warnings |

Logs often written as `d3d11_log.txt` beside the DLL when logging is enabled.

For presets and report collection guidance, see [Logging & Diagnostic Reports](Logging-and-Diagnostic-Reports).

---

## `[System]`

| Key | EDHM example | Notes |
|-----|--------------|--------|
| `wine_compat` | `-1` | Auto-apply the Linux-safe profile under Wine/Proton; `0` disables, `1` forces |
| `load_library_redirect` | `2` on Windows | Wine auto mode forces `0` so the prefix/system D3D11 can load |
| `check_foreground_window` | `1` on Windows | Wine auto mode forces `0` because focus detection is unreliable |
| `proxy_d3d11` | *(unset)* | Legacy advanced chaining option; not needed for normal EDHM, DXVK, or ReShade-as-`dxgi.dll` |
| `allow_check_interface` | `1` | |
| `allow_create_device` | `1` | |
| `allow_platform_update` | `1` | |
| `auto_refresh_file_to_monitor` | `EDHM-ini/ThemeSettings.json` | **EDHM_2DMigoto:** mtime → reload config |
| `skip_early_includes_load` | *(default false here)* | XXMI deferred includes if `true` |
| `dll_initialization_delay` | ms | Optional boot delay |
| `config_initialization_delay` | seconds | Delayed first ReloadConfig (XXMI) |
| `settings_auto_save_interval` | seconds | Persistent vars → `d3dx_user.ini` |

The same `d3dx.ini` can be used on Windows and Linux. With
`wine_compat = -1`, the runtime changes the two Wine-sensitive settings in
memory and records the effective values in `d3d11_log.txt`. Initialization
delays remain explicit troubleshooting options; the Wine profile does not add
them automatically.

See [Linux, Wine & Proton](Linux-Wine-and-Proton).

---

## `[Loader]`

Used when a separate loader injects the DLL (classic 3Dmigoto Loader / XXMI). EDHM often relies on **directory injection** of `d3d11.dll`:

```ini
[Loader]
module = d3d11.dll
target = EliteDangerous64.exe
```

---

## `[Device]` / `[Stereo]`

EDHM retains these sections for configuration compatibility but disables
stereo-oriented behaviour:

```ini
[Device]
force_stereo=0
…

[Stereo]
automatic_mode=0
force_no_nvapi=0
…
```

**2Dmigoto:** real NVIDIA 3D Vision paths are stripped. These settings do not
restore NVIDIA stereo; `stereo_active` / `stereo_available` / `sli` operands
return **0** if referenced.

---

## `[Rendering]` (critical for EDHM)

EDHM Odyssey excerpt:

```ini
[Rendering]
shader_hash = 3dmigoto
override_directory=ShaderFixes
cache_directory=ShaderCache
storage_directory=ShaderFromGame
cache_shaders=0
stereo_params = -1
ini_params = 120
assemble_signature_comments = 1
disassemble_undecipherable_custom_data = 1
patch_assembly_cb_offsets = 1
export_fixed=0
export_shaders=0
export_hlsl=0
dump_usage=0
```

| Key | Meaning |
|-----|---------|
| `shader_hash` | `3dmigoto` (FNV) — must match how ShaderFixes filenames were produced |
| `override_directory` | Folder for replacement shaders (`ShaderFixes`) |
| `cache_directory` | Runtime cache (`ShaderCache/`) |
| `storage_directory` | `ShaderFromGame` — may be **absent** until something is exported |
| `stereo_params` | **-1** disables StereoParams resource (EDHM / 2Dmigoto) |
| `ini_params` | Texture slot for IniParams (**120** for EDHM shaders) |
| `assemble_signature_comments` | Needed for many assembly fixes |
| `disassemble_undecipherable_custom_data` | Assembly/disasm compatibility |
| `patch_assembly_cb_offsets` | Assembly CB offset patching |
| `cache_shaders` | Persist compiled replacements (`0` in stock EDHM) |
| `export_hlsl` / `export_shaders` / `export_fixed` | **Advanced** hunting dumps — level `3` is the highest-load HLSL+ASM set; normal play uses `0` |
| `dump_usage` | Writes **`ShaderUsage.txt`** after marking; normal template is `0` |
| `track_region_hashes` | XXMI: IB/VB region hashing (off unless set) |
| `track_implicit_index_buffers` | Help CTO with implicit IB rebinds |
| `allow_buffer_resize` | XXMI-style buffer size overrides |
| `fuzzy_match_alongside_hash` | **EDHM_2DMigoto:** default **false** (classic); set `1` for XXMI dual fuzzy+hash |

Stock EDHM root `d3dx.ini` embeds many **`[ShaderOverride-*]`**, fuzzy **`[TextureOverride-*]`**, and **`[Preset*]`** sections; includes under `EDHM-ini/` add more.

> **Do not publish** personal experimental overrides, hunting key remaps, or theme constants from a live game install into this wiki or the public repo.

For normal play keep `export_hlsl`, `export_shaders`, `export_fixed`, and
`dump_usage` at `0`. Advanced export modes add substantial shader compiler,
memory, and disk load; see [Advanced Hunting & Export](Advanced-Hunting-and-Export).

---

## `[Hunting]`

See **[Shader Hunting](Shader-Hunting)** for keys, modes, and key bindings.  
For controlled continuous export levels, see
**[Advanced Hunting & Export](Advanced-Hunting-and-Export)** (optional
advanced).

---

## `[ShaderOverride-*]`

Match a shader by **hash** and attach command lists / conditions / filters.

```ini
[ShaderOverride-Example]
hash = a0d3dd801a049909
x1 = o0
checktextureoverride = ps-t0
allow_duplicate_hash = overrule
handling = skip
```

Common keys: `hash`, `pre`/`post` command lists (key=value commands), `filter_index`, `depth_filter`, `model`, `disable_scissor`, `allow_duplicate_hash`, conditions (`if` / `endif`), presets.

---

## `[TextureOverride-*]`

Match resources by **hash** and/or **fuzzy** description (type, size, bind flags) and optional **draw context** (`match_index_count`, etc.).

```ini
; Fuzzy RT size rule (EDHM-style)
[TextureOverride-RTInfoPanel-Upper]
match_type = Texture2D
match_width = < height * 470 / 100
match_bind_flags = +render_target
match_priority = 1
filter_index = 2

; Hash + draw context (shared IB)
[TextureOverride-ib-example]
hash = 1ba0d140
match_index_count = 300
filter_index = 161
```

`filter_index` is how shaders (via IniParams / checks) know **which** UI element a resource is. Wrong matching → wrong or “missing” colours.

---

## `[Key*]` / presets / command lists

- **Key sections** bind hotkeys to command lists or ini param changes.  
- **Presets** (`[PresetName]`) activate groups of overrides.  
- **Command lists** support `run`, `Resource` copies, `draw` variants, `store`, conditions, etc. (XXMI extended language: pools, UTF-8 namespaces, …).

---

## `[Present]`

Runs a command list each frame at Present (HUD-side logic, cleanup).

---

## Related

- [Shader Hunting](Shader-Hunting)
- [ShaderFixes & Overrides](ShaderFixes-and-Overrides)
- [EDHM Integration](EDHM-Integration)
- [Linux, Wine & Proton](Linux-Wine-and-Proton)
