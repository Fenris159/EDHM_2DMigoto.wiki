# Advanced Hunting & Export (optional)

> **This is not required for normal EDHM play or for shipping themes.**  
> Stock EDHM leaves most export options at **`0`**. The settings below are for **advanced shader hunting**, reverse-engineering, and building a **more complete dump** of what the game submits to D3D11.

Use them on a **dev profile** (e.g. temporarily raise values in root `d3dx.ini`, or keep a private local override). Disk use can grow quickly (hundreds of megabytes to multi‑GB under `ShaderCache/`).

> A previous Elite/XXMI station-load crash was observed while
> `export_hlsl=3` was enabled. This does not prove every export will crash, but
> it is sufficient reason not to use level 3 as a default hunting profile.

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

Normal EDHM_2DMigoto baseline (safe for play):

```ini
[Rendering]
override_directory = ShaderFixes
cache_directory = ShaderCache
storage_directory = ShaderFromGame
cache_shaders = 0
export_fixed = 0
export_shaders = 0
export_hlsl = 0
dump_usage = 0
```

### `export_hlsl` — automatic HLSL capture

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

Start at level `1`. Escalate to `2` or `3` only when the additional assembly
output is necessary:

```ini
[Rendering]
export_hlsl = 1
```

Level `3` decompiles and recompiles the most data and creates the highest
shader-compiler load. Do not use it as a general gameplay profile. Expect many
files under **`ShaderCache/`** at every level.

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

Older EDHM configs may set **`dump_usage = 1`**. Enable it only when marking
shaders and correlating usage; the current normal template keeps it at `0` to
avoid an unnecessary growing file during play.

---

## Hunting-time dumps vs export

| Mechanism | When | Typical output |
|-----------|------|----------------|
| **Mark** keys (`marking_actions`) | You mark a selected shader/buffer | Files into **`ShaderFixes`** (`asm` / `hlsl` / `clipboard` / `regex` …) |
| **`export_hlsl` / `export_shaders` / `export_fixed`** | Continuous while the option is on | Flood of files under **`ShaderCache`** (and related) |
| **Frame analysis** (`analyse_frame`) | One-shot dump of a frame | Separate analysis package (see [Frame Analysis](Frame-Analysis)) |

For a controlled export workflow:

1. Enable hunting (`Dev-full` or `hunting=1`).  
2. Start with `export_hlsl = 1`.
3. Reproduce one narrow scene so the relevant shaders are seen.
4. Increase to `2` or `3` only if original/recompiled assembly is required.
5. Use mark keys for the specific effects you will edit into **`ShaderFixes`**.
6. Run frame analysis separately only if shader export is insufficient.
7. **Turn export and `dump_usage` back to `0`** before normal play.
8. Commit only intentional `ShaderFixes` / ini changes — never dump your private experimental tree into the public EDHM_2DMigoto repo.

Suggested advanced block (local only):

```ini
[Rendering]
; --- advanced hunting dump (local/dev only) ---
export_hlsl = 1
; export_hlsl = 2          ; add original ASM only when needed
; export_hlsl = 3          ; highest load; add recompiled ASM only when needed
; export_shaders = 1       ; optional additional pipeline dump
; export_fixed = 1          ; if you rely on autofix pipeline
; cache_shaders = 1         ; optional after fixes stabilize
; dump_usage = 1           ; only while correlating marked shaders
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

- Prefer a **separate** `d3dx.ini` profile or gitignored local patch for exports.
- Delete or archive **`ShaderCache`** between big hunting sessions.  
- Do not leave any export mode or `dump_usage=1` on for daily flying.
- Avoid `export_hlsl=3` while entering a busy station or changing locations;
  that was the known Elite/XXMI crash reproduction class.
- Frame analysis dumps are orthogonal and also large; use sparingly ([Frame Analysis](Frame-Analysis)).

---

## Related

- [Shader Hunting](Shader-Hunting) — keys, modes, DevMode  
- [ShaderFixes & Overrides](ShaderFixes-and-Overrides) — how fixes apply  
- [Configuration Reference](Configuration-Reference) — full section overview  
- [Troubleshooting](Troubleshooting)
