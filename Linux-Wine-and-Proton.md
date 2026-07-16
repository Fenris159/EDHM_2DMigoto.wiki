# Linux, Wine, and Proton

EDHM_2DMigoto does not have a native Linux build. Elite Dangerous runs the
same Windows x64 `d3d11.dll` through Wine or Proton.

The expected D3D11 chain is:

```text
EliteDangerous64.exe
  -> EDHM_2DMigoto d3d11.dll beside the game
  -> the D3D11 implementation supplied by Wine/Proton (normally DXVK)
  -> Vulkan driver
```

Do not replace EDHM's `d3d11.dll` with a copy of DXVK. Proton already supplies
DXVK through its compatibility prefix.

## On this page

- [Quick configuration](#quick-configuration)
- [Distribution examples](#distribution-examples)
- [Standalone Wine](#standalone-wine-and-the-frontier-launcher)
- [Recommended `d3dx.ini`](#linux-safe-edhm-configuration)
- [Flatpak Steam](#flatpak-steam)
- [Confirm that the DLL loaded](#confirm-that-the-dll-loaded)
- [Performance settings](#performance-and-diagnostic-settings)

## Quick configuration

For an existing Elite installation that already launches through Proton:

1. In Steam, open **Elite Dangerous -> Properties -> Installed Files ->
   Browse**.
2. Open `Products/elite-dangerous-odyssey-64/`.
3. Install EDHM's `d3d11.dll`, `d3dcompiler_47.dll`, `d3dx.ini`,
   `EDHM-ini/`, and `ShaderFixes/` beside `EliteDangerous64.exe`.
4. Set this launch option:

   ```text
   WINEDLLOVERRIDES="d3d11=n,b;d3dcompiler_47=n,b" %command%
   ```

5. Keep `wine_compat = -1`, launch Elite, and confirm the Wine compatibility
   report in `d3d11_log.txt`.

Do not add a copied DXVK `d3d11.dll`, `proxy_d3d11`, or initialization delay
unless a specific log result requires one.

## Supported baseline

The standard setup uses:

- A current Proton or Wine environment that can already launch unmodified
  Elite Dangerous.
- The Windows x64 EDHM files beside `EliteDangerous64.exe`.
- A native DLL override so Wine loads EDHM's local `d3d11.dll`.
- `wine_compat = -1` or no explicit `wine_compat` setting.
- Physical `EDHM-ini/` and `ShaderFixes/` directories when Flatpak Steam cannot
  read an external EDHM-UI symlink target.

The runtime has no Linux GPU-vendor branch. AMD and NVIDIA both use the same
Wine/Proton path; the Vulkan driver and DXVK installation determine graphics
support. NVIDIA 3D Vision stereo is not part of 2Dmigoto, and EDHM keeps
`stereo_params = -1`.

## Before installing the DLL

1. Launch unmodified Elite Dangerous successfully with the Proton/Wine version
   you intend to keep using.
2. Confirm the distribution's Vulkan driver is working. If `vulkaninfo` is
   installed, `vulkaninfo --summary` should complete without a loader or device
   error.
3. Keep the distribution's matching 64-bit and 32-bit Vulkan userspace
   packages installed for the active GPU.
4. Prefer a Linux-native filesystem for the Steam library. Shared NTFS/exFAT
   libraries can add case-sensitivity, ownership, symlink, and shader-cache
   problems unrelated to EDHM.
5. Back up the existing EDHM `d3d11.dll` before replacing it.

## Install location

Use Steam's **Browse installed files** action and open:

```text
Elite Dangerous/Products/elite-dangerous-odyssey-64/
```

The active files must be beside the game executable:

```text
elite-dangerous-odyssey-64/
|-- EliteDangerous64.exe
|-- d3d11.dll
|-- d3dcompiler_47.dll
|-- d3dx.ini
|-- EDHM-ini/
`-- ShaderFixes/
```

For a normal Steam library this is usually under
`steamapps/common/Elite Dangerous/Products/`. Do not install only beside the
Frontier launcher, and do not place EDHM DLLs in a Linux system library
directory.

## Steam Proton

Set this in Elite Dangerous **Properties -> Launch Options**:

```text
WINEDLLOVERRIDES="d3d11=n,b;d3dcompiler_47=n,b" %command%
```

The `d3d11` override is required so Wine loads the local EDHM wrapper before
the prefix's D3D11 implementation. The `d3dcompiler_47` override keeps EDHM's
compiler DLL available for shader assembly.

Do not install EDHM's DLL inside:

```text
<library>/steamapps/compatdata/<appid>/pfx/
```

That is Proton's managed compatibility prefix. EDHM belongs in the game
product folder beside `EliteDangerous64.exe`.

Do not add these Proton options:

```text
PROTON_USE_WINED3D=1
PROTON_NO_D3D11=1
```

`PROTON_USE_WINED3D` replaces DXVK with the OpenGL renderer.
`PROTON_NO_D3D11` disables the API Elite and EDHM require.

## Distribution examples

The EDHM DLL and launch option are the same on every distribution. Only the
Steam package, library location, and sandbox rules differ.

Always prefer Steam's **Browse installed files** action over assuming a path.
For any Steam library, the product folder is below:

```text
<library>/steamapps/common/Elite Dangerous/Products/elite-dangerous-odyssey-64/
```

### SteamOS / Steam Deck

1. Switch to Desktop Mode.
2. Use the Steam client to browse Elite's installed files.
3. Install EDHM in the Odyssey product folder.
4. Set the standard `WINEDLLOVERRIDES` launch option.
5. Return to Gaming Mode and launch normally.

An internal-storage path often resembles:

```text
/home/deck/.local/share/Steam/steamapps/common/Elite Dangerous/Products/elite-dangerous-odyssey-64/
```

MicroSD and additional-library paths vary. Do not disable SteamOS's read-only
system or install a separate system Wine/DXVK just for EDHM; Steam already
manages Proton.

### Bazzite

Bazzite includes Steam and Proton. Use the bundled Steam installation and the
same launch option as SteamOS:

```text
WINEDLLOVERRIDES="d3d11=n,b;d3dcompiler_47=n,b" %command%
```

Use **Browse installed files** because Bazzite desktop, handheld, and custom
library layouts can differ. Do not layer Wine or DXVK packages into the
immutable base image for this DLL. If a separately installed Flatpak Steam is
being used, follow the [Flatpak section](#flatpak-steam).

### Ubuntu, Debian, Linux Mint, and Pop!_OS

For a native Steam package, the default library commonly resolves through one
of these locations:

```text
~/.local/share/Steam/steamapps/common/
~/.steam/steam/steamapps/common/
```

Install into the active library shown by Steam and use the standard launch
option. If Steam was installed from Flatpak instead of a native package, its
game data is normally under:

```text
~/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/common/
```

Use the Flatpak instructions when EDHM-UI files live outside that sandbox.

### Fedora, Nobara, and Fedora Atomic desktops

Check whether Flatpak Steam is installed:

```bash
flatpak info com.valvesoftware.Steam
```

- If both native and Flatpak Steam are installed, use **Browse installed
  files** from the Steam client that actually launches Elite to identify the
  active library.
- Native/RPM Steam: use the normal Steam library and standard launch option.
- Flatpak Steam: use the Flatpak paths and permissions below.
- Bazzite: use its bundled Steam unless you intentionally installed another
  Steam package.

Do not mix files between native and Flatpak Steam libraries. A DLL installed
under one library cannot affect a game launched from the other.

### Arch Linux, Manjaro, and EndeavourOS

Native Steam normally uses:

```text
~/.local/share/Steam/
```

`~/.steam/root` or `~/.steam/steam` may point to the same installation. Elite
still lives below the selected library's `steamapps/common/` directory. Apply
the standard launch option and keep the distribution's matching 64-bit and
32-bit Vulkan userspace packages installed for the active GPU.

If Steam is installed from Flatpak, ignore the native paths and use the
Flatpak section.

### Custom or secondary Steam libraries

Libraries on `/mnt`, `/media`, `/run/media`, or another disk use the same
relative layout:

```text
<custom-library>/steamapps/common/Elite Dangerous/Products/elite-dangerous-odyssey-64/
```

Native Steam only needs normal Unix ownership and permissions. Flatpak Steam
must also have sandbox access to the library mount and to any external
EDHM-UI-managed symlink targets.

For an external Flatpak Steam library, the game library needs read-write
access because Steam updates it:

```bash
STEAM_LIBRARY="/mnt/Games/SteamLibrary"
flatpak override --user \
  --filesystem="$STEAM_LIBRARY" \
  com.valvesoftware.Steam
```

This is separate from the read-only permission used for an external EDHM-UI
shader/config target.

## Standalone Wine and the Frontier launcher

Use one dedicated 64-bit prefix and install DXVK into that same prefix. Apply
the DLL override to the environment that starts the launcher:

```bash
export WINEPREFIX="$HOME/.wine-elite"
export WINEDLLOVERRIDES="d3d11=n,b;d3dcompiler_47=n,b"
wine /path/to/EDLaunch.exe
```

`WINEARCH=win64` is only needed when creating a new prefix. Do not change the
architecture of an existing prefix.

An equivalent launcher script is:

```bash
#!/usr/bin/env bash
set -e

export WINEPREFIX="$HOME/.wine-elite"
export WINEDLLOVERRIDES="d3d11=n,b;d3dcompiler_47=n,b"

exec wine "/path/to/EDLaunch.exe"
```

Adjust only the launcher path. The EDHM runtime files still belong beside
`EliteDangerous64.exe`, not beside the shell script or only beside
`EDLaunch.exe`.

For standalone Wine, verify that both the launcher and game use the same
`WINEPREFIX`. Installing DXVK into one prefix and launching Elite from another
will break the D3D11 chain.

## Automatic Wine compatibility profile

The runtime detects Wine primarily through `ntdll!wine_get_version`. Proton is
identified when Wine is present and `STEAM_COMPAT_DATA_PATH` is available.
Environment variables provide a secondary Wine detection path.

The default is:

```ini
[System]
wine_compat = -1
```

`-1` means automatic. When Wine or Proton is detected, the runtime changes only
these effective settings:

| Setting | Effective value | Reason |
|---------|-----------------|--------|
| `load_library_redirect` | `0` | Allows the prefix/system D3D11 implementation to load without redirecting back to EDHM |
| `check_foreground_window` | `0` | Avoids unreliable foreground-window checks under Wine |

The profile does not add initialization delays, install DXVK, modify the Wine
prefix, or create Flatpak permissions.

To disable the profile while diagnosing a regression:

```ini
[System]
wine_compat = 0
```

To force it for a controlled test:

```ini
[System]
wine_compat = 1
```

Leave `proxy_d3d11` unset for normal Windows, Wine, Proton, DXVK, and ReShade
setups. It is a legacy advanced option for explicitly chaining another D3D11
wrapper, not part of the standard EDHM installation.

## Linux-safe EDHM configuration

Merge these values into the existing sections in EDHM's `d3dx.ini`. Do not
paste a second copy of a section that already exists.

```ini
[Hunting]
hunting = 0

[System]
wine_compat = -1
skip_early_includes_load = 0
auto_refresh_file_to_monitor = EDHM-ini/ThemeSettings.json
dll_initialization_delay = 0
config_initialization_delay = 0
; Leave proxy_d3d11 unset.

[Rendering]
shader_hash = 3dmigoto
override_directory = ShaderFixes
cache_directory = ShaderCache
cache_shaders = 0
stereo_params = -1
ini_params = 120
export_fixed = 0
export_shaders = 0
export_hlsl = 0
dump_usage = 0

[Logging]
enabled = 1
calls = 0
debug = 0
max_size_mb = 32
unbuffered = 0
crash = 0
show_warnings = 1
```

The template may still show Windows-oriented values such as
`load_library_redirect = 2` and `check_foreground_window = 1`. Automatic Wine
mode overrides those values in memory; users do not need a separate Linux
copy of `d3dx.ini`.

## Flatpak Steam

Flatpak Steam runs inside a filesystem sandbox. A symbolic link can appear
beside `EliteDangerous64.exe` while its real target remains outside the
sandbox. In that case the DLL can load successfully but EDHM cannot read
`EDHM-ini/` or `ShaderFixes/`.

Confirm that this is the Steam package being used:

```bash
flatpak info com.valvesoftware.Steam
```

Its default Elite product path commonly resembles:

```text
~/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/common/Elite Dangerous/Products/elite-dangerous-odyssey-64/
```

Use Steam's **Browse installed files** action if the game is in another
library.

Use one of these methods.

### Method 1: physical directories (recommended)

Install real directories directly in the Odyssey product folder:

```text
elite-dangerous-odyssey-64/
|-- EDHM-ini/
`-- ShaderFixes/
```

Verify that they are directories rather than links:

```bash
GAME_DIR="/absolute/path/to/elite-dangerous-odyssey-64"
test -d "$GAME_DIR/EDHM-ini" && ! test -L "$GAME_DIR/EDHM-ini"
test -d "$GAME_DIR/ShaderFixes" && ! test -L "$GAME_DIR/ShaderFixes"
```

Steam already has access to its active game library. This method avoids an
additional EDHM filesystem permission, but EDHM-UI must continue synchronizing
theme and shader changes into the physical directories.

### Method 2: grant access to the real link target

Resolve both links:

```bash
GAME_DIR="/absolute/path/to/elite-dangerous-odyssey-64"
readlink -f "$GAME_DIR/EDHM-ini"
readlink -f "$GAME_DIR/ShaderFixes"
```

Choose the narrowest parent containing the resolved targets and grant Flatpak
Steam read-only access:

```bash
TARGET_PARENT="/absolute/path/to/EDHM-UI-managed-files"
flatpak override --user \
  --filesystem="$TARGET_PARENT:ro" \
  com.valvesoftware.Steam
```

Grant the resolved host path, not the symlink path in the game directory.
Completely exit and restart Steam afterward.

An explicit path is also required when the target is inside another
application's `~/.var/app/<app-id>/` data. Flatpak does not expose other
applications' private data by default. Avoid broad `--filesystem=home` or
`--filesystem=host` permissions; EDHM only needs the actual target directory.

Review the saved override:

```bash
flatpak override --user --show com.valvesoftware.Steam
```

To remove only the EDHM target permission later:

```bash
flatpak override --user \
  --nofilesystem="$TARGET_PARENT" \
  com.valvesoftware.Steam
```

Do not use `flatpak override --reset` unless you intend to remove every custom
override for Steam.

### Flatseal GUI alternative

Flatseal can manage the same permission graphically:

1. Open Flatseal and select **Steam**.
2. Find **Filesystem** permissions.
3. Add the resolved EDHM-UI target parent directory under custom/other files.
4. Append `:ro` to the path for read-only access.
5. Fully exit and restart Steam.

The CLI method is easier to reproduce in support reports because the exact
path appears in `flatpak override --show`.

The Flatpak permission and `WINEDLLOVERRIDES` solve different problems:

- Filesystem access makes EDHM's INI and shader files readable.
- The DLL override makes Wine load EDHM's local `d3d11.dll`.

### Complete Flatpak example

For Elite in an external Steam library with EDHM-UI storing its live files in
another directory:

```bash
STEAM_LIBRARY="/mnt/Games/SteamLibrary"
EDHM_TARGET="$HOME/.var/app/<edhm-ui-app-id>/data/EDHM"

flatpak override --user \
  --filesystem="$STEAM_LIBRARY" \
  --filesystem="$EDHM_TARGET:ro" \
  com.valvesoftware.Steam

flatpak override --user --show com.valvesoftware.Steam
```

Replace the placeholders with the real paths returned by Steam and
`readlink -f`. Omit the Steam library permission when Elite uses Flatpak
Steam's default internal library.

## Confirm that the DLL loaded

Keep `[Logging] enabled = 1`, launch the game, then inspect
`d3d11_log.txt` beside `d3d11.dll`.

The host compatibility report should contain lines similar to:

```text
=== EDHM_2DMigoto host compatibility report ===
  Platform: Proton (Wine ...)
  wine_compat ini: -1 (-1=auto 0=off 1=on)
  wine_compat profile applied: yes
  load_library_redirect = 0
  check_foreground_window = 0
  WINEDLLOVERRIDES: ...
  Flatpak sandbox: detected (...) or not detected in process environment
```

The report also records the loaded EDHM DLL path and game process path.
Flatpak detection is best-effort; filesystem symptoms and resolved paths remain
authoritative.

### No `d3d11_log.txt`

Check:

1. `[Logging] enabled = 1`.
2. The product folder is writable.
3. `d3d11.dll` is beside `EliteDangerous64.exe`.
4. The Proton/Wine launch environment contains the DLL override.
5. The game is not starting from a different product directory.

For Proton-level diagnostics, temporarily add `PROTON_LOG=1` before the
existing launch option. Proton writes a `steam-<appid>.log` file to the
configured Proton log directory, normally the user's home directory.

Example:

```text
PROTON_LOG=1 WINEDLLOVERRIDES="d3d11=n,b;d3dcompiler_47=n,b" %command%
```

### Log exists but the HUD remains orange

This normally means the DLL loaded but EDHM's configuration or shader files
did not.

Look for:

```text
Recursive include path "..." unavailable
Shader override directory is inaccessible
```

The current runtime reports these access failures and can continue launching
Elite without the unavailable replacements. The expected degraded result is
the original orange HUD, not a fully working theme.

For Flatpak Steam, recheck the physical-directory install or the permission on
the resolved symlink target.

### Game fails before the menu

Read the final chain-loading lines in `d3d11_log.txt`. Do not add renamed DXVK
DLLs, proxy wrappers, or arbitrary initialization delays unless the log points
to a specific need.

An SELinux or AppArmor denial naming an EDHM-UI executable concerns that UI
process. It may prevent the UI from updating files, but by itself it does not
prove that Elite failed to load `d3d11.dll`. Use the EDHM and Proton logs to
separate the two processes.

## Performance and diagnostic settings

For normal play:

```ini
hunting = 0
export_hlsl = 0
export_shaders = 0
export_fixed = 0
dump_usage = 0
debug = 0
```

`export_hlsl = 3`, global frame analysis, and verbose logging can produce heavy
CPU, memory, and disk activity. A previous Elite/XXMI station-load crash was
observed while `export_hlsl = 3` was active. Use advanced export modes only for
short controlled captures.

## Primary references

- [Valve Proton runtime options](https://github.com/ValveSoftware/Proton#runtime-config-options)
- [Flatpak sandbox permissions](https://docs.flatpak.org/en/latest/sandbox-permissions.html)
- [`flatpak override` command reference](https://docs.flatpak.org/en/latest/flatpak-command-reference.html#flatpak-override)
- [Steam Deck Desktop Mode support](https://help.steampowered.com/en/faqs/view/69E3-14AF-9764-4C28)
- [Bazzite documentation](https://docs.bazzite.gg/)
- [ArchWiki Steam directory structure](https://wiki.archlinux.org/title/Steam#Directory_structure)
- [Flatseal on Flathub](https://flathub.org/apps/com.github.tchx84.Flatseal)
- [Repository Linux compatibility guide](https://github.com/Fenris159/EDHM_2DMigoto/blob/linux-compatibility/docs/linux-wine-compat.md)
- [Wine compatibility implementation](https://github.com/Fenris159/EDHM_2DMigoto/blob/linux-compatibility/DirectX11/WineCompat.cpp)

## Related

- [Getting Started](Getting-Started)
- [Configuration Reference](Configuration-Reference)
- [Logging & Diagnostic Reports](Logging-and-Diagnostic-Reports)
- [Troubleshooting](Troubleshooting)
