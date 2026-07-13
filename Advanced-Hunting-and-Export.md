# Advanced Hunting & Export (optional)

> **This is not required for normal EDHM play or for shipping themes.**  
> Stock EDHM leaves most export options at **`0`**. The settings below are for **advanced shader hunting**, reverse-engineering, and building a **more complete dump** of what the game submits to D3D11.

Use them on a **dev profile** (e.g. temporarily raise values in root `d3dx.ini`, or keep a private local override). Disk use can grow quickly (hundreds of megabytes to multi‑GB under `ShaderCache/`).

Sources: XXMI/3Dmigoto `d3dx.ini` comments ([bo3b/3Dmigoto](https://github.com/bo3b/3Dmigoto), [XXMI-Libs-Package](https://github.com/SpectrumQT/XXMI-Libs-Package)).

---

## Directories involved

| Config key | Default folder | Role |
|------------|----------------|------|
| `override_directory` | `ShaderFixes` | **Your fixes** — edited replacements the runtime loads |
| `cache_directory` | `ShaderCache` | Auto-written dumps / compiled cache (often huge while hunting) |
| `storage_directory` | `ShaderFromGame` | Game-compiled (non-binary) shader text; may not exist until something is stored |

Shipping EDHM keeps the real fixes in **`ShaderFixes/`** (often a junction). Export folders are **working space**.

---

## Export knobs under `[Rendering]`

Stock EDHM-style baseline (safe for play):

```ini
[Rendering]
override_directory = ShaderFixes
cache_directory = ShaderCache
storage_directory = ShaderFromGame
cache_shaders = 0
export_fixed = 0
export_shaders = 0
export_hlsl = 0
dump_usage = 1
```

### `export_hlsl` — fullest automatic HLSL capture

From the 3Dmigoto template:

```text
; save all shaders seen as HLSL code, autofixed or not.
; 1 = HLSL only
; 2 = HLSL + OriginalASM
; 3 = HLSL + OriginalASM + RecompiledASM
export_hlsl = 0
```

| Value | What you get |
|-------|----------------|
| **0** | Off (stock EDHM / normal play) |
| **1** | HLSL decompile of shaders as they are seen |
| **2** | HLSL **plus** original assembly |
| **3** | **Most complete automatic dump**: HLSL + original ASM + recompiled ASM |

**Advanced recommendation for deep hunting:** temporarily set:

```ini
[Rendering]
export_hlsl = 3
```

Expect many files under **`ShaderCache/`** (and related dumps). Clear `ShaderCache` when changing export modes if you want a clean slate (see template notes about not tampering with existing `*_replace.*` in fixes).

### `export_shaders`

```text
; save all shaders sent to DX11 as ASM, or as HLSL text files if compiled by game.
export_shaders = 0
```

| Value | Role |
|-------|------|
| **0** | Off |
| **1** (typical “on”) | Dump shaders the game submits (ASM for binary shaders; HLSL when the game compiles from text) |

Complements `export_hlsl` for pipeline visibility.

### `export_fixed`

```text
; save all autofixed shaders as HLSL
export_fixed = 0
```

Useful when automatic “fixes” are applied on newly read shaders; existing `*_replace.txt` / `*_replace.bin` under fixes are **not** overwritten by that automatic pipeline (per template).

### `cache_shaders`

```text
; cache all compiled .txt shaders into .bin (reduces load stalls)
cache_shaders = 0
```

| Value | Role |
|-------|------|
| **0** | Stock EDHM — always assemble/compile from text when needed |
| **1** | Write `.bin` cache for faster reloads of fixed shaders |

Advanced: enable while iterating fixes; delete `ShaderCache` after changing assemble options (`assemble_signature_comments`, `patch_assembly_cb_offsets`, etc.).

### `dump_usage`

```text
; stores a ShaderUsage.txt file on any marking button press.
dump_usage = 0
```

EDHM often ships with **`dump_usage = 1`**, which maintains **`ShaderUsage.txt`** in the product folder (large over time). Useful for hunting correlation; safe to leave on if disk allows.

---

## Hunting-time dumps vs export

| Mechanism | When | Typical output |
|-----------|------|----------------|
| **Mark** keys (`marking_actions`) | You mark a selected shader/buffer | Files into **`ShaderFixes`** (`asm` / `hlsl` / `clipboard` / `regex` …) |
| **`export_hlsl` / `export_shaders` / `export_fixed`** | Continuous while the option is on | Flood of files under **`ShaderCache`** (and related) |
| **Frame analysis** (`analyse_frame`) | One-shot dump of a frame | Separate analysis package (see [Frame Analysis](Frame-Analysis)) |

For a **robust complete dump** workflow (advanced):

1. Enable hunting (`Dev-full` or `hunting=1`).  
2. Set `export_hlsl = 3` (and optionally `export_shaders = 1`).  
3. Play through the scenes you care about so shaders are *seen*.  
4. Use mark keys for the specific effects you will edit into **`ShaderFixes`**.  
5. Optionally run frame analysis on a frozen frame.  
6. **Turn export back to 0** for normal play.  
7. Commit only intentional `ShaderFixes` / ini changes — never dump your private experimental tree into the public EDHM_2DMigoto repo.

Suggested advanced block (local only):

```ini
[Rendering]
; --- advanced hunting dump (local/dev only) ---
export_hlsl = 3
export_shaders = 1
; export_fixed = 1          ; if you rely on autofix pipeline
; cache_shaders = 1         ; optional after fixes stabilize
dump_usage = 1
assemble_signature_comments = 1
disassemble_undecipherable_custom_data = 1
patch_assembly_cb_offsets = 1
```

Keep EDHM’s:

```ini
shader_hash = 3dmigoto
ini_params = 120
stereo_params = -1
override_directory = ShaderFixes
```

---

## Sidecar file types you may see

| Pattern | Where | Meaning |
|---------|--------|---------|
| `<hash>-ps.txt` / `-vs.txt` | `ShaderFixes` | Shipping assembly fix |
| `*_replace.txt` / `*_replace.bin` | `ShaderFixes` or `ShaderCache` | Replace / HLSL export artifacts |
| `*.workingasm` | `ShaderFixes` | In-progress assembly work |
| `*.unencoded` | dumps | Intermediate disasm form |
| `ShaderUsage.txt` | product root | Usage log when `dump_usage` is on |

Existing `*_replace.*` under fixes are treated carefully by automatic pipelines (template: not casually overwritten). Prefer deliberate mark → edit → `reload_fixes`.

---

## Disk & performance tips

- Prefer a **separate** `d3dx.ini` profile or gitignored local patch for export=`3`.  
- Delete or archive **`ShaderCache`** between big hunting sessions.  
- Do not leave `export_hlsl=3` on for daily flying — extra I/O and disk growth.  
- Frame analysis dumps are orthogonal and also large; use sparingly ([Frame Analysis](Frame-Analysis)).

---

## Related

- [Shader Hunting](Shader-Hunting) — keys, modes, DevMode  
- [ShaderFixes & Overrides](ShaderFixes-and-Overrides) — how fixes apply  
- [Configuration Reference](Configuration-Reference) — full section overview  
- [Troubleshooting](Troubleshooting)
