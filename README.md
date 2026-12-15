# PainterNodes

简体中文 · [English](README.en.md)

## 简介

为图生视频、多参考图生成和图像编辑准备素材与条件。

**主要功能**

- 从帧批次中按起始位置和数量截取画面
- 拼图时可指定方向与最长边限制
- 参考素材可包含图像、视频和音频

<a name="catalog"></a>

[查看全部 26 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>从视频中挑选多张参考图</summary>

从一批视频帧中挑选主体清晰、角度不同的画面，组合成多张参考图，再接入视频生成流程。配套音频工具可裁剪片段并生成遮罩。

相关节点　[PainterImageFromBatch](docs-cn/ports-02.md#node-20) · [Painter Image Concat](docs-cn/ports-03.md#node-26) · [Painter MiniMax Ref To Video 2](docs-cn/ports-03.md#node-23)

![从视频中挑选多张参考图](docs-cn/art/workflow.svg)

![PainterImageFromBatch 接线图](docs-cn/art/node-020.svg)

</details>

<details>
<summary>按长边缩放图片</summary>

将 `64 × 64` 的方图按 `long_edge` 指定的 `96` 像素等比放大。

示例节点　[Painter Resize Images](docs-cn/ports-01.md#node-4)

![按长边缩放图片](docs-cn/art/node-004.svg)

</details>

## ComfyUI 工作流

[按长边缩放图片 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/074-painter-resize.json)

预览图尺寸应为 `96 × 96` 像素。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-painternodes-offline@1.4.11 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `PainterImageFromBatch`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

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
