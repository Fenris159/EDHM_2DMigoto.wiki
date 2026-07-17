# Building

## Requirements

| Requirement | Notes |
|-------------|--------|
| **Windows** | Host build OS (cross-compile from Linux not supported) |
| **Visual Studio 2022** | MSVC toolset **v143** |
| **Windows 10/11 SDK** | Headers + optional `d3dcompiler_47.dll` redist path |
| **Git LFS** | For vendor DLLs when present |

Elite / EDHM under **Proton/Wine** still use the **Windows-built** DLL.

## Solution

Open **`EDHM_2DMigoto.sln`** on **`develop`**, **`linux-compatibility`**, or a
current release-bearing **`main`** checkout.

> Do **not** expect the old XXMI name `StereovisionHacks.sln` on `develop` — that remains only on **`xxmi-base`**.

## Configurations

| Configuration | Platform | Output (typical) | Use |
|---------------|----------|------------------|-----|
| **Release** | **x64** | `x64\Release\d3d11.dll` | Local testing |
| **Zip Release** | **x64** | `x64\Zip Release\d3d11.dll` | Packaging / CI Release workflow |
| Debug | x64 | `x64\Debug\…` | Development |

Win32 configs exist for legacy reasons; **EDHM / Elite Odyssey is x64**.

## Build steps (Visual Studio)

1. Check out and pull the branch you intend to test.
2. Open `EDHM_2DMigoto.sln`.
3. Set **Release \| x64** (or Zip Release \| x64).
4. Build **DirectX11** or the whole solution.
5. Project references pull in **BinaryDecompiler** and **DirectXTK_Desktop_2017** automatically.

## Build steps (command line / CI)

```powershell
msbuild EDHM_2DMigoto.sln `
  -property:Configuration=Release `
  -property:Platform=x64 `
  -target:Rebuild `
  -verbosity:minimal
```

CI uses the same pattern on `windows-2022` runners (see [Releasing & CI](Releasing-and-CI)).

The DLL is still built on Windows even when its target is Wine/Proton. Linux
users consume the same x64 artifact; see
[Linux, Wine & Proton](Linux-Wine-and-Proton).

## `d3dcompiler_47.dll`

| Fact | Detail |
|------|--------|
| **Not** built by our C++ code | Microsoft redistributable |
| Release / Zip Release x64 | Copies the bundled x64 `Dependencies\d3dcompiler_47.dll` |
| Debug x64 | Copies Dependencies, then the SDK x64 DLL into the target directory |
| Win32 configurations | Copy Dependencies first, then overwrite with the SDK x86 DLL so the output architecture is correct |
| EDHM stock package | Already includes a suitable MS `d3dcompiler_47.dll` |

For smoke tests, prefer keeping **EDHM’s** compiler DLL and only replacing **`d3d11.dll`**.
Elite Dangerous Odyssey uses the x64 build; Win32 configurations remain useful
for compile validation and must not be packaged with an x64 compiler DLL.

## Optional post-build deploy

`CopyToGames.bat` is a no-op stub unless you create gitignored **`CopyToGamesLocal.bat`** for machine-specific copy commands. CI does not require a real deploy script.

## Package for local EDHM test

```text
d3d11.dll              ← your build
d3dcompiler_47.dll     ← EDHM / Dependencies / SDK
d3dx.ini + EDHM-ini/ + ShaderFixes/   ← unchanged from EDHM
```

## What this slim tree does **not** build

- XXMI Launcher / Injector
- `D3DCompiler_*` proxy projects
- Full DirectXTK multi-platform solutions

Those remain on **`xxmi-base`** if you need them for reference.

## Related

- [Repository Layout](Repository-Layout)
- [Compatibility Notes](Compatibility-Notes)
- [Linux, Wine & Proton](Linux-Wine-and-Proton)
- [Troubleshooting](Troubleshooting)
