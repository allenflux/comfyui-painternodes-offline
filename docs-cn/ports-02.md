# ComfyUI-PainterNodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Painter Qwen Image 2.1](#node-11) | `PainterQwenImage21` | 7 / 0 | `CONDITIONING` · `LATENT` |
| [Painter Qwen Image Edit](#node-12) | `PainterQwenImageEdit` | 5 / 3 | `CONDITIONING` · `LATENT` |
| [Painter Audio Upload](#node-13) | `PainterAudioUpload` | 3 / 0 | `AUDIO` |
| [Painter Audio Mask](#node-14) | `PainterAudioMask` | 2 / 0 | `MASK` |
| [Painter Audio Cut](#node-15) | `PainterAudioCut` | 6 / 0 | `AUDIO` · `INT` |
| [PainterFLF2V](#node-16) | `PainterFLF2V` | 8 / 4 | `CONDITIONING` · `LATENT` |
| [PainterI2V](#node-17) | `PainterI2V` | 8 / 2 | `CONDITIONING` · `LATENT` |
| [PainterI2VAdvanced](#node-18) | `PainterI2VAdvanced` | 10 / 2 | `CONDITIONING` · `LATENT` |
| [Painter Frame Extractor](#node-19) | `PainterFrameExtractor` | 3 / 0 | `IMAGE` · `INT` |
| [PainterImageFromBatch](#node-20) | `PainterImageFromBatch` | 4 / 0 | `IMAGE` |

<a name="node-11"></a>

### Painter Qwen Image 2.1

工作流标识 `PainterQwenImage21`　·　菜单 `advanced/conditioning`

```mermaid
flowchart LR
    N["Painter Qwen Image 2.1"]
    A["clip · CLIP<br/>vae · VAE<br/>prompt · STRING<br/>images · COMFY_AUTOGROW_V3<br/>另有 3 项"] -->|必填| N
    N -->|输出| Z["positive · CONDITIONING<br/>negative · CONDITIONING<br/>latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `prompt` | `STRING` | 文本 |
| 必填 | `images` | `COMFY_AUTOGROW_V3` | — |
| 必填 | `width` | `INT` | 32 ～ 4096 |
| 必填 | `height` | `INT` | 32 ～ 4096 |
| 必填 | `batch_size` | `INT` | 1 ～ 64 |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `negative` | `CONDITIONING` | 条件数据 |
| 输出 3 | `latent` | `LATENT` | 潜空间样本 |

<a name="node-12"></a>

### Painter Qwen Image Edit

工作流标识 `PainterQwenImageEdit`　·　菜单 `advanced/conditioning`

```mermaid
flowchart LR
    N["Painter Qwen Image Edit"]
    A["clip · CLIP<br/>prompt · STRING<br/>batch_size · INT<br/>width · INT<br/>另有 1 项"] -->|必填| N
    B["vae · VAE<br/>image0_mask · MASK<br/>images · COMFY_AUTOGROW_V3"] -->|可选| N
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
| 可选 | `image0_mask` | `MASK` | 遮罩 |
| 可选 | `images` | `COMFY_AUTOGROW_V3` | — |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `negative` | `CONDITIONING` | 条件数据 |
| 输出 3 | `latent` | `LATENT` | 潜空间样本 |

<a name="node-13"></a>

### Painter Audio Upload

工作流标识 `PainterAudioUpload`　·　菜单 `audio/input`

```mermaid
flowchart LR
    N["Painter Audio Upload"]
    A["audio_filename · STRING<br/>trim_start · FLOAT<br/>trim_end · FLOAT"] -->|必填| N
    N -->|输出| Z["audio · AUDIO"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `audio_filename` | `STRING` | 文本 |
| 必填 | `trim_start` | `FLOAT` | 0.0 ～ 99999.0 |
| 必填 | `trim_end` | `FLOAT` | -1.0 ～ 99999.0 |
| 输出 1 | `audio` | `AUDIO` | 音频 |

<a name="node-14"></a>

### Painter Audio Mask

工作流标识 `PainterAudioMask`　·　菜单 `audio/mask`

```mermaid
flowchart LR
    N["Painter Audio Mask"]
    A["mask_points · STRING<br/>duration · FLOAT"] -->|必填| N
    N -->|输出| Z["mask · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask_points` | `STRING` | 文本 |
| 必填 | `duration` | `FLOAT` | 0.1 ～ 1000.0 |
| 输出 1 | `mask` | `MASK` | 遮罩 |

<a name="node-15"></a>

### Painter Audio Cut

工作流标识 `PainterAudioCut`　·　菜单 `audio/processing`

```mermaid
flowchart LR
    N["Painter Audio Cut"]
    A["audio · AUDIO<br/>frame_rate · FLOAT<br/>head_silence_frames · INT<br/>start_frame · INT<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["trimmed_audio · AUDIO<br/>total_frame · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `audio` | `AUDIO` | 音频 |
| 必填 | `frame_rate` | `FLOAT` | 1.0 ～ 120.0 |
| 必填 | `head_silence_frames` | `INT` | 0 ～ 1000 |
| 必填 | `start_frame` | `INT` | 0 ～ 999999 |
| 必填 | `end_frame` | `INT` | 1 ～ 999999 |
| 必填 | `tail_silence_frames` | `INT` | 0 ～ 1000 |
| 输出 1 | `trimmed_audio` | `AUDIO` | 音频 |
| 输出 2 | `total_frame` | `INT` | 整数 |

<a name="node-16"></a>

### PainterFLF2V

工作流标识 `PainterFLF2V`　·　菜单 `conditioning/video_models`

```mermaid
flowchart LR
    N["PainterFLF2V"]
    A["positive · CONDITIONING<br/>negative · CONDITIONING<br/>vae · VAE<br/>width · INT<br/>另有 4 项"] -->|必填| N
    B["clip_vision_start_image · CLIP_VISION_OUTPUT<br/>clip_vision_end_image · CLIP_VISION_OUTPUT<br/>start_image · IMAGE<br/>end_image · IMAGE"] -->|可选| N
    N -->|输出| Z["positive · CONDITIONING<br/>negative · CONDITIONING<br/>latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `width` | `INT` | 16 ～ 4096 |
| 必填 | `height` | `INT` | 16 ～ 4096 |
| 必填 | `length` | `INT` | 1 ～ 4096 |
| 必填 | `batch_size` | `INT` | 1 ～ 4096 |
| 必填 | `motion_amplitude` | `FLOAT` | 1.0 ～ 2.0 |
| 可选 | `clip_vision_start_image` | `CLIP_VISION_OUTPUT` | — |
| 可选 | `clip_vision_end_image` | `CLIP_VISION_OUTPUT` | — |
| 可选 | `start_image` | `IMAGE` | 图像批次 |
| 可选 | `end_image` | `IMAGE` | 图像批次 |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `negative` | `CONDITIONING` | 条件数据 |
| 输出 3 | `latent` | `LATENT` | 潜空间样本 |

<a name="node-17"></a>

### PainterI2V

工作流标识 `PainterI2V`　·　菜单 `conditioning/video_models`

```mermaid
flowchart LR
    N["PainterI2V"]
    A["positive · CONDITIONING<br/>negative · CONDITIONING<br/>vae · VAE<br/>width · INT<br/>另有 4 项"] -->|必填| N
    B["clip_vision_output · CLIP_VISION_OUTPUT<br/>start_image · IMAGE"] -->|可选| N
    N -->|输出| Z["positive · CONDITIONING<br/>negative · CONDITIONING<br/>latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `width` | `INT` | 16 ～ 4096 |
| 必填 | `height` | `INT` | 16 ～ 4096 |
| 必填 | `length` | `INT` | 1 ～ 4096 |
| 必填 | `batch_size` | `INT` | 1 ～ 4096 |
| 必填 | `motion_amplitude` | `FLOAT` | 1.0 ～ 2.0 |
| 可选 | `clip_vision_output` | `CLIP_VISION_OUTPUT` | — |
| 可选 | `start_image` | `IMAGE` | 图像批次 |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `negative` | `CONDITIONING` | 条件数据 |
| 输出 3 | `latent` | `LATENT` | 潜空间样本 |

<a name="node-18"></a>

### PainterI2VAdvanced

工作流标识 `PainterI2VAdvanced`　·　菜单 `conditioning/video_models`

```mermaid
flowchart LR
    N["PainterI2VAdvanced"]
    A["positive · CONDITIONING<br/>negative · CONDITIONING<br/>vae · VAE<br/>width · INT<br/>另有 6 项"] -->|必填| N
    B["clip_vision · CLIP_VISION_OUTPUT<br/>start_image · IMAGE"] -->|可选| N
    N -->|输出| Z["high_positive · CONDITIONING<br/>high_negative · CONDITIONING<br/>low_positive · CONDITIONING<br/>low_negative · CONDITIONING<br/>另有 1 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `width` | `INT` | 16 ～ 4096 |
| 必填 | `height` | `INT` | 16 ～ 4096 |
| 必填 | `length` | `INT` | 1 ～ 4096 |
| 必填 | `batch_size` | `INT` | 1 ～ 4096 |
| 必填 | `motion_amplitude` | `FLOAT` | 1.0 ～ 2.0 |
| 必填 | `color_protect` | `BOOLEAN` | 布尔值 |
| 必填 | `correct_strength` | `FLOAT` | 0.0 ～ 0.3 |
| 可选 | `clip_vision` | `CLIP_VISION_OUTPUT` | — |
| 可选 | `start_image` | `IMAGE` | 图像批次 |
| 输出 1 | `high_positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `high_negative` | `CONDITIONING` | 条件数据 |
| 输出 3 | `low_positive` | `CONDITIONING` | 条件数据 |
| 输出 4 | `low_negative` | `CONDITIONING` | 条件数据 |
| 输出 5 | `latent` | `LATENT` | 潜空间样本 |

<a name="node-19"></a>

### Painter Frame Extractor

工作流标识 `PainterFrameExtractor`　·　菜单 `image/batch`

```mermaid
flowchart LR
    N["Painter Frame Extractor"]
    A["image · IMAGE<br/>image1_idx · INT<br/>image2_idx · INT"] -->|必填| N
    N -->|输出| Z["start_image · IMAGE<br/>end_image · IMAGE<br/>image1 · IMAGE<br/>image2 · IMAGE<br/>另有 2 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `image1_idx` | `INT` | 0 ～ 99999 |
| 必填 | `image2_idx` | `INT` | 0 ～ 99999 |
| 输出 1 | `start_image` | `IMAGE` | 图像批次 |
| 输出 2 | `end_image` | `IMAGE` | 图像批次 |
| 输出 3 | `image1` | `IMAGE` | 图像批次 |
| 输出 4 | `image2` | `IMAGE` | 图像批次 |
| 输出 5 | `image1_idx` | `INT` | 整数 |
| 输出 6 | `image2_idx` | `INT` | 整数 |

<a name="node-20"></a>

### PainterImageFromBatch

工作流标识 `PainterImageFromBatch`　·　菜单 `image/batch`

```mermaid
flowchart LR
    N["PainterImageFromBatch"]
    A["image · IMAGE<br/>start_from · COMBO<br/>start_frame · INT<br/>frame_count · INT"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `start_from` | `COMBO` | 下拉选项 |
| 必填 | `start_frame` | `INT` | -4095 ～ 4095 |
| 必填 | `frame_count` | `INT` | 1 ～ 4096 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)
