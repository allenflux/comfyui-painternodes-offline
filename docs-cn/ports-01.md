# ComfyUI-PainterNodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `PainterV2AV`　·　菜单 `Painter/LTXV`

```mermaid
flowchart LR
    N["Painter V2AV"]
    A["video_vae · VAE<br/>audio_vae · VAE<br/>image · IMAGE<br/>video · IMAGE<br/>另有 6 项"] -->|必填| N
    N -->|输出| Z["audio_latent · LATENT<br/>video_latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `video_vae` | `VAE` | 图像编解码器 |
| 必填 | `audio_vae` | `VAE` | 图像编解码器 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `video` | `IMAGE` | 图像批次 |
| 必填 | `width` | `INT` | 64 ～ 16384 |
| 必填 | `height` | `INT` | 64 ～ 16384 |
| 必填 | `frames_number` | `INT` | 1 ～ 1000 |
| 必填 | `frame_rate` | `FLOAT` | 1.0 ～ 1000.0 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `batch_size` | `INT` | 1 ～ 4096 |
| 输出 1 | `audio_latent` | `LATENT` | 潜空间样本 |
| 输出 2 | `video_latent` | `LATENT` | 潜空间样本 |

<a name="node-2"></a>

### Painter Sigmas Graph

工作流标识 `PainterSigmasGraph`　·　菜单 `Painter/Sigmas`

```mermaid
flowchart LR
    N["Painter Sigmas Graph"]
    A["steps · INT<br/>start_step · INT<br/>graph_data · STRING"] -->|必填| N
    N -->|输出| Z["sigmas · SIGMAS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `steps` | `INT` | 1 ～ 1000 |
| 必填 | `start_step` | `INT` | 0 ～ 1000 |
| 必填 | `graph_data` | `STRING` | 文本 |
| 输出 1 | `sigmas` | `SIGMAS` | 噪声强度序列 |

<a name="node-3"></a>

### Painter H3 Size Settings

工作流标识 `PainterSizeSettings`　·　菜单 `Painter/Utils`

```mermaid
flowchart LR
    N["Painter H3 Size Settings"]
    A["aspect_ratio · COMBO<br/>resolution · COMBO<br/>duration · FLOAT"] -->|必填| N
    N -->|输出| Z["width · INT<br/>height · INT<br/>num_frames · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `aspect_ratio` | `COMBO` | 下拉选项 |
| 必填 | `resolution` | `COMBO` | 下拉选项 |
| 必填 | `duration` | `FLOAT` | 0.1 ～ 120.0 |
| 输出 1 | `width` | `INT` | 整数 |
| 输出 2 | `height` | `INT` | 整数 |
| 输出 3 | `num_frames` | `INT` | 整数 |

<a name="node-4"></a>

### Painter Resize Images

工作流标识 `PainterResizeImages`　·　菜单 `Painter/Utils`

```mermaid
flowchart LR
    N["Painter Resize Images"]
    A["images · IMAGE<br/>long_edge · INT"] -->|必填| N
    N -->|输出| Z["image · IMAGE<br/>width · INT<br/>height · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `long_edge` | `INT` | 1 ～ 8192 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `width` | `INT` | 整数 |
| 输出 3 | `height` | `INT` | 整数 |

<a name="node-5"></a>

### Painter Text Overlay

工作流标识 `PainterTextOverlay`　·　菜单 `PainterNodes`

```mermaid
flowchart LR
    N["Painter Text Overlay"]
    A["image · IMAGE<br/>text · STRING<br/>x_margin · INT<br/>y_margin · INT<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["image · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `text` | `STRING` | 文本 |
| 必填 | `x_margin` | `INT` | 0 ～ 8192 |
| 必填 | `y_margin` | `INT` | 0 ～ 8192 |
| 必填 | `font_size` | `INT` | 8 ～ 256 |
| 必填 | `font_color` | `COLOR` | — |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-6"></a>

### Minimax H3 Latent Upscaler (3D)

工作流标识 `PainterMinimaxH3LatentUpscaler`　·　菜单 `PainterNodes/latent`

```mermaid
flowchart LR
    N["Minimax H3 Latent Upscaler (3D)"]
    A["latent · LATENT<br/>model_name · COMBO<br/>width · INT<br/>height · INT<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 必填 | `width` | `INT` | 16 ～ 16384 |
| 必填 | `height` | `INT` | 16 ～ 16384 |
| 必填 | `device` | `COMBO` | `cuda` / `cpu` |
| 必填 | `precision` | `COMBO` | `fp32` / `fp16` / `bf16` |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-7"></a>

### Painter VRAM

工作流标识 `PainterVRAM`　·　菜单 `VRAM`

```mermaid
flowchart LR
    N["Painter VRAM"]
    A["reserved · FLOAT<br/>mode · COMBO<br/>clean_gpu_before · BOOLEAN<br/>auto_max · FLOAT<br/>另有 1 项"] -->|必填| N
    B["anything · *"] -->|可选| N
    N -->|输出| Z["output · *<br/>reserved_gb · FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `reserved` | `FLOAT` | -2.0 ～ 64.0 |
| 必填 | `mode` | `COMBO` | `manual` / `auto` |
| 必填 | `clean_gpu_before` | `BOOLEAN` | 布尔值 |
| 必填 | `auto_max` | `FLOAT` | 0.0 ～ 64.0 |
| 必填 | `seed` | `INT` | 整数 |
| 可选 | `anything` | `*` | 通配类型 |
| 输出 1 | `output` | `*` | 通配类型 |
| 输出 2 | `reserved_gb` | `FLOAT` | 浮点数 |

可作为工作流执行终点。

<a name="node-8"></a>

### VideoInfoLoaded

工作流标识 `VideoInfoLoaded`　·　菜单 `VideoInfo`

```mermaid
flowchart LR
    N["VideoInfoLoaded"]
    A["video · VHS_VIDEOINFO"] -->|必填| N
    N -->|输出| Z["fps · FLOAT<br/>Frame_count · INT<br/>width · INT<br/>height · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `video` | `VHS_VIDEOINFO` | — |
| 输出 1 | `fps🟢` | `FLOAT` | 浮点数 |
| 输出 2 | `Frame_count🟢` | `INT` | 整数 |
| 输出 3 | `width🟢` | `INT` | 整数 |
| 输出 4 | `height🟢` | `INT` | 整数 |

<a name="node-9"></a>

### VideoInfoSource

工作流标识 `VideoInfoSource`　·　菜单 `VideoInfo`

```mermaid
flowchart LR
    N["VideoInfoSource"]
    A["video · VHS_VIDEOINFO"] -->|必填| N
    N -->|输出| Z["fps · FLOAT<br/>Frame_count · INT<br/>width · INT<br/>height · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `video` | `VHS_VIDEOINFO` | — |
| 输出 1 | `fps🟡` | `FLOAT` | 浮点数 |
| 输出 2 | `Frame_count🟡` | `INT` | 整数 |
| 输出 3 | `width🟡` | `INT` | 整数 |
| 输出 4 | `height🟡` | `INT` | 整数 |

<a name="node-10"></a>

### Painter Flux Image Edit

工作流标识 `PainterFluxImageEdit`　·　菜单 `advanced/conditioning`

```mermaid
flowchart LR
    N["Painter Flux Image Edit"]
    A["clip · CLIP<br/>prompt · STRING<br/>batch_size · INT<br/>width · INT<br/>另有 1 项"] -->|必填| N
    B["vae · VAE<br/>image_0_mask · MASK<br/>images · COMFY_AUTOGROW_V3"] -->|可选| N
    N -->|输出| Z["positive · CONDITIONING<br/>negative · CONDITIONING<br/>latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `prompt` | `STRING` | 文本 |
| 必填 | `batch_size` | `INT` | 1 ～ 64 |
| 必填 | `width` | `INT` | 512 ～ 4096 |
| 必填 | `height` | `INT` | 512 ～ 4096 |
| 可选 | `vae` | `VAE` | 图像编解码器 |
| 可选 | `image_0_mask` | `MASK` | 遮罩 |
| 可选 | `images` | `COMFY_AUTOGROW_V3` | — |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `negative` | `CONDITIONING` | 条件数据 |
| 输出 3 | `latent` | `LATENT` | 潜空间样本 |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
