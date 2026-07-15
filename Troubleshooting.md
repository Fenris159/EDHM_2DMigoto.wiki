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

- Use **Windows** DLL in the **Proton prefix** game directory.  
- Confirm case-sensitive paths if you copy from Linux FS.  
- Overlay / input may differ under Proton; hunting keys can conflict with Steam.

## Build failures

| Issue | Hint |
|-------|------|
| No solution on `main` | Use `develop` until full merge |
| Toolset | VS2022 v143 |
| Post-build CopyToGames | Optional; stub `CopyToGames.bat` is enough for CI |
| LFS | `git lfs install` for vendor DLLs |

## Performance

- Keep `hunting=0` for play.  
- Avoid frame analysis during normal sessions.  
- XXMI soft-hunting coercion may keep light paths; still faster than full hunting=1.

## Getting help

- Open a [GitHub Issue](https://github.com/Fenris159/EDHM_2DMigoto/issues) with: branch/tag, log excerpt, whether stock EDHM DLL works, Elite version.  
- EDHM gameplay/theme support: [EDHM Discord](https://discord.gg/KTYgJegfYw) / EDHM repo.

## Related

- [Compatibility Notes](Compatibility-Notes)
- [Logging & Diagnostic Reports](Logging-and-Diagnostic-Reports)
- [Building](Building)
- [Shader Hunting](Shader-Hunting)
