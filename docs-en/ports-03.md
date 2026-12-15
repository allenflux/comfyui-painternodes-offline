# PainterNodes · Node reference

[Node index](nodes.md) · [Previous](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Painter LTX2V Omni](#node-21) | `PainterLTX2Vomni` | 11 / 5 | `CONDITIONING` · `LATENT` |
| [Painter MiniMax Ref To Video](#node-22) | `PainterMiniMaxRefToVideo` | 8 / 4 | `CONDITIONING` · `LATENT` · `INT` … |
| [Painter MiniMax Ref To Video 2](#node-23) | `PainterMiniMaxRefToVideo2` | 9 / 3 | `CONDITIONING` · `LATENT` · `INT` … |
| [Painter MiniMax Ref To Video 3](#node-24) | `PainterMiniMaxRefToVideo3` | 14 / 3 | `CONDITIONING` · `LATENT` · `STRING` |
| [Painter MiniMax Ref To Video 6](#node-25) | `PainterMiniMaxRefToVideo6` | 14 / 3 | `CONDITIONING` · `LATENT` · `STRING` |
| [Painter Image Concat](#node-26) | `PainterImageConcat` | 3 / 0 | `IMAGE` |

<a name="node-21"></a>

### Painter LTX2V Omni

Workflow ID `PainterLTX2Vomni` · Menu `model/conditioning/ltxv`

![Painter LTX2V Omni · wiring diagram](../docs-cn/art/node-021.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `video_vae` | `VAE` | VAE |
| Required | `audio_vae` | `VAE` | VAE |
| Required | `width` | `INT` | 64 to 16384 |
| Required | `height` | `INT` | 64 to 16384 |
| Required | `length` | `INT` | 1 to 16384 |
| Required | `frame_rate` | `FLOAT` | 0.0 to 1000.0 |
| Required | `strength` | `FLOAT` | 0.0 to 10.0 |
| Required | `reference1_frame_idx` | `INT` | -9999 to 9999 |
| Required | `reference2_frame_idx` | `INT` | -9999 to 9999 |
| Optional | `start_image` | `IMAGE` | Image batch |
| Optional | `end_image` | `IMAGE` | Image batch |
| Optional | `source_video` | `IMAGE` | Image batch |
| Optional | `reference_image1` | `IMAGE` | Image batch |
| Optional | `reference_image2` | `IMAGE` | Image batch |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `negative` | `CONDITIONING` | Conditioning |
| Output 3 | `video_latent` | `LATENT` | Latent samples |
| Output 4 | `audio_latent` | `LATENT` | Latent samples |

<a name="node-22"></a>

### Painter MiniMax Ref To Video

Workflow ID `PainterMiniMaxRefToVideo` · Menu `model/conditioning/minimax`

![Painter MiniMax Ref To Video · wiring diagram](../docs-cn/art/node-022.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip` | `CLIP` | Text encoder |
| Required | `vae` | `VAE` | VAE |
| Required | `audio_vae` | `VAE` | VAE |
| Required | `prompt` | `STRING` | Text |
| Required | `width` | `INT` | 32 to 16384 |
| Required | `height` | `INT` | 32 to 16384 |
| Required | `length` | `INT` | 5 to 3600 |
| Required | `ref_max_size` | `INT` | 32 to 4096 |
| Optional | `ref_images` | `COMFY_AUTOGROW_V3` | — |
| Optional | `ref_videos` | `COMFY_AUTOGROW_V3` | — |
| Optional | `ref_video_audios` | `COMFY_AUTOGROW_V3` | — |
| Optional | `ref_audios` | `COMFY_AUTOGROW_V3` | — |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `LATENT` | `LATENT` | Latent samples |
| Output 3 | `width` | `INT` | Integer |
| Output 4 | `height` | `INT` | Integer |
| Output 5 | `length` | `INT` | Integer |
| Output 6 | `prompt` | `STRING` | Text |

<a name="node-23"></a>

### Painter MiniMax Ref To Video 2

Workflow ID `PainterMiniMaxRefToVideo2` · Menu `model/conditioning/minimax`

![Painter MiniMax Ref To Video 2 · wiring diagram](../docs-cn/art/node-023.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip` | `CLIP` | Text encoder |
| Required | `vae` | `VAE` | VAE |
| Required | `audio_vae` | `VAE` | VAE |
| Required | `prompt` | `STRING` | Text |
| Required | `width` | `INT` | 32 to 16384 |
| Required | `height` | `INT` | 32 to 16384 |
| Required | `length` | `INT` | 5 to 3600 |
| Required | `ref_max_size` | `INT` | 32 to 4096 |
| Required | `ref_image_files` | `STRING` | Text |
| Optional | `ref_videos` | `COMFY_AUTOGROW_V3` | — |
| Optional | `ref_video_audios` | `COMFY_AUTOGROW_V3` | — |
| Optional | `ref_audios` | `COMFY_AUTOGROW_V3` | — |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `LATENT` | `LATENT` | Latent samples |
| Output 3 | `width` | `INT` | Integer |
| Output 4 | `height` | `INT` | Integer |
| Output 5 | `length` | `INT` | Integer |
| Output 6 | `prompt` | `STRING` | Text |

<a name="node-24"></a>

### Painter MiniMax Ref To Video 3

Workflow ID `PainterMiniMaxRefToVideo3` · Menu `model/conditioning/minimax`

![Painter MiniMax Ref To Video 3 · wiring diagram](../docs-cn/art/node-024.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip` | `CLIP` | Text encoder |
| Required | `vae` | `VAE` | VAE |
| Required | `audio_vae` | `VAE` | VAE |
| Required | `prompt` | `STRING` | Text |
| Required | `width` | `INT` | 32 to 16384 |
| Required | `height` | `INT` | 32 to 16384 |
| Required | `length` | `INT` | 5 to 3600 |
| Required | `ref_max_size` | `INT` | 32 to 4096 |
| Required | `ref_image_files` | `STRING` | Text |
| Required | `enable_prompt_optimize` | `BOOLEAN` | Boolean |
| Required | `opt_model` | `STRING` | Text |
| Required | `opt_api_url` | `STRING` | Text |
| Required | `opt_max_length` | `INT` | 64 to 8192 |
| Required | `opt_template` | `STRING` | Text |
| Optional | `ref_videos` | `COMFY_AUTOGROW_V3` | — |
| Optional | `ref_video_audios` | `COMFY_AUTOGROW_V3` | — |
| Optional | `ref_audios` | `COMFY_AUTOGROW_V3` | — |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `LATENT` | `LATENT` | Latent samples |
| Output 3 | `prompt` | `STRING` | Text |

<a name="node-25"></a>

### Painter MiniMax Ref To Video 6

Workflow ID `PainterMiniMaxRefToVideo6` · Menu `model/conditioning/minimax`

![Painter MiniMax Ref To Video 6 · wiring diagram](../docs-cn/art/node-025.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip` | `CLIP` | Text encoder |
| Required | `vae` | `VAE` | VAE |
| Required | `audio_vae` | `VAE` | VAE |
| Required | `prompt` | `STRING` | Text |
| Required | `width` | `INT` | 32 to 16384 |
| Required | `height` | `INT` | 32 to 16384 |
| Required | `length` | `INT` | 5 to 3600 |
| Required | `ref_max_size` | `INT` | 32 to 4096 |
| Required | `ref_image_files` | `STRING` | Text |
| Required | `enable_prompt_optimize` | `BOOLEAN` | Boolean |
| Required | `opt_model` | `STRING` | Text |
| Required | `opt_api_url` | `STRING` | Text |
| Required | `opt_max_length` | `INT` | 64 to 8192 |
| Required | `opt_template` | `STRING` | Text |
| Optional | `ref_videos` | `COMFY_AUTOGROW_V3` | — |
| Optional | `ref_video_audios` | `COMFY_AUTOGROW_V3` | — |
| Optional | `ref_audios` | `COMFY_AUTOGROW_V3` | — |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `LATENT` | `LATENT` | Latent samples |
| Output 3 | `prompt` | `STRING` | Text |

<a name="node-26"></a>

### Painter Image Concat

Workflow ID `PainterImageConcat` · Menu `painter/image`

![Painter Image Concat · wiring diagram](../docs-cn/art/node-026.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `COMFY_AUTOGROW_V3` | — |
| Required | `direction` | `COMBO` | Dropdown |
| Required | `max_long_edge` | `INT` | 0 to 8192 |
| Output 1 | `image` | `IMAGE` | Image batch |

[Node index](nodes.md) · [Previous](ports-02.md)
