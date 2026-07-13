# Shader Hunting

Shader hunting is the classic **3Dmigoto** workflow to identify shaders, buffers, and render targets while the game runs, then dump replacements into **`ShaderFixes`**.

EDHM’s shipping config usually sets **`hunting=0`** (performance). Developers use **`EDHM-ini/DevMode/Dev-full.ini`** (`hunting=1`) or edit `[Hunting]` temporarily.

Sources: XXMI/3Dmigoto `Dependencies/d3dx.ini` comments; EDHM DevMode inis; [bo3b/3Dmigoto](https://github.com/bo3b/3Dmigoto).

---

## Hunting modes

```ini
[Hunting]
; 0 = off (release / fastest)
; 1 = on
; 2 = soft-disabled (toggle_hunting can enable)
hunting = 1
```

| Value | Behaviour |
|-------|-----------|
| **0** | Hunting off. **EDHM_2DMigoto / XXMI** may coerce this to soft-disabled internally for ShaderRegex stability, but full hunting keys still require 1/2 for toggle. |
| **1** | Full hunting + overlay |
| **2** | Soft off; **toggle_hunting** can re-enable |

**Note:** `reload_config` is registered even when hunting is disabled so F11-style reloads work (EDHM relies on this). Full hunting key set registers when hunting is not hard-off.

---

## Overlay & marking

| Key | Purpose |
|-----|---------|
| `marking_mode` | `skip` / `original` / `pink` / `mono` (mono is stereo-era; low relevance on 2Dmigoto) |
| `next_marking_mode` | Cycle modes |
| `marking_actions` | What **mark** keys do: `clipboard`, `hlsl`, `asm`, `regex`, `mono_snapshot`, … |
| `verbose_overlay` | Show hashes on overlay (error-prone to copy by hand; prefer dumped files) |

Recommended workflow (classic Helix/3Dmigoto):

1. Enable hunting.  
2. Cycle pixel/vertex shaders (or IB/VB) until the effect of interest is selected.  
3. **Mark** to dump into `ShaderFixes` (`asm` / `hlsl`).  
4. Edit the dumped file.  
5. **reload_fixes** without restarting when possible.

---

## Default numpad hunting map (XXMI template)

Modifier **no_modifiers**, and often **no decimal key**, unless noted. Exact bindings are in your `d3dx.ini` / DevMode.

| Keys (typical) | Action |
|----------------|--------|
| Numpad 1 / 2 / 3 | Prev / next / **mark** pixel shader |
| Numpad 4 / 5 / 6 | Prev / next / mark vertex shader |
| Numpad 7 / 8 / 9 | Prev / next / mark index buffer |
| Divide / Multiply / Subtract | Vertex buffers (slot variants exist) |
| Decimal + numpad | Compute / geometry / domain / hull variants |
| Numpad 0 | `toggle_hunting` (when mode allows) |
| Numpad + | `done_hunting` |
| F8 | `analyse_frame` |
| F9 | `show_original` (hold to see unfixed) |
| F10 | `reload_fixes` / `reload_config` (template default) |
| F11 | **EDHM:** `reload_fixes` + `reload_config` |

Controller bindings (`XB2_…`) are supported for second gamepad hunting.

---

## EDHM DevMode

Master `d3dx.ini` includes **one** of:

| Include | Intent |
|---------|--------|
| `EDHM-ini/DevMode/Dev.ini` | Normal play — hunting off, F11 reload only |
| `EDHM-ini/DevMode/Dev-full.ini` | Development — hunting on, custom hunt keys, verbose overlay |

**Play** (`Dev.ini`):

```ini
[Hunting]
hunting=0
verbose_overlay = 0
reload_fixes = F11
reload_config = F11
```

**Development** (`Dev-full.ini`) — **not** the classic numpad layout:

```ini
[Hunting]
hunting = 1
reload_fixes = no_modifiers F11
reload_config = no_modifiers F11
toggle_hunting = no_modifiers F8
verbose_overlay = 1
show_original = no_modifiers F9
marking_mode = skip
marking_actions = clipboard asm
previous_pixelshader = no_modifiers O
mark_pixelshader     = no_modifiers I
next_pixelshader     = no_modifiers P
previous_vertexshader = CTRL O
mark_vertexshader     = CTRL I
next_vertexshader     = CTRL P
previous_computeshader = ALT O
mark_computeshader     = ALT I
next_computeshader     = ALT P
analyse_frame = ALT VK_F8
```

| Key | Dev-full action |
|-----|-----------------|
| **O / I / P** | Prev / mark / next **pixel** shader |
| **Ctrl+O / I / P** | Prev / mark / next **vertex** shader |
| **Alt+O / I / P** | Prev / mark / next **compute** shader |
| **F8** | Toggle hunting |
| **Alt+F8** | Frame analysis |
| **F9** | Show original |
| **F11** | Reload fixes + config |

`marking_actions = clipboard asm` dumps assembly into ShaderFixes (not full `hlsl regex` set from the XXMI template).

The **numpad map** in the previous section is the **stock XXMI/3Dmigoto template** (`Dependencies/d3dx.ini`). EDHM Dev-full deliberately remaps hunting to letter keys so it does not fight Elite’s own bindings as hard.
---

## Shader hash algorithm

EDHM uses:

```ini
[Rendering]
shader_hash = 3dmigoto
```

Replacement files must be named with the hash this algorithm produces, e.g.:

```text
ShaderFixes\a0d3dd801a049909-ps.txt
ShaderFixes\2b6f1cbdea446333-vs.txt
```

Mismatch of `shader_hash` vs how files were named → fixes never apply (“shader missing”).

---

## Reload behaviour

| Action | Effect |
|--------|--------|
| `reload_fixes` | Re-read `ShaderFixes` replacements |
| `reload_config` | Re-parse `d3dx.ini` + includes (TextureOverrides, Constants, keys, …) |
| `wipe_user_config` | Delete `d3dx_user.ini` and reload clean |

Not every setting is hot-reloadable; some require game restart.

---

## XXMI extras (hunting / buffers)

When enabled in `[Rendering]`:

- **Region hashes** for shared IB/VB (`track_region_hashes`)  
- **VB slot** cycling keys  
- Overlay buffer hash lifetime  

EDHM stock configs typically leave region hashing **off**.

---

## Related

- [Frame Analysis](Frame-Analysis)
- [ShaderFixes & Overrides](ShaderFixes-and-Overrides)
- [Configuration Reference](Configuration-Reference)
