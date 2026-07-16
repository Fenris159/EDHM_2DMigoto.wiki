# Frame Analysis

Frame analysis dumps DirectX state and resource contents for one (or more) frames — the heavy debugging tool next to hunting.

> Frame analysis is not a normal-play feature. It can stall Elite, consume large
> amounts of memory and disk, and expose experimental deferred-context paths.
> Use short captures from a reproducible scene.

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
| Legacy view format | `mono`, `stereo` | Inherited naming; does not restore NVIDIA 3D Vision |

Options can also be set per ShaderOverride for targeted dumps.

## High-risk options

| Option | Risk |
|--------|------|
| `dds` | Can require hundreds of gigabytes and a long capture time |
| `hold` | Continues capturing frames while held; disk use grows rapidly |
| `dump_on_unmap` / `dump_on_update` | Captures high-frequency CPU resource updates and can create very large dumps |
| `deferred_ctx_immediate` | Explicitly not thread-safe; potential to crash, especially with changing render targets/textures |
| `deferred_ctx_accurate` | Holds copies of all selected deferred-context resources and can exhaust memory |

Prefer a narrow `dump = ...` command in a specific `ShaderOverride` over
globally enabling deferred-context dumping.

## Output

Large on-disk footprint under the analysis path (see log / `d3dx.ini` for path). Use short captures.

## Workflow

1. Reproduce the frame (menu, HUD state).  
2. Start with only the resource types needed for the question.
3. Press the analysis hotkey once.
4. Wait for the capture to finish before changing scenes or closing the game.
5. Inspect dumps and correlate them with hunting hashes.
6. Restore the normal profile after capture.

Continuous shader export is separate from frame analysis. A previous
Elite/XXMI station-load crash was observed with `export_hlsl=3`; keep export
settings at `0` unless performing a controlled shader export. See
[Advanced Hunting & Export](Advanced-Hunting-and-Export).

## Related

- [Shader Hunting](Shader-Hunting)
- [Advanced Hunting & Export](Advanced-Hunting-and-Export) — continuous shader export (`export_hlsl`, etc.)
- [Troubleshooting](Troubleshooting)
