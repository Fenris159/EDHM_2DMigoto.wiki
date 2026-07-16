# Troubleshooting

## HUD colours wrong or “original” Elite look

| Check | Action |
|-------|--------|
| Correct DLL? | Confirm file version / release tag |
| Includes loaded? | Ensure `EDHM-ini` present; don’t set `skip_early_includes_load=1` unless intentional |
| ShaderFixes present? | Folder next to DLL; names match `shader_hash=3dmigoto` |
| `ini_params` / `stereo_params` | EDHM expects `120` and `-1` |
| Fuzzy vs hash | Leave `fuzzy_match_alongside_hash` off unless testing XXMI dual-match |
| Reload | F11 / auto-refresh / restart game |

## Shaders “not applying”

1. Hunting dump vs filename hash mismatch.  
2. Assembly failed — enable logging, check log for assembler errors.  
3. `assemble_signature_comments` / `patch_assembly_cb_offsets` off.  
4. Wrong stage suffix (`-ps` vs `-vs`).  

## Theme UI changes don’t apply

1. EDHM_UI must write **ini** files, not only JSON.  
2. F11 / `reload_config`.  
3. `auto_refresh_file_to_monitor` path relative to DLL; file must exist and change mtime.  
4. Some settings still need full restart.

## Crash on boot

1. Wrong product folder (must be Odyssey product root with `EliteDangerous64.exe`).  
2. x64 vs x86 DLL.  
3. Missing `d3dcompiler_47.dll`.  
4. Accidentally replaced **`dxgi.dll`** (ReShade) instead of **`d3d11.dll`**.  
5. Broken junction for `EDHM-ini` / `ShaderFixes` (EDHM_UI).  
6. Bad ini syntax — try stock EDHM `d3dx.ini` includes.  
7. Use the [Logging & Diagnostic Reports](Logging-and-Diagnostic-Reports) crash preset and inspect `d3d11_log.txt` / `.dmp` output if created.  

## Linux / Proton

Start with [Linux, Wine & Proton](Linux-Wine-and-Proton).

| Symptom | Likely cause | Check |
|---------|--------------|-------|
| No `d3d11_log.txt` | EDHM DLL was not loaded, logging is off, or folder is not writable | File beside `EliteDangerous64.exe`, `[Logging] enabled=1`, `WINEDLLOVERRIDES` |
| Log says `Platform: Windows` | Wine detection did not run as expected | Confirm the game process is actually running through Wine/Proton |
| Profile not applied | `wine_compat=0` or Wine was not detected | Use `wine_compat=-1`; read the host report |
| Game starts, HUD stays orange | DLL loaded but includes or `ShaderFixes` are inaccessible | Search log for `unavailable` / `inaccessible`; check Flatpak link target |
| Game fails during D3D11 startup | Broken wrapper chain or conflicting renderer option | Remove local DXVK copies, `proxy_d3d11`, `PROTON_NO_D3D11`, and arbitrary delays |
| Hunting/reload keys fail | Focus or Steam input conflict | Confirm Wine profile forced `check_foreground_window=0`; disable conflicting Steam bindings |

For Flatpak Steam, use physical `EDHM-ini/` and `ShaderFixes/` directories or
grant read-only access to their resolved EDHM-UI target. The link being visible
in the game folder does not prove its target is readable inside the sandbox.
The current runtime may continue in this state with the original orange HUD.

## Build failures

| Issue | Hint |
|-------|------|
| No solution in checkout | Pull the current branch; the slim source tree exists on `develop`, `linux-compatibility`, and current release-bearing `main` |
| Toolset | VS2022 v143 |
| Post-build CopyToGames | Optional; stub `CopyToGames.bat` is enough for CI |
| LFS | `git lfs install` for vendor DLLs |

## Performance

- Keep `hunting=0` for play.  
- Avoid frame analysis during normal sessions.  
- Keep `export_hlsl=0`, `dump_usage=0`, and `debug=0` for play.
- XXMI soft-hunting coercion may keep light paths; still faster than full hunting=1.

## Getting help

- Open a [GitHub Issue](https://github.com/Fenris159/EDHM_2DMigoto/issues) with: branch/tag, log excerpt, whether stock EDHM DLL works, Elite version.  
- EDHM gameplay/theme support: [EDHM Discord](https://discord.gg/KTYgJegfYw) / EDHM repo.

## Related

- [Compatibility Notes](Compatibility-Notes)
- [Logging & Diagnostic Reports](Logging-and-Diagnostic-Reports)
- [Linux, Wine & Proton](Linux-Wine-and-Proton)
- [Building](Building)
- [Shader Hunting](Shader-Hunting)
