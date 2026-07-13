# EDHM Integration

How **EDHM** and **EDHM_UI** use this runtime. EDHM source of truth: [psychicEgg/EDHM](https://github.com/psychicEgg/EDHM).

---

## Roles

| Component | Responsibility |
|-----------|----------------|
| **EDHM** | `d3dx.ini`, `EDHM-ini/*`, `ShaderFixes/*`, themes, 3rd-party mods |
| **EDHM_UI** | Install/update package, edit theme constants, write `ThemeSettings.json`, optional F11 inject |
| **EDHM_2DMigoto** | Provide **`d3d11.dll`** (2Dmigoto + EDHM-oriented fixes) |

EDHM should **not** need code changes when swapping DLLs if compatibility holds.

---

## Folder contract

```text
d3d11.dll
d3dcompiler_47.dll      ← Microsoft redist (usually from EDHM package)
d3dx.ini
EDHM-ini/
  Startup-Profile.ini
  Advanced.ini
  35aac.ini
  SuitHud.ini
  XML-Profile.ini
  DevMode/Dev.ini
  ThemeSettings.json    ← UI theme store / reload signal
  3rdPartyMods/
ShaderFixes/
  ********-ps.txt
  ********-vs.txt
  …
```

`[Loader]` targets **`EliteDangerous64.exe`**.

---

## Ini mechanisms EDHM depends on

| Mechanism | Why it matters |
|-----------|----------------|
| `[Include]` / `include_recursive` | Entire theme & override surface |
| `[Constants]` + `ini_params = 120` | Colours / modes in assembly |
| Fuzzy `TextureOverride` + `filter_index` | Identify HUD RTs by size |
| Hash `TextureOverride` + `match_index_count` | Shared IB/VB disambiguation |
| `checktextureoverride` | Wire PS textures / IB into override evaluation |
| `ShaderFixes` assembly | Per-hash pixel/vertex colouring |
| `reload_config` / F11 | Apply theme without restart |
| `auto_refresh_file_to_monitor` | UI signal file for reload (this DLL implements) |

---

## EDHM_UI theme apply (simplified)

1. Write constants into profile inis (`Startup-Profile.ini`, `Advanced.ini`, …).  
2. Write **`EDHM-ini/ThemeSettings.json`**.  
3. Optionally send **F11** (`reload_config` / `reload_fixes`).  

With this DLL, step 2 alone can trigger reload via mtime monitoring (see [Compatibility Notes](Compatibility-Notes)).

---

## Consuming builds of this repo

| Method | Use when |
|--------|----------|
| [GitHub Releases](https://github.com/Fenris159/EDHM_2DMigoto/releases) | Production pin by tag + sha256 |
| `vendor/edhm-runtime/d3d11.dll` | Clone-based packaging (Git LFS) |
| CI artifact | Dev testing only |

Pin example:

```text
tag: v0.1.0
asset: d3d11.dll
```

Do not replace EDHM ShaderFixes with unrelated XXMI launcher assets.

---

## What not to change in EDHM for this DLL

- Shader hashes / filenames  
- `shader_hash = 3dmigoto`  
- `ini_params = 120`  
- Include layout under `EDHM-ini/`  

If something breaks after a DLL swap, prefer fixing **this** repo’s compatibility layer over rewriting EDHM.

---

## Related

- [Getting Started](Getting-Started)
- [Configuration Reference](Configuration-Reference)
- [Compatibility Notes](Compatibility-Notes)
