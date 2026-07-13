# ShaderFixes & Overrides

How 3Dmigoto/2Dmigoto replaces shaders and selects textures — the core of EDHM.

---

## ShaderFixes folder

Configured by:

```ini
[Rendering]
override_directory = ShaderFixes
```

### File naming

```text
<16-hex-hash>-<stage>.txt
```

| Stage suffix | Meaning |
|--------------|---------|
| `-ps` | Pixel shader |
| `-vs` | Vertex shader |
| `-hs` / `-ds` / `-gs` / `-cs` | Hull / domain / geometry / compute |

Examples from EDHM: `35aac13bbb1540de-ps.txt`, `2b6f1cbdea446333-vs.txt`.

While hunting you may also see sidecars such as:

| Pattern | Meaning |
|---------|---------|
| `*.workingasm` | In-progress assembly |
| `*.unencoded` | Intermediate dump |
| `*_replace.txt` | HLSL / replace export (also often under **`ShaderCache/`** when `export_hlsl` is enabled) |

Content for shipping EDHM fixes is usually **DXBC assembly** `.txt`. EDHM assembly relies on:

```ini
assemble_signature_comments = 1
disassemble_undecipherable_custom_data = 1
patch_assembly_cb_offsets = 1
ini_params = 120
stereo_params = -1
```

Shaders sample **IniParams** as texture `t120` (float4 rows for constants / filter indices).

---

## ShaderOverride sections

Attach logic when a shader hash is bound:

```ini
[ShaderOverride-MyHud]
hash = a0d3dd801a049909
x1 = o0
checktextureoverride = ps-t0
```

| Mechanism | Role |
|-----------|------|
| Command list keys | Assign IniParams, run lists, skip draws (`handling=skip`) |
| `checktextureoverride` | Evaluate TextureOverrides for a slot (e.g. `ps-t0`, `ps-t5`, `ib`) so `filter_index` / command lists fire |
| Conditions | `if` / `endif` against constants |
| Presets | Switch groups of overrides |

`allow_duplicate_hash = true|overrule` allows multiple sections to share a hash (mods / scripts).

---

## TextureOverride sections

### 1. Exact hash

```ini
[TextureOverride-Icon]
hash = 9e6d211b
filter_index = 5
```

### 2. Fuzzy match (no hash)

Match by resource description — heavily used by EDHM for **render targets**:

```ini
[TextureOverride-RTInfoPanel-Upper]
match_type = Texture2D
match_width = < height * 470 / 100
match_bind_flags = +render_target
match_priority = 1
filter_index = 2
```

Common fuzzy fields: `match_type`, `match_width` / `match_height` (expressions), `match_bind_flags`, `match_misc_flags`, `match_priority`.

### 3. Hash + draw context

Same buffer hash, different draws:

```ini
[TextureOverride-ib-1ba0d140-DMG1]
hash = 1ba0d140
match_index_count = 1224
filter_index = 162
```

Also: `match_first_index`, `match_vertex_count`, `match_instance_count`, …

---

## `filter_index` and colour logic

1. A TextureOverride match produces a **filter_index** (float).  
2. ShaderOverrides / command lists / assembly use that (and IniParams) to choose colours.  
3. If **multiple** matches exist, the **highest priority** match’s `filter_index` wins (list order / `match_priority`).

### Classic vs XXMI matching (EDHM_2DMigoto)

| Mode | Behaviour |
|------|-----------|
| **Classic (default here)** | If **any hash** TextureOverride matches, **fuzzy matches are not applied** for that lookup |
| **XXMI dual-match** | Hash **and** fuzzy can both apply → can change which `filter_index` wins |

EDHM was authored for classic behaviour. Opt into XXMI dual-match only if needed:

```ini
[Rendering]
fuzzy_match_alongside_hash = 1
```

---

## Custom resources & command lists

Advanced ini language (3Dmigoto + XXMI) supports:

- Creating/copying resources (`Resource… = …`)
- `run = CommandListName`
- Built-in lists (e.g. unbind all RTs)
- XXMI: **resource pools**, UTF-8 namespaces, buffer region ops, `store`, etc.

EDHM Advanced.ini / 3rdPartyMods use subsets of this for special effects.

---

## Includes and scale

EDHM loads **hundreds** of TextureOverrides via includes (`35aac.ini`, etc.). If includes fail to load at startup, HUD colour selection collapses → “missing” shaders/textures. See [Compatibility Notes](Compatibility-Notes).

---

## Related

- [Shader Hunting](Shader-Hunting)
- [Configuration Reference](Configuration-Reference)
- [EDHM Integration](EDHM-Integration)
