# Repository Layout

## Branch roles

| Layer | Branch | Contents |
|-------|--------|----------|
| Full upstream | **`xxmi-base`** | Entire XXMI-Libs-Package tree (mirror) |
| Working slim | **`develop`** | Minimum graph for EDHM `d3d11.dll` + patches |
| Linux staging | **`linux-compatibility`** | Same slim graph plus Wine/Proton compatibility work before integration |
| Stable | **`main`** | Releases after merges from `develop` |

## What EDHM needs from us

| File | Source |
|------|--------|
| `d3d11.dll` | Build **DirectX11** project |
| `d3dcompiler_47.dll` | Microsoft redistributable (SDK / Dependencies / EDHM package) — **not** 3Dmigoto’s old `D3DCompiler_46` proxy |

## Slim build graph

```text
                    ┌─────────────────────┐
                    │  DirectXTK_Desktop  │  static lib
                    │       _2017         │
                    └──────────┬──────────┘
                               │
┌──────────────────┐           │
│ BinaryDecompiler │ static    │
└────────┬─────────┘           │
         │                     │
         ▼                     ▼
┌──────────────────────────────────────────┐
│              DirectX11                   │  ──►  d3d11.dll
│  + D3D_Shaders/*.cpp (compiled in)       │
│  + HLSLDecompiler/DecompileHLSL.cpp      │
│  + crc32c, util, ini_parser, …           │
│  + Nektra + pcre2 prebuilt libs          │
└──────────────────────────────────────────┘
```

## Foreground (work here)

| Path | Purpose |
|------|---------|
| `EDHM_2DMigoto.sln` | Focused solution |
| `DirectX11/` | Product sources |
| `DirectX11/WineCompat.*` | Wine/Proton detection, Linux-safe effective settings, and compatibility report |
| `Dependencies/` | Sample `d3dx.ini`, bundled `d3dcompiler_47.dll` |
| `patches/` | EDHM-specific design notes |
| `docs/` | Short in-tree docs (wiki is canonical for developers) |
| `scripts/` | Upstream fetch, versioning, vendor cache |
| `VERSION`, `CHANGELOG.md`, `CURRENT_RELEASE_NOTES.md` | Package SemVer & release notes |
| `vendor/edhm-runtime/` | Mirrored release DLL + metadata (Git LFS) |
| `dist/` | Local outputs (gitignored) |

## Background (link dependencies)

| Path | Role |
|------|------|
| `BinaryDecompiler/` | Shader binary decode (static lib) |
| `D3D_Shaders/` | Assembler / signature sources compiled into DirectX11 |
| `HLSLDecompiler/` | `DecompileHLSL.*` only (no cmd tool on develop) |
| `DirectXTK/` | Slim Desktop 2017 project |
| `Nektra/`, `pcre2/` | Prebuilt libs |
| `crc32c-hw-1.0.5/` | CRC |
| Root `util.*`, `log.h`, `version.h`, `*.spritefont` | Shared helpers / overlay fonts |

## Dropped from `develop` (still on `xxmi-base`)

- Injector / InjectorLib  
- DirectXGI  
- D3DCompiler_* proxies  
- 7zip, TestShaders, full pcre2 sources  
- Unused DirectXTK platforms  
- `StereovisionHacks.sln`  

When cherry-picking from `xxmi-base`, skip commits that only touch dropped paths unless you reintroduce that component on purpose.

## Related

- [Branches & Upstream](Branches-and-Upstream)
- [Building](Building)
- [Linux, Wine & Proton](Linux-Wine-and-Proton)
