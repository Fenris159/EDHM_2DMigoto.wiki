# Branches & Upstream

## Branch model

```text
xxmi/master  ──ff──►  xxmi-base  ──selective port──►  develop  ──release──►  main
                      (full XXMI)                      (slim EDHM)          (ship)
```

| Branch | Role |
|--------|------|
| **`xxmi-base`** | Clean fast-forward mirror of SpectrumQT XXMI. **No EDHM patches.** |
| **`develop`** | Daily work, EDHM compatibility, **pre-releases** (`vX.Y.Z-beta.N`) |
| **`main`** | Stable **releases** (`vX.Y.Z`) after merge from develop |

Do **not** commit EDHM-only fixes on `xxmi-base`.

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
Classic comparison for “EDHM used to work on old 3Dmigoto”:

```powershell
git fetch 3dmigoto master
git diff 3dmigoto/master develop -- DirectX11/
```

## Related

- [Releasing & CI](Releasing-and-CI)
- [Compatibility Notes](Compatibility-Notes)
