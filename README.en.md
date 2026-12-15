# PainterNodes

[简体中文](README.md) · English

## About

Select frames, combine reference images, and prepare inputs for video generation or image editing. Audio tools trim clips and create masks.

**Features**

- Extract a frame range by starting position and count
- Set the stitching direction and maximum long edge
- Use image, video, and audio references

<a name="catalog"></a>

[Browse all 26 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Select multiple reference frames from a clip</summary>

1. Load a batch of frames.
2. Select frames showing the subject.
3. Combine several reference images.
4. Pass references to the video generator.

Nodes · [PainterImageFromBatch](docs-en/ports-02.md#node-20) · [Painter Image Concat](docs-en/ports-03.md#node-26) · [Painter MiniMax Ref To Video 2](docs-en/ports-03.md#node-23)

![Select multiple reference frames from a clip (Chinese diagram)](docs-cn/art/workflow.svg)

![PainterImageFromBatch wiring diagram](docs-cn/art/node-020.svg)

</details>

<details>
<summary>Resize by the longest edge</summary>

Scale a `64 × 64` image proportionally with `long_edge` set to `96` pixels.

Example node · [Painter Resize Images](docs-en/ports-01.md#node-4)

![Resize by the longest edge](docs-cn/art/node-004.svg)

</details>

## ComfyUI workflow

[Resize by the longest edge · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/074-painter-resize.json)

The preview should measure `96 × 96` pixels.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-painternodes-offline@1.4.11 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `PainterImageFromBatch`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
