# Releasing & CI

## Version numbers

| Location | Purpose |
|----------|---------|
| **`VERSION`** | Package SemVer (`0.1.3`, `0.1.3-alpha.5`) |
| **`version.h`** | DLL file properties; keep MAJOR.MINOR.PATCH synchronized with `VERSION` |
| **Git tags** | `v0.1.3` · `v0.1.3-alpha.5` / `-beta.N` / `-rc.N` |

Use [Semantic Versioning](https://semver.org/) and [Keep a Changelog](https://keepachangelog.com/).

## Files

| File | Role |
|------|------|
| `CHANGELOG.md` | Full history |
| `CURRENT_RELEASE_NOTES.md` | GitHub Release body (synced from changelog section) |
| `scripts/version.ps1` | Bump / tag / sync notes |

## CI

Workflow: **CI** (`.github/workflows/ci.yml`)

- Triggers: PRs to `develop`/`main`, pushes to `main`, and manual `workflow_dispatch`
- Meta checks: VERSION, CHANGELOG, CURRENT_RELEASE_NOTES, licenses
- Windows MSBuild **Release \| x64** when `EDHM_2DMigoto.sln` exists
- Uploads `d3d11.dll` artifact (14 days)

CI does not run on every `develop` or `linux-compatibility` commit. Run it
manually when a branch needs a hosted build before merge.

## Release workflow

**Actions → Release → Run workflow**

| Input | Meaning |
|-------|---------|
| `branch` | `main` → stable · `develop` → prerelease |
| `version_action` | `use-current` / bump-patch / minor / major / prerelease |
| `pre_label` | `beta` / `rc` / `alpha` |
| `create_tag` | Create annotated SemVer tag |
| `draft` | Draft release (skips vendor cache update) |
| `update_vendor_cache` | Commit `vendor/edhm-runtime/` on develop; use false for protected main and update through a PR |

GitHub shows two branch controls:

- **Use workflow from** selects the revision of `release.yml` that runs.
- The workflow's **branch** input selects the source that is checked out,
  tagged, built, and updated.

For protected `main`, first prepare stable `VERSION`, changelog and matching
release notes on `develop`, then promote through a checked PR. Run Release with
`use-current` and `update_vendor_cache=false`. Update the exact published DLL
and cache metadata through a follow-up PR to `main`. Keep branch protection
enabled. See the [protected-main procedure](https://github.com/Fenris159/EDHM_2DMigoto/blob/main/docs/releasing.md#stable-releases-with-protected-main).

Tags are repository-wide; never reuse a published tag. The preserved
`linux-compatibility` branch is a historical checkpoint, not a release channel.

### Outputs

- GitHub Release assets: `d3d11.dll`, zip, `.sha256`
- Optional commit to **`vendor/edhm-runtime/`** (DLL via Git LFS + VERSION / SOURCE_TAG / CHANNEL / RELEASE_URL)
- Vendor cache update on the selected release branch

## Local helpers

```powershell
.\scripts\version.ps1 -Action get
.\scripts\version.ps1 -Action bump-patch
.\scripts\version.ps1 -Action bump-prerelease -PreLabel beta
.\scripts\version.ps1 -Action tag -Channel release
.\scripts\version.ps1 -Action tag -Channel prerelease -PreLabel alpha
.\scripts\version.ps1 -Action sync-notes
.\scripts\update-vendor-cache.ps1 -DllPath 'x64\Zip Release\d3d11.dll' `
  -Version 0.1.3-alpha.5 -Tag v0.1.3-alpha.5 -Channel prerelease
```

## Related

- [Vendor Cache & Releases](Vendor-Cache-and-Releases)
- [Getting Started](Getting-Started)
