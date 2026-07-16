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

## Folder contract (Odyssey product root)

Everything below lives next to **`EliteDangerous64.exe`** under the Odyssey product folder (e.g. `Products/elite-dangerous-odyssey-64/`), not only under a generic Steam “Elite Dangerous” root.

```text
EliteDangerous64.exe
d3d11.dll                 ← this project / stock 3Dmigoto
d3dcompiler_47.dll        ← Microsoft redist (from EDHM package / SDK)
d3dx.ini                  ← master config (includes + some overrides)
EDHM-ini/                 ← often a **junction** (EDHM_UI)
  Startup-Profile.ini
  Advanced.ini
  35aac.ini
  SuitHud.ini
  XML-Profile.ini
  ThemeSettings.json      ← UI theme store / auto-refresh signal
  DevMode/
    Dev.ini               ← hunting=0, F11 reload (default play)
    Dev-full.ini          ← hunting=1, custom hunt keys (dev)
  3rdPartyMods/
ShaderFixes/              ← often a **junction** (EDHM_UI)
  <hash>-ps.txt / -vs.txt
  (optional hunting sidecars: *.workingasm, *_replace.txt, …)
ShaderCache/              ← runtime (exports / hunting); may be large
ShaderUsage.txt           ← when dump_usage=1
d3d11_log.txt             ← startup, configuration, and compatibility report
[optional] dxgi.dll + ReShade.ini   ← ReShade stack; not part of this repo
EDHM-Uninstall.bat
```

`[Loader]` targets **`EliteDangerous64.exe`** with **`module = d3d11.dll`**.

### Include chain (typical EDHM)

Master `d3dx.ini` `[Include]` order is commonly:

1. `include_recursive = EDHM-ini/3rdPartyMods`
2. `SuitHud.ini`, `35aac.ini`, `Startup-Profile.ini`, `XML-Profile.ini`, `Advanced.ini`
3. **DevMode** — `DevMode/Dev.ini` (play) or `DevMode/Dev-full.ini` (hunting on; stock package is minimal — local key remaps stay private)

The root `d3dx.ini` also holds many stock `ShaderOverride` / fuzzy
`TextureOverride` / `Preset*` sections **plus** structural `[Logging]` /
`[System]` / `[Rendering]` blocks. Any **post-release personal experiments**
should stay in your game folder only.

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
2. Write **`EDHM-ini/ThemeSettings.json`** (often large; UI-managed).  
3. Optionally send **F11** (`reload_config` / `reload_fixes` — bound in DevMode).  

With this DLL, step 2 alone can trigger reload via mtime monitoring (see [Compatibility Notes](Compatibility-Notes)).

On Windows, EDHM_UI may keep the real files outside the game tree and junction
them in. Packaging tools should follow the junction names rather than
hard-coding one absolute path.

Under Flatpak Steam, a visible symlink is not enough if its target is outside
Steam's sandbox. Use physical `EDHM-ini/` and `ShaderFixes/` directories in the
product folder or grant Steam read-only access to the resolved EDHM-UI target.
See [Linux, Wine & Proton](Linux-Wine-and-Proton#flatpak-steam).

---

## Consuming builds of this repo

| Method | Use when |
|--------|----------|
| [GitHub Releases](https://github.com/Fenris159/EDHM_2DMigoto/releases) | Production pin by tag + sha256 |
| `vendor/edhm-runtime/d3d11.dll` | Clone-based packaging (Git LFS) |
| CI artifact | Dev testing only |

Pin example:

```text
tag: vX.Y.Z or vX.Y.Z-alpha.N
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
- [Linux, Wine & Proton](Linux-Wine-and-Proton)
