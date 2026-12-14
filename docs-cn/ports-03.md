# ComfyUI-PainterNodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Painter LTX2V Omni](#node-21) | `PainterLTX2Vomni` | 11 / 5 | `CONDITIONING` · `LATENT` |
| [Painter MiniMax Ref To Video](#node-22) | `PainterMiniMaxRefToVideo` | 8 / 4 | `CONDITIONING` · `LATENT` · `INT` … |
| [Painter MiniMax Ref To Video 2](#node-23) | `PainterMiniMaxRefToVideo2` | 9 / 3 | `CONDITIONING` · `LATENT` · `INT` … |
| [Painter MiniMax Ref To Video 3](#node-24) | `PainterMiniMaxRefToVideo3` | 14 / 3 | `CONDITIONING` · `LATENT` · `STRING` |
| [Painter MiniMax Ref To Video 6](#node-25) | `PainterMiniMaxRefToVideo6` | 14 / 3 | `CONDITIONING` · `LATENT` · `STRING` |
| [Painter Image Concat](#node-26) | `PainterImageConcat` | 3 / 0 | `IMAGE` |

<a name="node-21"></a>

### Painter LTX2V Omni

工作流标识 `PainterLTX2Vomni`　·　菜单 `model/conditioning/ltxv`

```mermaid
flowchart LR
    N["Painter LTX2V Omni"]
    A["positive · CONDITIONING<br/>negative · CONDITIONING<br/>video_vae · VAE<br/>audio_vae · VAE<br/>另有 7 项"] -->|必填| N
    B["start_image · IMAGE<br/>end_image · IMAGE<br/>source_video · IMAGE<br/>reference_image1 · IMAGE<br/>另有 1 项"] -->|可选| N
    N -->|输出| Z["positive · CONDITIONING<br/>negative · CONDITIONING<br/>video_latent · LATENT<br/>audio_latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `video_vae` | `VAE` | 图像编解码器 |
| 必填 | `audio_vae` | `VAE` | 图像编解码器 |
| 必填 | `width` | `INT` | 64 ～ 16384 |
| 必填 | `height` | `INT` | 64 ～ 16384 |
| 必填 | `length` | `INT` | 1 ～ 16384 |
| 必填 | `frame_rate` | `FLOAT` | 0.0 ～ 1000.0 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `reference1_frame_idx` | `INT` | -9999 ～ 9999 |
| 必填 | `reference2_frame_idx` | `INT` | -9999 ～ 9999 |
| 可选 | `start_image` | `IMAGE` | 图像批次 |
| 可选 | `end_image` | `IMAGE` | 图像批次 |
| 可选 | `source_video` | `IMAGE` | 图像批次 |
| 可选 | `reference_image1` | `IMAGE` | 图像批次 |
| 可选 | `reference_image2` | `IMAGE` | 图像批次 |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `negative` | `CONDITIONING` | 条件数据 |
| 输出 3 | `video_latent` | `LATENT` | 潜空间样本 |
| 输出 4 | `audio_latent` | `LATENT` | 潜空间样本 |

<a name="node-22"></a>

### Painter MiniMax Ref To Video

工作流标识 `PainterMiniMaxRefToVideo`　·　菜单 `model/conditioning/minimax`

```mermaid
flowchart LR
    N["Painter MiniMax Ref To Video"]
    A["clip · CLIP<br/>vae · VAE<br/>audio_vae · VAE<br/>prompt · STRING<br/>另有 4 项"] -->|必填| N
    B["ref_images · COMFY_AUTOGROW_V3<br/>ref_videos · COMFY_AUTOGROW_V3<br/>ref_video_audios · COMFY_AUTOGROW_V3<br/>ref_audios · COMFY_AUTOGROW_V3"] -->|可选| N
    N -->|输出| Z["positive · CONDITIONING<br/>LATENT<br/>width · INT<br/>height · INT<br/>另有 2 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `audio_vae` | `VAE` | 图像编解码器 |
| 必填 | `prompt` | `STRING` | 文本 |
| 必填 | `width` | `INT` | 32 ～ 16384 |
| 必填 | `height` | `INT` | 32 ～ 16384 |
| 必填 | `length` | `INT` | 5 ～ 3600 |
| 必填 | `ref_max_size` | `INT` | 32 ～ 4096 |
| 可选 | `ref_images` | `COMFY_AUTOGROW_V3` | — |
| 可选 | `ref_videos` | `COMFY_AUTOGROW_V3` | — |
| 可选 | `ref_video_audios` | `COMFY_AUTOGROW_V3` | — |
| 可选 | `ref_audios` | `COMFY_AUTOGROW_V3` | — |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `LATENT` | `LATENT` | 潜空间样本 |
| 输出 3 | `width` | `INT` | 整数 |
| 输出 4 | `height` | `INT` | 整数 |
| 输出 5 | `length` | `INT` | 整数 |
| 输出 6 | `prompt` | `STRING` | 文本 |

<a name="node-23"></a>

### Painter MiniMax Ref To Video 2

工作流标识 `PainterMiniMaxRefToVideo2`　·　菜单 `model/conditioning/minimax`

```mermaid
flowchart LR
    N["Painter MiniMax Ref To Video 2"]
    A["clip · CLIP<br/>vae · VAE<br/>audio_vae · VAE<br/>prompt · STRING<br/>另有 5 项"] -->|必填| N
    B["ref_videos · COMFY_AUTOGROW_V3<br/>ref_video_audios · COMFY_AUTOGROW_V3<br/>ref_audios · COMFY_AUTOGROW_V3"] -->|可选| N
    N -->|输出| Z["positive · CONDITIONING<br/>LATENT<br/>width · INT<br/>height · INT<br/>另有 2 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `audio_vae` | `VAE` | 图像编解码器 |
| 必填 | `prompt` | `STRING` | 文本 |
| 必填 | `width` | `INT` | 32 ～ 16384 |
| 必填 | `height` | `INT` | 32 ～ 16384 |
| 必填 | `length` | `INT` | 5 ～ 3600 |
| 必填 | `ref_max_size` | `INT` | 32 ～ 4096 |
| 必填 | `ref_image_files` | `STRING` | 文本 |
| 可选 | `ref_videos` | `COMFY_AUTOGROW_V3` | — |
| 可选 | `ref_video_audios` | `COMFY_AUTOGROW_V3` | — |
| 可选 | `ref_audios` | `COMFY_AUTOGROW_V3` | — |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `LATENT` | `LATENT` | 潜空间样本 |
| 输出 3 | `width` | `INT` | 整数 |
| 输出 4 | `height` | `INT` | 整数 |
| 输出 5 | `length` | `INT` | 整数 |
| 输出 6 | `prompt` | `STRING` | 文本 |

<a name="node-24"></a>

### Painter MiniMax Ref To Video 3

工作流标识 `PainterMiniMaxRefToVideo3`　·　菜单 `model/conditioning/minimax`

```mermaid
flowchart LR
    N["Painter MiniMax Ref To Video 3"]
    A["clip · CLIP<br/>vae · VAE<br/>audio_vae · VAE<br/>prompt · STRING<br/>另有 10 项"] -->|必填| N
    B["ref_videos · COMFY_AUTOGROW_V3<br/>ref_video_audios · COMFY_AUTOGROW_V3<br/>ref_audios · COMFY_AUTOGROW_V3"] -->|可选| N
    N -->|输出| Z["positive · CONDITIONING<br/>LATENT<br/>prompt · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `audio_vae` | `VAE` | 图像编解码器 |
| 必填 | `prompt` | `STRING` | 文本 |
| 必填 | `width` | `INT` | 32 ～ 16384 |
| 必填 | `height` | `INT` | 32 ～ 16384 |
| 必填 | `length` | `INT` | 5 ～ 3600 |
| 必填 | `ref_max_size` | `INT` | 32 ～ 4096 |
| 必填 | `ref_image_files` | `STRING` | 文本 |
| 必填 | `enable_prompt_optimize` | `BOOLEAN` | 布尔值 |
| 必填 | `opt_model` | `STRING` | 文本 |
| 必填 | `opt_api_url` | `STRING` | 文本 |
| 必填 | `opt_max_length` | `INT` | 64 ～ 8192 |
| 必填 | `opt_template` | `STRING` | 文本 |
| 可选 | `ref_videos` | `COMFY_AUTOGROW_V3` | — |
| 可选 | `ref_video_audios` | `COMFY_AUTOGROW_V3` | — |
| 可选 | `ref_audios` | `COMFY_AUTOGROW_V3` | — |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `LATENT` | `LATENT` | 潜空间样本 |
| 输出 3 | `prompt` | `STRING` | 文本 |

<a name="node-25"></a>

### Painter MiniMax Ref To Video 6

工作流标识 `PainterMiniMaxRefToVideo6`　·　菜单 `model/conditioning/minimax`

```mermaid
flowchart LR
    N["Painter MiniMax Ref To Video 6"]
    A["clip · CLIP<br/>vae · VAE<br/>audio_vae · VAE<br/>prompt · STRING<br/>另有 10 项"] -->|必填| N
    B["ref_videos · COMFY_AUTOGROW_V3<br/>ref_video_audios · COMFY_AUTOGROW_V3<br/>ref_audios · COMFY_AUTOGROW_V3"] -->|可选| N
    N -->|输出| Z["positive · CONDITIONING<br/>LATENT<br/>prompt · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `audio_vae` | `VAE` | 图像编解码器 |
| 必填 | `prompt` | `STRING` | 文本 |
| 必填 | `width` | `INT` | 32 ～ 16384 |
| 必填 | `height` | `INT` | 32 ～ 16384 |
| 必填 | `length` | `INT` | 5 ～ 3600 |
| 必填 | `ref_max_size` | `INT` | 32 ～ 4096 |
| 必填 | `ref_image_files` | `STRING` | 文本 |
| 必填 | `enable_prompt_optimize` | `BOOLEAN` | 布尔值 |
| 必填 | `opt_model` | `STRING` | 文本 |
| 必填 | `opt_api_url` | `STRING` | 文本 |
| 必填 | `opt_max_length` | `INT` | 64 ～ 8192 |
| 必填 | `opt_template` | `STRING` | 文本 |
| 可选 | `ref_videos` | `COMFY_AUTOGROW_V3` | — |
| 可选 | `ref_video_audios` | `COMFY_AUTOGROW_V3` | — |
| 可选 | `ref_audios` | `COMFY_AUTOGROW_V3` | — |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `LATENT` | `LATENT` | 潜空间样本 |
| 输出 3 | `prompt` | `STRING` | 文本 |

<a name="node-26"></a>

### Painter Image Concat

工作流标识 `PainterImageConcat`　·　菜单 `painter/image`

```mermaid
flowchart LR
    N["Painter Image Concat"]
    A["images · COMFY_AUTOGROW_V3<br/>direction · COMBO<br/>max_long_edge · INT"] -->|必填| N
    N -->|输出| Z["image · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `COMFY_AUTOGROW_V3` | — |
| 必填 | `direction` | `COMBO` | 下拉选项 |
| 必填 | `max_long_edge` | `INT` | 0 ～ 8192 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)
