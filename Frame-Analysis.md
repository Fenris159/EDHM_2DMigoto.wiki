# Frame Analysis

Frame analysis dumps DirectX state and resource contents for one (or more) frames — the heavy debugging tool next to hunting.

## Enable

```ini
[Hunting]
analyse_frame = no_modifiers VK_F8
; analyse_options = dump_rt dump_tex dump_cb dump_vb dump_ib buf txt
```

Default template binds **F8**. Options are space-separated.

## Common `analyse_options`

| Option group | Examples | Purpose |
|--------------|----------|---------|
| What to dump | `dump_rt`, `dump_depth`, `dump_tex`, `dump_cb`, `dump_vb`, `dump_ib` | Select resource types |
| 2D format | `jpg` / `jps`, `dds` | Image output style |
| Buffers | `buf`, `txt` | Binary vs text dumps |
| Stereo-era | `stereo` | Mostly N/A on 2Dmigoto |

Options can also be set per ShaderOverride for targeted dumps.

## Output

Large on-disk footprint under the analysis path (see log / `d3dx.ini` for path). Use short captures.

## Workflow

1. Reproduce the frame (menu, HUD state).  
2. Press analyse hotkey.  
3. Inspect dumps + correlate with hunting hashes.  
4. Author ShaderFixes / TextureOverrides.

## Related

- [Shader Hunting](Shader-Hunting)
- [Advanced Hunting & Export](Advanced-Hunting-and-Export) — continuous shader export (`export_hlsl`, etc.)
- [Troubleshooting](Troubleshooting)
