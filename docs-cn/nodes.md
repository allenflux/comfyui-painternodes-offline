# PainterNodes · 节点索引

[返回项目首页](../README.md) · [English](../docs-en/nodes.md)

按 ComfyUI 菜单分组。点击节点名查看接线图、参数和输出。导入 API 工作流时请使用 `class_type` 列中的标识。

接线图用实线表示必填输入和输出，虚线表示可选输入。每组最多画出四个端口，完整顺序见图下方的表格。

<details>
<summary>跳转到菜单分组</summary>

- [Painter/LTXV](#group-1) (1)
- [Painter/Sigmas](#group-2) (1)
- [Painter/Utils](#group-3) (2)
- [PainterNodes](#group-4) (1)
- [PainterNodes/latent](#group-5) (1)
- [VRAM](#group-6) (1)
- [VideoInfo](#group-7) (2)
- [advanced/conditioning](#group-8) (3)
- [audio/input](#group-9) (1)
- [audio/mask](#group-10) (1)
- [audio/processing](#group-11) (1)
- [conditioning/video_models](#group-12) (3)
- [image/batch](#group-13) (2)
- [model/conditioning/ltxv](#group-14) (1)
- [model/conditioning/minimax](#group-15) (4)
- [painter/image](#group-16) (1)

</details>

<a name="group-1"></a>

### Painter/LTXV

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Painter V2AV](ports-01.md#node-1) | `PainterV2AV` | 10 / 0 | `LATENT` |

<a name="group-2"></a>

### Painter/Sigmas

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Painter Sigmas Graph](ports-01.md#node-2) | `PainterSigmasGraph` | 3 / 0 | `SIGMAS` |

<a name="group-3"></a>

### Painter/Utils

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Painter H3 Size Settings](ports-01.md#node-3) | `PainterSizeSettings` | 3 / 0 | `INT` |
| [Painter Resize Images](ports-01.md#node-4) | `PainterResizeImages` | 2 / 0 | `IMAGE` · `INT` |

<a name="group-4"></a>

### PainterNodes

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Painter Text Overlay](ports-01.md#node-5) | `PainterTextOverlay` | 6 / 0 | `IMAGE` |

<a name="group-5"></a>

### PainterNodes/latent

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Minimax H3 Latent Upscaler (3D)](ports-01.md#node-6) | `PainterMinimaxH3LatentUpscaler` | 6 / 0 | `LATENT` |

<a name="group-6"></a>

### VRAM

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Painter VRAM](ports-01.md#node-7) | `PainterVRAM` | 5 / 1 | `*` · `FLOAT` |

<a name="group-7"></a>

### VideoInfo

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [VideoInfoLoaded](ports-01.md#node-8) | `VideoInfoLoaded` | 1 / 0 | `FLOAT` · `INT` |
| [VideoInfoSource](ports-01.md#node-9) | `VideoInfoSource` | 1 / 0 | `FLOAT` · `INT` |

<a name="group-8"></a>

### advanced/conditioning

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Painter Flux Image Edit](ports-01.md#node-10) | `PainterFluxImageEdit` | 5 / 3 | `CONDITIONING` · `LATENT` |
| [Painter Qwen Image 2.1](ports-02.md#node-11) | `PainterQwenImage21` | 7 / 0 | `CONDITIONING` · `LATENT` |
| [Painter Qwen Image Edit](ports-02.md#node-12) | `PainterQwenImageEdit` | 5 / 3 | `CONDITIONING` · `LATENT` |

<a name="group-9"></a>

### audio/input

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Painter Audio Upload](ports-02.md#node-13) | `PainterAudioUpload` | 3 / 0 | `AUDIO` |

<a name="group-10"></a>

### audio/mask

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Painter Audio Mask](ports-02.md#node-14) | `PainterAudioMask` | 2 / 0 | `MASK` |

<a name="group-11"></a>

### audio/processing

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Painter Audio Cut](ports-02.md#node-15) | `PainterAudioCut` | 6 / 0 | `AUDIO` · `INT` |

<a name="group-12"></a>

### conditioning/video_models

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [PainterFLF2V](ports-02.md#node-16) | `PainterFLF2V` | 8 / 4 | `CONDITIONING` · `LATENT` |
| [PainterI2V](ports-02.md#node-17) | `PainterI2V` | 8 / 2 | `CONDITIONING` · `LATENT` |
| [PainterI2VAdvanced](ports-02.md#node-18) | `PainterI2VAdvanced` | 10 / 2 | `CONDITIONING` · `LATENT` |

<a name="group-13"></a>

### image/batch

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Painter Frame Extractor](ports-02.md#node-19) | `PainterFrameExtractor` | 3 / 0 | `IMAGE` · `INT` |
| [PainterImageFromBatch](ports-02.md#node-20) | `PainterImageFromBatch` | 4 / 0 | `IMAGE` |

<a name="group-14"></a>

### model/conditioning/ltxv

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Painter LTX2V Omni](ports-03.md#node-21) | `PainterLTX2Vomni` | 11 / 5 | `CONDITIONING` · `LATENT` |

<a name="group-15"></a>

### model/conditioning/minimax

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Painter MiniMax Ref To Video](ports-03.md#node-22) | `PainterMiniMaxRefToVideo` | 8 / 4 | `CONDITIONING` · `LATENT` · `INT` … |
| [Painter MiniMax Ref To Video 2](ports-03.md#node-23) | `PainterMiniMaxRefToVideo2` | 9 / 3 | `CONDITIONING` · `LATENT` · `INT` … |
| [Painter MiniMax Ref To Video 3](ports-03.md#node-24) | `PainterMiniMaxRefToVideo3` | 14 / 3 | `CONDITIONING` · `LATENT` · `STRING` |
| [Painter MiniMax Ref To Video 6](ports-03.md#node-25) | `PainterMiniMaxRefToVideo6` | 14 / 3 | `CONDITIONING` · `LATENT` · `STRING` |

<a name="group-16"></a>

### painter/image

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Painter Image Concat](ports-03.md#node-26) | `PainterImageConcat` | 3 / 0 | `IMAGE` |
