# Compatibility Notes

EDHM packages have shipped **classic 3Dmigoto ~1.4.5** in public zips; **live installs may already run 1.4.9** (or other builds). This project starts from **XXMI (2Dmigoto)** and bridges gaps so EDHM inis/shaders keep working **without EDHM code changes**.

Design notes in-repo: `patches/0001-edhm-xxmi-compat.md`.

---

## Kept from XXMI (intentional)

- Stereo feature strip (2Dmigoto); stubs return false/0  
- Performance-oriented refactors (hash maps, hunting opts when enabled, etc.)  
- Resource pools, UTF-8 namespaces, VS2022 toolset  
- Slim solution (no injector / D3DCompiler proxies on `develop`)

---

## Bridged classic behaviours

### 1. Early include load

| | |
|--|--|
| **Problem** | XXMI default `skip_early_includes_load=true` deferred EDHM-ini |
| **Symptom** | Missing TextureOverrides / constants until delayed reload |
| **Fix** | Default **`false`** (classic). Set `true` only for XXMI-launcher-style boot |

### 2. TextureOverride hash vs fuzzy precedence

| | |
|--|--|
| **Problem** | XXMI applied fuzzy matches even when hash matches existed |
| **Symptom** | Wrong `filter_index` → wrong/missing HUD colours |
| **Fix** | Classic: hash match wins alone |
| **Opt-in XXMI dual-match** | `fuzzy_match_alongside_hash=1` under `[Rendering]` |

### 3. `auto_refresh_file_to_monitor`

| | |
|--|--|
| **EDHM** | `auto_refresh_file_to_monitor=EDHM-ini/ThemeSettings.json` |
| **Fix** | Watch mtime; schedule `ReloadConfig` (does not parse JSON — UI must write inis) |

### 4. InputLayout wrapper safety

XXMI returned a custom `ID3D11InputLayout` wrapper to the game. That is unsafe
when any path reaches the real D3D11 device or context without unwrapping it.

EDHM_2DMigoto instead:

1. Returns the genuine runtime-created `ID3D11InputLayout*` to Elite.
2. Attaches hunting/frame-analysis metadata as a side-car through D3D private
   data.
3. Tracks the side-car internally while `IASetInputLayout` and
   `IAGetInputLayout` continue using real D3D pointers.
4. Clears tracked metadata across `ClearState`, command-list state resets,
   deferred contexts, and context destruction.

The side-car is not an extra input layout and is not exposed to the game as a
replacement COM object.

---

## Stereo

```ini
[Rendering]
stereo_params = -1
```

EDHM already disables StereoParams. 2Dmigoto does not restore 3D Vision.

---

## Wine / Proton compatibility

`wine_compat = -1` automatically detects Wine/Proton and applies a deliberately
small profile:

- `load_library_redirect = 0`
- `check_foreground_window = 0`

It also writes a host compatibility report containing the detected platform,
effective settings, DLL paths, DLL override environment, conflicting Proton
options, and best-effort Flatpak detection.

The profile does not change Windows behavior when the platform is detected as
Windows. It does not install DXVK, grant Flatpak permissions, or enable startup
delays. See [Linux, Wine & Proton](Linux-Wine-and-Proton).

---

## DX11 proxy and runtime safety

The runtime hardening is transparent to EDHM and does not require additional
`d3dx.ini` settings:

- Device creation supports callers that request an immediate context without
  also requesting the device pointer, and deferred-context references are
  balanced on success and failure paths.
- Temporary COM interfaces are released after rejected queries, while mirrored
  context state is reset when the real D3D11 context clears its state.
- Shader replacement validates DXBC section bounds before reading bytecode.
- Region-hash invalidation covers every page touched by a resource update, and
  asynchronous frame-analysis query tracking is synchronized.
- Resource-release trackers are attached outside cache locks, and DLL shutdown
  avoids non-trivial thread cleanup while the Windows loader lock is held.
- The proxy forwards the documented
  `CreateDirect3D11DeviceFromDXGIDevice` and
  `CreateDirect3D11SurfaceFromDXGISurface` interop exports. Older runtimes that
  do not provide them return `E_NOTIMPL`; private exports with undocumented ABIs
  are not implemented from guessed signatures.

These changes preserve genuine D3D11 objects and documented API contracts while
reducing malformed-shader, stale-cache, reference-lifetime, and shutdown risks.

---

## What we did **not** take from bo3b 1.4.9 wholesale

1.4.9 is largely tooling + third-party bumps; useful crash fixes (e.g. ShaderRegex typo) are already in XXMI. Merging full 1.4.9 would reintroduce conflict with 2Dmigoto/XXMI. See project discussion / upstream history.

---

## Smoke test after DLL swap

1. Replace only `d3d11.dll` in a known-good EDHM tree.  
2. Launch: panels, shield, radar, menus recolor as stock EDHM DLL.  
3. F11 / EDHM_UI theme apply.  
4. Optional: theme apply without F11 (auto-refresh).  
5. Check `d3d11_log.txt` if logging enabled.
6. Under Wine/Proton, confirm the host report says the compatibility profile
   was applied and the shader directory is accessible.

---

## Related

- [EDHM Integration](EDHM-Integration)
- [ShaderFixes & Overrides](ShaderFixes-and-Overrides)
- [Linux, Wine & Proton](Linux-Wine-and-Proton)
- [Troubleshooting](Troubleshooting)
