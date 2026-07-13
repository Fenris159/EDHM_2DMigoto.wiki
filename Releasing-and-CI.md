# Releasing & CI

## Version numbers

| Location | Purpose |
|----------|---------|
| **`VERSION`** | Package SemVer (`0.1.0`, `0.1.0-beta.1`) |
| **`version.h`** | DLL file properties (may remain `1.4.5` for EDHM familiarity) |
| **Git tags** | `v0.1.0` · `v0.1.0-beta.1` / `-rc.N` / `-alpha.N` |

Use [Semantic Versioning](https://semver.org/) and [Keep a Changelog](https://keepachangelog.com/).

## Files

| File | Role |
|------|------|
| `CHANGELOG.md` | Full history |
| `CURRENT_RELEASE_NOTES.md` | GitHub Release body (synced from changelog section) |
| `scripts/version.ps1` | Bump / tag / sync notes |

## CI

Workflow: **CI** (`.github/workflows/ci.yml`)

- Triggers: push & PR to `main`, `develop`
- Meta checks: VERSION, CHANGELOG, CURRENT_RELEASE_NOTES, licenses
- Windows MSBuild **Release \| x64** when `EDHM_2DMigoto.sln` exists
- Uploads `d3d11.dll` artifact (14 days)

## Release workflow

**Actions → Release → Run workflow**

| Input | Meaning |
|-------|---------|
| `branch` | `main` → stable · `develop` → pre-release |
| `version_action` | `use-current` / bump-patch / minor / major / prerelease |
| `pre_label` | `beta` / `rc` / `alpha` |
| `create_tag` | Create annotated SemVer tag |
| `draft` | Draft release (skips vendor cache update) |
| `update_vendor_cache` | Commit `vendor/edhm-runtime/` (default true) |

### Outputs

- GitHub Release assets: `d3d11.dll`, zip, `.sha256`
- Optional commit to **`vendor/edhm-runtime/`** (DLL via Git LFS + VERSION / SOURCE_TAG / CHANNEL / RELEASE_URL)

## Local helpers

```powershell
.\scripts\version.ps1 -Action get
.\scripts\version.ps1 -Action bump-patch
.\scripts\version.ps1 -Action bump-prerelease -PreLabel beta
.\scripts\version.ps1 -Action sync-notes
.\scripts\update-vendor-cache.ps1 -DllPath 'x64\Zip Release\d3d11.dll' `
  -Version 0.1.0-beta.1 -Tag v0.1.0-beta.1 -Channel prerelease
```

## Related

- [Vendor Cache & Releases](Vendor-Cache-and-Releases)
- [Getting Started](Getting-Started)
