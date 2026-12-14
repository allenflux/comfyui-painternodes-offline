<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="PainterNodes · 从视频帧中挑选并拼接多张参考图"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/074-painter-resize.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

为图生视频、多参考图生成和图像编辑准备素材与条件。可从一批帧中选取参考画面、拼接图片，或裁剪音频并生成对应遮罩。

## 使用示例

![输入一批视频帧 → 挑选主体参考画面 → 组合多张参考图 → 送入多图引导视频流程](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.4.11**　·　**26** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-painternodes-offline@1.4.11 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Painter V2AV**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Painter V2AV](docs-cn/ports-01.md#node-1) | `PainterV2AV` | 10 / 0 | `LATENT` |
| [Painter Sigmas Graph](docs-cn/ports-01.md#node-2) | `PainterSigmasGraph` | 3 / 0 | `SIGMAS` |
| [Painter H3 Size Settings](docs-cn/ports-01.md#node-3) | `PainterSizeSettings` | 3 / 0 | `INT` |
| [Painter Resize Images](docs-cn/ports-01.md#node-4) | `PainterResizeImages` | 2 / 0 | `IMAGE` · `INT` |
| [Painter Text Overlay](docs-cn/ports-01.md#node-5) | `PainterTextOverlay` | 6 / 0 | `IMAGE` |
| [Minimax H3 Latent Upscaler (3D)](docs-cn/ports-01.md#node-6) | `PainterMinimaxH3LatentUpscaler` | 6 / 0 | `LATENT` |
| [Painter VRAM](docs-cn/ports-01.md#node-7) | `PainterVRAM` | 5 / 1 | `*` · `FLOAT` |
| [VideoInfoLoaded](docs-cn/ports-01.md#node-8) | `VideoInfoLoaded` | 1 / 0 | `FLOAT` · `INT` |
| [VideoInfoSource](docs-cn/ports-01.md#node-9) | `VideoInfoSource` | 1 / 0 | `FLOAT` · `INT` |
| [Painter Flux Image Edit](docs-cn/ports-01.md#node-10) | `PainterFluxImageEdit` | 5 / 3 | `CONDITIONING` · `LATENT` |
| [Painter Qwen Image 2.1](docs-cn/ports-02.md#node-11) | `PainterQwenImage21` | 7 / 0 | `CONDITIONING` · `LATENT` |
| [Painter Qwen Image Edit](docs-cn/ports-02.md#node-12) | `PainterQwenImageEdit` | 5 / 3 | `CONDITIONING` · `LATENT` |
| [Painter Audio Upload](docs-cn/ports-02.md#node-13) | `PainterAudioUpload` | 3 / 0 | `AUDIO` |
| [Painter Audio Mask](docs-cn/ports-02.md#node-14) | `PainterAudioMask` | 2 / 0 | `MASK` |
| [Painter Audio Cut](docs-cn/ports-02.md#node-15) | `PainterAudioCut` | 6 / 0 | `AUDIO` · `INT` |
| [PainterFLF2V](docs-cn/ports-02.md#node-16) | `PainterFLF2V` | 8 / 4 | `CONDITIONING` · `LATENT` |
| [PainterI2V](docs-cn/ports-02.md#node-17) | `PainterI2V` | 8 / 2 | `CONDITIONING` · `LATENT` |
| [PainterI2VAdvanced](docs-cn/ports-02.md#node-18) | `PainterI2VAdvanced` | 10 / 2 | `CONDITIONING` · `LATENT` |
| [Painter Frame Extractor](docs-cn/ports-02.md#node-19) | `PainterFrameExtractor` | 3 / 0 | `IMAGE` · `INT` |
| [PainterImageFromBatch](docs-cn/ports-02.md#node-20) | `PainterImageFromBatch` | 4 / 0 | `IMAGE` |
| [Painter LTX2V Omni](docs-cn/ports-03.md#node-21) | `PainterLTX2Vomni` | 11 / 5 | `CONDITIONING` · `LATENT` |
| [Painter MiniMax Ref To Video](docs-cn/ports-03.md#node-22) | `PainterMiniMaxRefToVideo` | 8 / 4 | `CONDITIONING` · `LATENT` · `INT` … |
| [Painter MiniMax Ref To Video 2](docs-cn/ports-03.md#node-23) | `PainterMiniMaxRefToVideo2` | 9 / 3 | `CONDITIONING` · `LATENT` · `INT` … |
| [Painter MiniMax Ref To Video 3](docs-cn/ports-03.md#node-24) | `PainterMiniMaxRefToVideo3` | 14 / 3 | `CONDITIONING` · `LATENT` · `STRING` |
| [Painter MiniMax Ref To Video 6](docs-cn/ports-03.md#node-25) | `PainterMiniMaxRefToVideo6` | 14 / 3 | `CONDITIONING` · `LATENT` · `STRING` |
| [Painter Image Concat](docs-cn/ports-03.md#node-26) | `PainterImageConcat` | 3 / 0 | `IMAGE` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-painternodes-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-PainterNodes](https://github.com/princepainter/ComfyUI-PainterNodes.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`55` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `1` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
