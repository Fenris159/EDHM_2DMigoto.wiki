# Vendor Cache & Releases

## Two distribution paths

| Path | Role |
|------|------|
| **GitHub Releases** | **Source of truth** for published `d3d11.dll` + checksums |
| **`vendor/edhm-runtime/`** | Convenience mirror in-git (updated by the same Release workflow) |

Do **not** hand-edit the vendor folder. Run **Actions → Release**.

## `vendor/edhm-runtime/` layout

| File | Meaning |
|------|---------|
| `d3d11.dll` | Built DLL (**Git LFS**) |
| `d3d11.dll.sha256` | Checksum |
| `VERSION` | SemVer without `v` |
| `SOURCE_TAG` | e.g. `v0.1.0-beta.1` |
| `CHANNEL` | `release` or `prerelease` |
| `RELEASE_URL` | GitHub Release page |

Until the first successful non-draft release, metadata may say `unreleased` / `none` and no DLL is present.

## Recommended EDHM packaging pin

```text
repo: Fenris159/EDHM_2DMigoto
tag:  v0.1.0   # or v0.1.0-beta.N for testing
sha256: <from release asset or vendor/edhm-runtime/d3d11.dll.sha256>
```

1. Download release asset **or** copy vendor DLL after verifying hash.  
2. Keep EDHM’s `d3dcompiler_47.dll` from Microsoft / EDHM package.  

## Clone with LFS

```powershell
git lfs install
git clone https://github.com/Fenris159/EDHM_2DMigoto.git
```

## Related

- [Releasing & CI](Releasing-and-CI)
- [Getting Started](Getting-Started)
