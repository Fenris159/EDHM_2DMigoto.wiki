# Branches & Upstream

## Branch model

```text
xxmi/master  ──ff──►  xxmi-base  ──selective port──►  develop  ──release──►  main
                      (full XXMI)                      (slim EDHM)          (stable)
                                                           │
                                                           └──► linux-compatibility
                                                                (Wine/Proton staging
                                                                 + prereleases)
```

| Branch | Role |
|--------|------|
| **`xxmi-base`** | Clean fast-forward mirror of SpectrumQT XXMI. **No EDHM patches.** |
| **`develop`** | Daily work, EDHM compatibility, **pre-releases** (`vX.Y.Z-beta.N`) |
| **`linux-compatibility`** | Wine/Proton and Flatpak integration work; optional **pre-releases** (`vX.Y.Z-alpha.N`) before merging back |
| **`main`** | Stable **releases** (`vX.Y.Z`) after merge from develop |

Do **not** commit EDHM-only fixes on `xxmi-base`.

`linux-compatibility` uses the same slim source tree as `develop`; it is not a
second upstream mirror and does not contain a different Linux binary format.
Its builds are the same Windows x64 DLL with Wine-aware runtime behavior.

## Remotes (local / CI)

| Name | URL | Push |
|------|-----|------|
| `origin` | this repo | yes |
| `xxmi` | `https://github.com/SpectrumQT/XXMI-Libs-Package.git` | **no** (`no_push`) |
| `3dmigoto` | `https://github.com/bo3b/3Dmigoto.git` | **no** |

## Keep `xxmi-base` current

### GitHub Actions

**Actions → Update xxmi-base → Run workflow** (also Mon/Thu schedule on default branch).

- Fast-forwards `xxmi-base` to SpectrumQT `master`
- Does not touch `develop` / `main`
- Optional force if the mirror was polluted

### CLI

```powershell
.\scripts\fetch-upstream.ps1 -UpdateBase -PushBase -ShowNew
```

```powershell
git fetch xxmi --tags
git fetch . xxmi/master:xxmi-base
git push origin xxmi-base
```

## Porting into develop

```powershell
git fetch origin
git log --oneline develop..origin/xxmi-base
git log -p --reverse develop..origin/xxmi-base -- DirectX11/
git switch develop
git cherry-pick <sha>
```

Prefer cherry-pick or manual port over blind merges once EDHM patches diverge.  
Port general runtime fixes into `develop`. Keep Linux-specific work focused on
`linux-compatibility`, then merge or cherry-pick it back after review.

Classic comparison for “EDHM used to work on old 3Dmigoto”:

```powershell
git fetch 3dmigoto master
git diff 3dmigoto/master develop -- DirectX11/
```

## Related

- [Releasing & CI](Releasing-and-CI)
- [Compatibility Notes](Compatibility-Notes)
- [Linux, Wine & Proton](Linux-Wine-and-Proton)
