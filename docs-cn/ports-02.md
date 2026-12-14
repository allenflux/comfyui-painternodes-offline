# PainterNodes · 接线图册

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

![Painter Qwen Image 2.1 · 接线图](art/node-011.svg)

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

![Painter Qwen Image Edit · 接线图](art/node-012.svg)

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

![Painter Audio Upload · 接线图](art/node-013.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `audio_filename` | `STRING` | 文本 |
| 必填 | `trim_start` | `FLOAT` | 0.0 ～ 99999.0 |
| 必填 | `trim_end` | `FLOAT` | -1.0 ～ 99999.0 |
| 输出 1 | `audio` | `AUDIO` | 音频 |

<a name="node-14"></a>

### Painter Audio Mask

工作流标识 `PainterAudioMask`　·　菜单 `audio/mask`

![Painter Audio Mask · 接线图](art/node-014.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask_points` | `STRING` | 文本 |
| 必填 | `duration` | `FLOAT` | 0.1 ～ 1000.0 |
| 输出 1 | `mask` | `MASK` | 遮罩 |

<a name="node-15"></a>

### Painter Audio Cut

工作流标识 `PainterAudioCut`　·　菜单 `audio/processing`

![Painter Audio Cut · 接线图](art/node-015.svg)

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

![PainterFLF2V · 接线图](art/node-016.svg)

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

![PainterI2V · 接线图](art/node-017.svg)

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

![PainterI2VAdvanced · 接线图](art/node-018.svg)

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

![Painter Frame Extractor · 接线图](art/node-019.svg)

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

![PainterImageFromBatch · 接线图](art/node-020.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `start_from` | `COMBO` | 下拉选项 |
| 必填 | `start_frame` | `INT` | -4095 ～ 4095 |
| 必填 | `frame_count` | `INT` | 1 ～ 4096 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)
