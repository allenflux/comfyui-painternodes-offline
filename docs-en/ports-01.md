# PainterNodes · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Painter V2AV](#node-1) | `PainterV2AV` | 10 / 0 | `LATENT` |
| [Painter Sigmas Graph](#node-2) | `PainterSigmasGraph` | 3 / 0 | `SIGMAS` |
| [Painter H3 Size Settings](#node-3) | `PainterSizeSettings` | 3 / 0 | `INT` |
| [Painter Resize Images](#node-4) | `PainterResizeImages` | 2 / 0 | `IMAGE` · `INT` |
| [Painter Text Overlay](#node-5) | `PainterTextOverlay` | 6 / 0 | `IMAGE` |
| [Minimax H3 Latent Upscaler (3D)](#node-6) | `PainterMinimaxH3LatentUpscaler` | 6 / 0 | `LATENT` |
| [Painter VRAM](#node-7) | `PainterVRAM` | 5 / 1 | `*` · `FLOAT` |
| [VideoInfoLoaded](#node-8) | `VideoInfoLoaded` | 1 / 0 | `FLOAT` · `INT` |
| [VideoInfoSource](#node-9) | `VideoInfoSource` | 1 / 0 | `FLOAT` · `INT` |
| [Painter Flux Image Edit](#node-10) | `PainterFluxImageEdit` | 5 / 3 | `CONDITIONING` · `LATENT` |

<a name="node-1"></a>

### Painter V2AV

Workflow ID `PainterV2AV` · Menu `Painter/LTXV`

![Painter V2AV · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `video_vae` | `VAE` | VAE |
| Required | `audio_vae` | `VAE` | VAE |
| Required | `image` | `IMAGE` | Image batch |
| Required | `video` | `IMAGE` | Image batch |
| Required | `width` | `INT` | 64 to 16384 |
| Required | `height` | `INT` | 64 to 16384 |
| Required | `frames_number` | `INT` | 1 to 1000 |
| Required | `frame_rate` | `FLOAT` | 1.0 to 1000.0 |
| Required | `strength` | `FLOAT` | 0.0 to 1.0 |
| Required | `batch_size` | `INT` | 1 to 4096 |
| Output 1 | `audio_latent` | `LATENT` | Latent samples |
| Output 2 | `video_latent` | `LATENT` | Latent samples |

<a name="node-2"></a>

### Painter Sigmas Graph

Workflow ID `PainterSigmasGraph` · Menu `Painter/Sigmas`

![Painter Sigmas Graph · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `steps` | `INT` | 1 to 1000 |
| Required | `start_step` | `INT` | 0 to 1000 |
| Required | `graph_data` | `STRING` | Text |
| Output 1 | `sigmas` | `SIGMAS` | Sigma schedule |

<a name="node-3"></a>

### Painter H3 Size Settings

Workflow ID `PainterSizeSettings` · Menu `Painter/Utils`

![Painter H3 Size Settings · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `aspect_ratio` | `COMBO` | Dropdown |
| Required | `resolution` | `COMBO` | Dropdown |
| Required | `duration` | `FLOAT` | 0.1 to 120.0 |
| Output 1 | `width` | `INT` | Integer |
| Output 2 | `height` | `INT` | Integer |
| Output 3 | `num_frames` | `INT` | Integer |

<a name="node-4"></a>

### Painter Resize Images

Workflow ID `PainterResizeImages` · Menu `Painter/Utils`

![Painter Resize Images · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `long_edge` | `INT` | 1 to 8192 |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `width` | `INT` | Integer |
| Output 3 | `height` | `INT` | Integer |

<a name="node-5"></a>

### Painter Text Overlay

Workflow ID `PainterTextOverlay` · Menu `PainterNodes`

![Painter Text Overlay · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `text` | `STRING` | Text |
| Required | `x_margin` | `INT` | 0 to 8192 |
| Required | `y_margin` | `INT` | 0 to 8192 |
| Required | `font_size` | `INT` | 8 to 256 |
| Required | `font_color` | `COLOR` | — |
| Output 1 | `image` | `IMAGE` | Image batch |

<a name="node-6"></a>

### Minimax H3 Latent Upscaler (3D)

Workflow ID `PainterMinimaxH3LatentUpscaler` · Menu `PainterNodes/latent`

![Minimax H3 Latent Upscaler (3D) · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latent` | `LATENT` | Latent samples |
| Required | `model_name` | `COMBO` | Dropdown |
| Required | `width` | `INT` | 16 to 16384 |
| Required | `height` | `INT` | 16 to 16384 |
| Required | `device` | `COMBO` | `cuda` / `cpu` |
| Required | `precision` | `COMBO` | `fp32` / `fp16` / `bf16` |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-7"></a>

### Painter VRAM

Workflow ID `PainterVRAM` · Menu `VRAM`

![Painter VRAM · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `reserved` | `FLOAT` | -2.0 to 64.0 |
| Required | `mode` | `COMBO` | `manual` / `auto` |
| Required | `clean_gpu_before` | `BOOLEAN` | Boolean |
| Required | `auto_max` | `FLOAT` | 0.0 to 64.0 |
| Required | `seed` | `INT` | Integer |
| Optional | `anything` | `*` | Wildcard |
| Output 1 | `output` | `*` | Wildcard |
| Output 2 | `reserved_gb` | `FLOAT` | Float |

This node can serve as a workflow output.

<a name="node-8"></a>

### VideoInfoLoaded

Workflow ID `VideoInfoLoaded` · Menu `VideoInfo`

![VideoInfoLoaded · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `video` | `VHS_VIDEOINFO` | — |
| Output 1 | `fps🟢` | `FLOAT` | Float |
| Output 2 | `Frame_count🟢` | `INT` | Integer |
| Output 3 | `width🟢` | `INT` | Integer |
| Output 4 | `height🟢` | `INT` | Integer |

<a name="node-9"></a>

### VideoInfoSource

Workflow ID `VideoInfoSource` · Menu `VideoInfo`

![VideoInfoSource · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `video` | `VHS_VIDEOINFO` | — |
| Output 1 | `fps🟡` | `FLOAT` | Float |
| Output 2 | `Frame_count🟡` | `INT` | Integer |
| Output 3 | `width🟡` | `INT` | Integer |
| Output 4 | `height🟡` | `INT` | Integer |

<a name="node-10"></a>

### Painter Flux Image Edit

Workflow ID `PainterFluxImageEdit` · Menu `advanced/conditioning`

![Painter Flux Image Edit · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip` | `CLIP` | Text encoder |
| Required | `prompt` | `STRING` | Text |
| Required | `batch_size` | `INT` | 1 to 64 |
| Required | `width` | `INT` | 512 to 4096 |
| Required | `height` | `INT` | 512 to 4096 |
| Optional | `vae` | `VAE` | VAE |
| Optional | `image_0_mask` | `MASK` | Mask |
| Optional | `images` | `COMFY_AUTOGROW_V3` | — |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `negative` | `CONDITIONING` | Conditioning |
| Output 3 | `latent` | `LATENT` | Latent samples |

[Node index](nodes.md) · [Next](ports-02.md)
