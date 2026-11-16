# EDUP compatibility and configuration

EDHM_2DMigoto supports running EDHM alongside
[Elite Dangerous Unofficial Patch (EDUP)](https://github.com/characterecho-sean/ed-unofficial-patch).
Use our normal release DLL as EDUP's renamed EDHM chain target. Each project
keeps its own DLL: EDUP supplies its AA/upscaling features, and our runtime
loads EDHM's HUD configuration, theme parameters and shader overrides.

Use **EDHM_2DMigoto 0.1.8 or newer** for this guide. The repaired chain appeared
in this fork's 0.1.4-beta.2; the optional reload-message control appeared in
beta.3. Version 0.1.6 fixes a quit-time resource-registry crash caused by a
tracked resource outliving our globals. Version 0.1.7 also preserves native
D3D12 helper swap chains used by XeSS Frame Generation, avoiding an initialization
failure caused by our D3D11 wrapper. Version 0.1.8 also keeps EDHM frame actions
active when EDUP replaces D3D11 Present for XeFG: hotkeys, presets, transitions,
`[Present]`/post commands and reload continue on the game presentation thread.
The pairing was checked with **EDUP
0.22.1 and 0.22.2**. See the tested scope below when evaluating other EDUP
releases or hardware combinations.

## Recommended configuration

### 1. Put both DLLs beside the game executable

Exit the game, keep backups outside the product folder, and install EDHM's
assets and EDUP's files using their own instructions. Download the ready-named
x64 [d3d11_edhm.dll](https://github.com/Fenris159/EDHM_2DMigoto/releases/latest/download/d3d11_edhm.dll)
from our latest stable release. It contains the same bytes as our ordinary
`d3d11.dll`; no special runtime variant is required.
Use this layout in the active Odyssey product folder:

```text
EliteDangerous64.exe
d3d11.dll             EDUP's DLL
d3d11_edhm.dll        our release's ready-named EDUP asset
d3dcompiler_47.dll    EDHM's/Microsoft's existing redistributable
d3dx.ini             EDHM's root configuration
EDHM-ini/            EDHM settings and themes
ShaderFixes/          EDHM replacement shaders
edvr.ini             EDUP shared configuration
edvr-flat.ini        EDUP flat-profile configuration, if present
```

When updating our runtime in this arrangement, replace `d3d11_edhm.dll` and
keep EDUP's `d3d11.dll` in place. Preserve EDUP's companion files and EDHM's
shader/theme assets. Restart after replacing a DLL.

For installer/updater integration, read the permanent
[latest stable manifest](https://github.com/Fenris159/EDHM_2DMigoto/releases/latest/download/edup-runtime.json),
then fetch its tag-pinned `download_url` and verify `sha256` and `size_bytes`.
The [EDUP vendor documentation](https://github.com/Fenris159/EDHM_2DMigoto/tree/main/vendor/edup-runtime)
describes the schema and the repository mirror. Publishing this source does not
by itself configure an EDUP updater to consume it.

### 2. Tell EDUP which DLL to load

In the existing `[advanced]` section of **`edvr.ini`**, set:

```ini
[advanced]
real_dll = d3d11_edhm.dll
```

EDUP 0.22.1 shares this value with the flat profile. If `edvr-flat.ini` has its
own `real_dll`, that entry takes precedence for flat play; `real_dll=none`
disables the chain for that profile. Remove an unintended flat override or
give it the same DLL name. Keep your other EDUP settings.

Choose AA/upscaling and VR settings through EDUP's own configuration and
hardware requirements. The settings here establish the loader arrangement.
They do not turn on a particular temporal engine.

### 3. Configure the EDHM runtime

Edit the existing sections in the root **`d3dx.ini`**:

```ini
[System]
load_library_redirect = 0
allow_platform_update = 1

[Device]
upscaling = 0
```

Leave `proxy_d3d11` empty/unset for this two-DLL arrangement. That option selects
a backend below our DLL; pointing it back at EDUP would create a reverse link.
`allow_platform_update=1` preserves the modern D3D11 interfaces used by EDUP.
Our legacy `upscaling=0` setting leaves EDUP's separate AA/upscaling engine in
charge of resolution processing.

Keep EDHM's existing shader parameters, includes and theme settings, including
its normal `ini_params` slot. Keep `auto_refresh_file_to_monitor` enabled for
live EDHM theme changes.

On Linux, retain the native-proxy setup described in
[Linux, Wine & Proton](Linux-Wine-and-Proton). EDUP owns the game-local
`d3d11.dll`; Proton supplies the lower D3D11/DXGI implementation from its prefix.

### 4. Optional: hide refresh/reload messages

To hide the custom `> Reloaded config` confirmation, add this to the existing
**root `d3dx.ini` `[Logging]` section**:

```ini
[Logging]
show_reload_message = 0
```

This hides the successful confirmation for manual and automatic config reloads.
The reload still applies settings and updates GPU constants, and its completion
remains in `d3d11_log.txt` when logging is enabled. The default is `1` (visible).

To hide warning/notice overlays and their warning beep as well, use the separate
option:

```ini
show_warnings = 0
```

The key is **`show_warnings`**, plural. `show_warning=0` is unrecognized and
leaves the default enabled. The warning option alone leaves informational
reload confirmations visible.

Put these keys in the root file's existing section: these Logging options are
read before included INIs load. Avoid adding a duplicate `[Logging]` section.
Installing the new DLL requires restarting; subsequent changes to these keys
can use the configured EDHM reload key.

## Potential performance benefits

Our [off-game comparison against original 3Dmigoto 1.4.9](https://github.com/Fenris159/EDHM_2DMigoto/blob/main/docs/develop-vs-original-3dmigoto.md)
measured the earlier 0.1.4-beta.1 runtime in isolated EDHM-like workloads:

| Workload | Observed result | Potential value alongside EDUP |
| --- | --- | --- |
| Changing HUD-like reference + draw, actual DLL, Windows WARP | 28.7% lower CPU submission cost | More CPU headroom for additional rendering work |
| Same HUD-like workload, AMD RADV + Proton/DXVK | 30.0% lower CPU submission cost | Less driver/submission work in that workload |
| Native HUD resource-view trace | 65 extra SRV creations avoided | Fewer view-creation operations |

Those savings may help when the combined stack is limited by CPU/submission
work. **Combined EDUP performance has not been measured.** These results are
not FPS or VRAM measurements, and stable passive references cost more in the
same comparison. Read the full report for the raw data, uncertainty intervals
and workload limits. EDUP's own upscaling choices and GPU requirements remain
separate from these runtime measurements.

## Tested scope and shared interfaces

| Evidence | What it establishes |
| --- | --- |
| Native Windows/MSVC/WARP checks, x64 and Win32 | Both creation APIs, early/lazy loading, repeated calls, combined proxy policies and safe fallback |
| Official EDUP 0.22.1, native x64 startup check | The repaired inner DLL lets EDUP attach its device and activate its Present callback; the old fork build selected the chain but left EDUP inactive |
| Rendered-notification and GPU readback checks | The quiet setting hides the green confirmation while reload data and logging remain intact; warnings remain independently controllable |
| Published stable 0.1.7 DLL beneath official EDUP 0.22.1 and 0.22.2 on AMD/Proton 11.0/DXVK | Off-game quiet-reload checks keep EDUP's chain/Present path active, apply the new GPU values, retain the reload log, and hide the confirmation pixels |
| Published stable 0.1.8 DLL and renamed EDUP asset | All nine assets, four checksums, PE version, source ancestry, package notices and matching PDB GUID/age were verified. Exact published bytes pass off-game AMD/Proton flow/controls checks through both Present APIs and quiet reload beneath official EDUP 0.22.1/0.22.2 |
| 0.1.6 native shutdown checks, x64 and Win32; official EDUP 0.22.2 on x64 | Real buffer/view release after registry destruction is safe; the actual product callback also completes after CRT teardown. Published 0.1.5 crashes in the matching late-callback control. These are off-game checks, not a live-game shutdown certification |
| 0.1.8 product-DLL Present/Present1 proxy checks, x64 and Win32 | A separate proxy suppresses native D3D11 Present; GPU readback verifies pre/post work, hotkeys, timed preset transitions and reload. Zero-draw frames, failed/test presents, repeated buffer reads, foreign threads, secondary chains, normal Present recovery and recreation are covered. The 0.1.7 control reproduces starved commands |
| 0.1.7 real D3D12 WARP swap-chain checks, x64 and Win32 | HWND, legacy and composition chains keep `IDXGISwapChain4`, native dimensions and buffer count despite D3D11 overrides; CoreWindow errors keep the native HRESULT without the false DX12 notice; further D3D11 creations retain resource tracking |
| Issue #52 reporter's RX 9070 XT / EDUP 0.22.2-13 test with their modified 0.1.5 build | The reporter observed working XeFG and EDHM colors with the patch incorporated into 0.1.7; this is external evidence rather than an in-game test of our published binary |
| External tester's report about the earlier repaired build | The user relayed that EDUP and EDHM were working together in-game |

The automated EDUP startup/quiet checks disable temporal AA to isolate loading
and state handling. They do not certify every AA engine, physical NVIDIA/Intel
GPU, VR headset, live-game transition, or additional injector combination.
Both DLLs still touch shared D3D11 device/context, shader/resource and swap-chain
interfaces. The repaired forwarding route preserves the two layers; it does
not remove every shared hook.

## Post-release follow-up

[PR #58](https://github.com/Fenris159/EDHM_2DMigoto/pull/58) narrows forwarding
suppression to its own swap-chain wrapper for the next patch. It addresses a
multi-device overlap case where a secondary proxy call can suppress an
independent primary frame using an unchanged Present API. This follow-up is
outside the immutable 0.1.8 release; the ordinary EDUP startup and frame-action
checks above remain the tested scope.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| XeSS Frame Generation fails with `IDXGISwapChain4` / `0x80004002` / initialization `-17` | Use 0.1.7 or newer, which leaves EDUP's D3D12 helper swap chains unwrapped. Select the engine through EDUP's own supported configuration and hardware requirements |
| EDHM colors work with XeFG but hotkeys, presets, add-ons or reload stop | Use 0.1.8 or newer for the outer-Present frame-action repair. Static draw-time colors alone do not prove that per-frame commands are running |
| EDHM colors work, EDUP/F8 does not | Use the repaired runtime; confirm EDUP owns `d3d11.dll`, the renamed inner file exists, `real_dll` names it, and a flat override is not disabling it |
| IniParams notice still appears | Check the plural key, root `[Logging]` section and the loaded DLL/config path in `d3d11_log.txt` |
| Reload confirmation appears during ship transitions | The message records a reload; the timing alone does not identify its trigger. Check the file-watcher log entry below and the reload-key bindings |
| Unexpected extra DLL in the chain | Review `proxy_d3d11` and old backups. On Windows the runtime can try `original_d3d11.dll` as a legacy backend; keep unintended backups outside the product directory |
| Crash while quitting with resources retained by another DLL | Use 0.1.6 or newer for the resource-registry lifetime repair. Keep the matching symbols ZIP and crash dump if a failure remains |
| EDUP is lost after a mod update/uninstall | Recheck which project owns each filename and follow EDUP's installation/removal instructions |

The runtime reloads on its reload key, once during initialization, and when the
configured theme signal file's timestamp changes. This log line identifies the
watched-file path:

```text
auto_refresh_file_to_monitor changed - scheduling ReloadConfig
```

No direct EDHM reload request was found in EDUP 0.22.1's source. The tester's
specific transition trigger remains unconfirmed without their log. Use
`show_reload_message=0` to quiet the confirmation while retaining theme refresh.
For startup diagnostics, keep `[Logging] enabled=1`, `calls=0`, and `debug=0`.

## Sources and reproducible evidence

- [EDUP 0.22.1 manual chain installation](https://github.com/characterecho-sean/ed-unofficial-patch/blob/v0.22.1/docs/manual-install.md#running-alongside-edhm-by-hand)
- [EDUP shared/flat chain selection](https://github.com/characterecho-sean/ed-unofficial-patch/blob/v0.22.1/src/common/real_dll_choice.h)
- [Proxy repair and review, PR #44](https://github.com/Fenris159/EDHM_2DMigoto/pull/44)
- [D3D12 helper compatibility, issue #52](https://github.com/Fenris159/EDHM_2DMigoto/issues/52)
- [XeFG frame-action repair, PR #56](https://github.com/Fenris159/EDHM_2DMigoto/pull/56)
- [Frame-action diagnosis, architecture and test limits](https://github.com/Fenris159/EDHM_2DMigoto/blob/main/docs/edup-proxy-frame-actions.md)
- [D3D12 policy and test limits](https://github.com/Fenris159/EDHM_2DMigoto/blob/main/docs/d3d12-helper-swap-chains.md)
- [Resource-registry shutdown repair, PR #49](https://github.com/Fenris159/EDHM_2DMigoto/pull/49)
- [Shutdown lifetime contract and limits](https://github.com/Fenris159/EDHM_2DMigoto/blob/main/docs/resource-registry-shutdown.md)
- [Reload control and rendered-output checks, PR #45](https://github.com/Fenris159/EDHM_2DMigoto/pull/45)
- [Source assessment and configuration](https://github.com/Fenris159/EDHM_2DMigoto/blob/main/docs/ed-unofficial-patch-compatibility.md)
- [CPU/resource comparison and raw evidence](https://github.com/Fenris159/EDHM_2DMigoto/blob/main/docs/develop-vs-original-3dmigoto.md)
