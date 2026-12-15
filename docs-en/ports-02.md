# PainterNodes · Node reference

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `PainterQwenImage21` · Menu `advanced/conditioning`

![Painter Qwen Image 2.1 · wiring diagram](../docs-cn/art/node-011.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip` | `CLIP` | Text encoder |
| Required | `vae` | `VAE` | VAE |
| Required | `prompt` | `STRING` | Text |
| Required | `images` | `COMFY_AUTOGROW_V3` | — |
| Required | `width` | `INT` | 32 to 4096 |
| Required | `height` | `INT` | 32 to 4096 |
| Required | `batch_size` | `INT` | 1 to 64 |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `negative` | `CONDITIONING` | Conditioning |
| Output 3 | `latent` | `LATENT` | Latent samples |

<a name="node-12"></a>

### Painter Qwen Image Edit

Workflow ID `PainterQwenImageEdit` · Menu `advanced/conditioning`

![Painter Qwen Image Edit · wiring diagram](../docs-cn/art/node-012.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip` | `CLIP` | Text encoder |
| Required | `prompt` | `STRING` | Text |
| Required | `batch_size` | `INT` | 1 to 64 |
| Required | `width` | `INT` | 512 to 4096 |
| Required | `height` | `INT` | 512 to 4096 |
| Optional | `vae` | `VAE` | VAE |
| Optional | `image0_mask` | `MASK` | Mask |
| Optional | `images` | `COMFY_AUTOGROW_V3` | — |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `negative` | `CONDITIONING` | Conditioning |
| Output 3 | `latent` | `LATENT` | Latent samples |

<a name="node-13"></a>

### Painter Audio Upload

Workflow ID `PainterAudioUpload` · Menu `audio/input`

![Painter Audio Upload · wiring diagram](../docs-cn/art/node-013.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `audio_filename` | `STRING` | Text |
| Required | `trim_start` | `FLOAT` | 0.0 to 99999.0 |
| Required | `trim_end` | `FLOAT` | -1.0 to 99999.0 |
| Output 1 | `audio` | `AUDIO` | Audio |

<a name="node-14"></a>

### Painter Audio Mask

Workflow ID `PainterAudioMask` · Menu `audio/mask`

![Painter Audio Mask · wiring diagram](../docs-cn/art/node-014.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mask_points` | `STRING` | Text |
| Required | `duration` | `FLOAT` | 0.1 to 1000.0 |
| Output 1 | `mask` | `MASK` | Mask |

<a name="node-15"></a>

### Painter Audio Cut

Workflow ID `PainterAudioCut` · Menu `audio/processing`

![Painter Audio Cut · wiring diagram](../docs-cn/art/node-015.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `audio` | `AUDIO` | Audio |
| Required | `frame_rate` | `FLOAT` | 1.0 to 120.0 |
| Required | `head_silence_frames` | `INT` | 0 to 1000 |
| Required | `start_frame` | `INT` | 0 to 999999 |
| Required | `end_frame` | `INT` | 1 to 999999 |
| Required | `tail_silence_frames` | `INT` | 0 to 1000 |
| Output 1 | `trimmed_audio` | `AUDIO` | Audio |
| Output 2 | `total_frame` | `INT` | Integer |

<a name="node-16"></a>

### PainterFLF2V

Workflow ID `PainterFLF2V` · Menu `conditioning/video_models`

![PainterFLF2V · wiring diagram](../docs-cn/art/node-016.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `vae` | `VAE` | VAE |
| Required | `width` | `INT` | 16 to 4096 |
| Required | `height` | `INT` | 16 to 4096 |
| Required | `length` | `INT` | 1 to 4096 |
| Required | `batch_size` | `INT` | 1 to 4096 |
| Required | `motion_amplitude` | `FLOAT` | 1.0 to 2.0 |
| Optional | `clip_vision_start_image` | `CLIP_VISION_OUTPUT` | — |
| Optional | `clip_vision_end_image` | `CLIP_VISION_OUTPUT` | — |
| Optional | `start_image` | `IMAGE` | Image batch |
| Optional | `end_image` | `IMAGE` | Image batch |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `negative` | `CONDITIONING` | Conditioning |
| Output 3 | `latent` | `LATENT` | Latent samples |

<a name="node-17"></a>

### PainterI2V

Workflow ID `PainterI2V` · Menu `conditioning/video_models`

![PainterI2V · wiring diagram](../docs-cn/art/node-017.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `vae` | `VAE` | VAE |
| Required | `width` | `INT` | 16 to 4096 |
| Required | `height` | `INT` | 16 to 4096 |
| Required | `length` | `INT` | 1 to 4096 |
| Required | `batch_size` | `INT` | 1 to 4096 |
| Required | `motion_amplitude` | `FLOAT` | 1.0 to 2.0 |
| Optional | `clip_vision_output` | `CLIP_VISION_OUTPUT` | — |
| Optional | `start_image` | `IMAGE` | Image batch |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `negative` | `CONDITIONING` | Conditioning |
| Output 3 | `latent` | `LATENT` | Latent samples |

<a name="node-18"></a>

### PainterI2VAdvanced

Workflow ID `PainterI2VAdvanced` · Menu `conditioning/video_models`

![PainterI2VAdvanced · wiring diagram](../docs-cn/art/node-018.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `vae` | `VAE` | VAE |
| Required | `width` | `INT` | 16 to 4096 |
| Required | `height` | `INT` | 16 to 4096 |
| Required | `length` | `INT` | 1 to 4096 |
| Required | `batch_size` | `INT` | 1 to 4096 |
| Required | `motion_amplitude` | `FLOAT` | 1.0 to 2.0 |
| Required | `color_protect` | `BOOLEAN` | Boolean |
| Required | `correct_strength` | `FLOAT` | 0.0 to 0.3 |
| Optional | `clip_vision` | `CLIP_VISION_OUTPUT` | — |
| Optional | `start_image` | `IMAGE` | Image batch |
| Output 1 | `high_positive` | `CONDITIONING` | Conditioning |
| Output 2 | `high_negative` | `CONDITIONING` | Conditioning |
| Output 3 | `low_positive` | `CONDITIONING` | Conditioning |
| Output 4 | `low_negative` | `CONDITIONING` | Conditioning |
| Output 5 | `latent` | `LATENT` | Latent samples |

<a name="node-19"></a>

### Painter Frame Extractor

Workflow ID `PainterFrameExtractor` · Menu `image/batch`

![Painter Frame Extractor · wiring diagram](../docs-cn/art/node-019.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `image1_idx` | `INT` | 0 to 99999 |
| Required | `image2_idx` | `INT` | 0 to 99999 |
| Output 1 | `start_image` | `IMAGE` | Image batch |
| Output 2 | `end_image` | `IMAGE` | Image batch |
| Output 3 | `image1` | `IMAGE` | Image batch |
| Output 4 | `image2` | `IMAGE` | Image batch |
| Output 5 | `image1_idx` | `INT` | Integer |
| Output 6 | `image2_idx` | `INT` | Integer |

<a name="node-20"></a>

### PainterImageFromBatch

Workflow ID `PainterImageFromBatch` · Menu `image/batch`

![PainterImageFromBatch · wiring diagram](../docs-cn/art/node-020.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `start_from` | `COMBO` | Dropdown |
| Required | `start_frame` | `INT` | -4095 to 4095 |
| Required | `frame_count` | `INT` | 1 to 4096 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)
