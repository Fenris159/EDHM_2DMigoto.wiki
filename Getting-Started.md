# Getting Started

## For players (EDHM users)

You normally **do not** build this repo. Use:

1. [EDHM](https://github.com/psychicEgg/EDHM) (mod package: inis + ShaderFixes)
2. [EDHM_UI](https://github.com/BlueMystical/EDHM_UI) (installer / themes) — recommended by EDHM

EDHM is **powered by 3Dmigoto-class `d3d11.dll`**. EDHM_2DMigoto produces a compatible DLL based on XXMI (2Dmigoto) with EDHM-oriented fixes.

### Drop-in replacement

**Using EDUP as well?** Follow [EDUP Compatibility & Configuration](EDUP-Compatibility-and-Configuration).
EDUP keeps the `d3d11.dll` name; our runtime is installed as `d3d11_edhm.dll`.
The standalone replacement steps below apply when EDHM owns `d3d11.dll`.

1. Install EDHM (and optionally EDHM_UI) as documented by those projects.
2. Download **`d3d11.dll`** from [EDHM_2DMigoto Releases](https://github.com/Fenris159/EDHM_2DMigoto/releases) (or use `vendor/edhm-runtime/` after clone with Git LFS).
3. **Back up** the existing `d3d11.dll` in the **Odyssey product folder**.
4. Replace **only** `d3d11.dll` (do **not** replace `dxgi.dll` if ReShade or another injector owns it).
5. Keep EDHM’s **`d3dcompiler_47.dll`**, `d3dx.ini`, `EDHM-ini/`, and `ShaderFixes/` unchanged.

### Actual Odyssey install layout (product root)

Migoto/EDHM files sit in the **Odyssey product directory** next to the game EXE — not under a nested `Win64` tree and not in the Steam “Elite Dangerous” root alone. Typical names:

```text
…/Products/elite-dangerous-odyssey-64/     ← product root
  EliteDangerous64.exe
  d3d11.dll                 ← 3Dmigoto / EDHM_2DMigoto
  d3dcompiler_47.dll        ← Microsoft redistributable (EDHM / SDK)
  d3dx.ini                  ← EDHM master config
  EDHM-ini/                 ← often a **junction** (EDHM_UI managed)
  ShaderFixes/              ← often a **junction** (EDHM_UI managed)
  ShaderCache/              ← created at runtime (export / hunting dumps)
  ShaderUsage.txt           ← when dump_usage=1
  dxgi.dll                  ← often **ReShade** (or similar), NOT 3Dmigoto’s d3d11
  ReShade.ini               ← if ReShade is installed
  EDHM-Uninstall.bat
```

`[Loader]` in EDHM’s `d3dx.ini`:

```ini
module = d3d11.dll
target = EliteDangerous64.exe
```

**EDHM_UI** commonly installs `EDHM-ini` and `ShaderFixes` as **directory junctions** pointing at a managed data location. Treat those names as the API; do not assume they are plain local folders.

**Coexistence:** ReShade (or other tools) may provide **`dxgi.dll`** in the same folder. 3Dmigoto’s product here is **`d3d11.dll`**. Do not overwrite `dxgi.dll` when swapping EDHM_2DMigoto builds unless you know what owns it.

**Stock vs live DLL versions:** Official EDHM GitHub zips have shipped **3Dmigoto 1.4.5**. Live installs may have been upgraded (e.g. **1.4.9**). Always check the file properties of the DLL you are replacing.

### Linux (Proton / Wine)

- There is **no native Linux build**. The artifact is a **Windows x64** `d3d11.dll`.
- Place the files in Steam's active
  `Elite Dangerous/Products/elite-dangerous-odyssey-64/` directory beside
  `EliteDangerous64.exe`, not in a Linux system library directory.
- Keep `d3dcompiler_47.dll` beside `d3d11.dll`.
- Set the Proton launch option:

  ```text
  WINEDLLOVERRIDES="d3d11=n,b;d3dcompiler_47=n,b" %command%
  ```

- Flatpak Steam users should use physical `EDHM-ini/` and `ShaderFixes/`
  directories or grant Steam access to the real EDHM-UI symlink target.

See [Linux, Wine & Proton](Linux-Wine-and-Proton) for the complete standard
configuration, Flatpak commands, and `d3d11_log.txt` verification.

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

Use `linux-compatibility` instead when testing the current Wine/Proton staging
work.

### Branches (one-liner)

- **`develop`** — full slim source, pre-releases  
- **`linux-compatibility`** — Wine/Proton work and optional pre-releases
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
