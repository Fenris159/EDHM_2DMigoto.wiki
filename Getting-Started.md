# Getting Started

## For players (EDHM users)

You normally **do not** build this repo. Use:

1. [EDHM](https://github.com/psychicEgg/EDHM) (mod package: inis + ShaderFixes)
2. [EDHM_UI](https://github.com/BlueMystical/EDHM_UI) (installer / themes) — recommended by EDHM

EDHM is **powered by 3Dmigoto-class `d3d11.dll`**. EDHM_2DMigoto produces a compatible DLL based on XXMI (2Dmigoto) with EDHM-oriented fixes.

### Drop-in replacement

1. Install EDHM (and optionally EDHM_UI) as documented by those projects.
2. Download **`d3d11.dll`** from [EDHM_2DMigoto Releases](https://github.com/Fenris159/EDHM_2DMigoto/releases) (or use `vendor/edhm-runtime/` after clone with Git LFS).
3. **Back up** the existing `d3d11.dll` next to Elite Dangerous.
4. Replace **only** `d3d11.dll`.
5. Keep EDHM’s **`d3dcompiler_47.dll`**, `d3dx.ini`, `EDHM-ini/`, and `ShaderFixes/` unchanged.

Typical game folder (simplified):

```text
…/Elite Dangerous/
  d3d11.dll                 ← from EDHM_2DMigoto
  d3dcompiler_47.dll        ← Microsoft redistributable (from EDHM / SDK)
  d3dx.ini                  ← from EDHM
  EDHM-ini/                 ← from EDHM
  ShaderFixes/              ← from EDHM
  EliteDangerous64.exe
```

EDHM’s `[Loader]` section targets `EliteDangerous64.exe` and `module = d3d11.dll`.

### Linux (Proton / Wine)

- There is **no native Linux build**. The artifact is a **Windows x64** `d3d11.dll`.
- Run Elite + EDHM under **Steam Proton** or **Wine** the same way you already run stock EDHM.
- Place the DLL and EDHM files in the **Windows game prefix path**, not a Linux system library path.
- If effects fail to load, verify Proton is using the same folder layout as Windows and that `d3dcompiler_47.dll` is present beside `d3d11.dll`.

## For developers

| Goal | Next page |
|------|-----------|
| Build the DLL | [Building](Building) |
| Understand the tree | [Repository Layout](Repository-Layout) |
| Hunt shaders / dump fixes | [Shader Hunting](Shader-Hunting) |
| Ship a version | [Releasing & CI](Releasing-and-CI) |

### Clone

```powershell
git lfs install
git clone https://github.com/Fenris159/EDHM_2DMigoto.git
cd EDHM_2DMigoto
git checkout develop   # daily work / pre-releases
```

Git LFS is required for `vendor/edhm-runtime/*.dll` after the first release populates it.

### Branches (one-liner)

- **`develop`** — full slim source, pre-releases  
- **`main`** — stable releases (after merge)  
- **`xxmi-base`** — clean XXMI mirror only  

Details: [Branches & Upstream](Branches-and-Upstream).

## Reload config in-game (EDHM)

EDHM binds **F11** to reload config/fixes (see `EDHM-ini/DevMode/Dev.ini`):

```ini
[Hunting]
hunting=0
reload_fixes = F11
reload_config = F11
```

EDHM_UI can send F11 after applying themes. This repo also supports:

```ini
[System]
auto_refresh_file_to_monitor=EDHM-ini/ThemeSettings.json
```

When that file’s mtime changes, the DLL schedules a config reload (see [EDHM Integration](EDHM-Integration)).
