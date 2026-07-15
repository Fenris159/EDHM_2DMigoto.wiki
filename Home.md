# EDHM_2DMigoto Wiki

Developer documentation for **[EDHM_2DMigoto](https://github.com/Fenris159/EDHM_2DMigoto)** — XXMI-based **2Dmigoto** libraries built for **[EDHM](https://github.com/psychicEgg/EDHM)** (Elite Dangerous HUD Mod).

> **Start here if you are new.** End-user HUD install and themes still live with EDHM / [EDHM_UI](https://github.com/BlueMystical/EDHM_UI). This wiki is for **building, configuring, hunting, and integrating the `d3d11.dll` runtime**.

## Quick links

| I want to… | Page |
|------------|------|
| Install a prebuilt DLL into EDHM | [Getting Started](Getting-Started) |
| Compile from source | [Building](Building) |
| Understand branches / repo layout | [Repository Layout](Repository-Layout), [Branches & Upstream](Branches-and-Upstream) |
| Ship a release | [Releasing & CI](Releasing-and-CI) |
| Configure `d3dx.ini` | [Configuration Reference](Configuration-Reference) |
| Find / dump shaders | [Shader Hunting](Shader-Hunting) |
| Full hunting dumps (`export_hlsl=3`, …) | [Advanced Hunting & Export](Advanced-Hunting-and-Export) *(optional / advanced)* |
| Write ShaderFixes & overrides | [ShaderFixes & Overrides](ShaderFixes-and-Overrides) |
| Capture a frame | [Frame Analysis](Frame-Analysis) |
| Match EDHM’s expectations | [EDHM Integration](EDHM-Integration) |
| Fix wrong colours / includes | [Compatibility Notes](Compatibility-Notes) |
| Collect logs / crash dumps | [Logging & Diagnostic Reports](Logging-and-Diagnostic-Reports) |
| Debug crashes / missing effects | [Troubleshooting](Troubleshooting) |

## Documentation map

### Using the runtime
1. [Getting Started](Getting-Started) — drop-in `d3d11.dll`, folder layout, Linux (Proton/Wine)
2. [EDHM Integration](EDHM-Integration) — how EDHM and EDHM_UI talk to the DLL
3. [Vendor Cache & Releases](Vendor-Cache-and-Releases) — GitHub Releases vs `vendor/edhm-runtime/`

### Developing this repo
4. [Building](Building)
5. [Repository Layout](Repository-Layout)
6. [Branches & Upstream](Branches-and-Upstream)
7. [Releasing & CI](Releasing-and-CI)
8. [Compatibility Notes](Compatibility-Notes)

### 3Dmigoto / 2Dmigoto features
9. [Configuration Reference](Configuration-Reference)
10. [Shader Hunting](Shader-Hunting)
11. [Advanced Hunting & Export](Advanced-Hunting-and-Export) *(optional)*
12. [ShaderFixes & Overrides](ShaderFixes-and-Overrides)
13. [Frame Analysis](Frame-Analysis)
14. [Logging & Diagnostic Reports](Logging-and-Diagnostic-Reports)
15. [Troubleshooting](Troubleshooting)
16. [Credits & License](Credits-and-License)

## What this project is

| | |
|--|--|
| **Product** | `d3d11.dll` (and packaging of MS `d3dcompiler_47.dll`) |
| **Base** | [SpectrumQT/XXMI-Libs-Package](https://github.com/SpectrumQT/XXMI-Libs-Package) (2Dmigoto — stereo stripped) |
| **Classic reference** | [bo3b/3Dmigoto](https://github.com/bo3b/3Dmigoto) (EDHM historically shipped ~1.4.5) |
| **Consumer** | [psychicEgg/EDHM](https://github.com/psychicEgg/EDHM) + EDHM_UI |

Platform: **Windows x64** natively; **Linux via Proton/Wine** (same Win32/D3D11 stack as EDHM under Proton).

**Install location:** EDHM + `d3d11.dll` live in the **Odyssey product folder** next to `EliteDangerous64.exe` (not the Steam library root alone). See [Getting Started](Getting-Started).
## Source code vs wiki

| Location | Content |
|----------|---------|
| **This wiki** | How-to, concepts, hunting, configuration |
| Repo `docs/` | Short copies for in-tree browsing; wiki is canonical for developers |
| Repo `patches/` | Design notes for EDHM-specific DLL patches |
| `CHANGELOG.md` / `CURRENT_RELEASE_NOTES.md` | Package release history |

## External references

- [3Dmigoto (bo3b)](https://github.com/bo3b/3Dmigoto)
- [XXMI-Libs-Package](https://github.com/SpectrumQT/XXMI-Libs-Package)
- [EDHM](https://github.com/psychicEgg/EDHM)
- [EDHM_UI](https://github.com/BlueMystical/EDHM_UI)
- [HelixMod / 3Dmigoto community docs](https://wiki.bo3b.net/) (classic workflow; some stereo pages N/A to 2Dmigoto)
