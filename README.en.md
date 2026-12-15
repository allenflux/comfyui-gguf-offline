# GGUF

[简体中文](README.md) · English

## About

Load quantized GGUF diffusion models and text encoders. Choose a loader for one to four encoders to match the workflow.

**Features**

- Load quantized diffusion models in GGUF format
- Load one, two, three or four text encoders
- Choose standard or advanced diffusion model loading

<a name="catalog"></a>

[Browse all 6 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Load a GGUF model and text encoder</summary>

Nodes · [Unet Loader (GGUF)](docs-en/ports-01.md#node-5) · [CLIPLoader (GGUF)](docs-en/ports-01.md#node-1)

![Load a GGUF model and text encoder (Chinese diagram)](docs-cn/art/workflow.svg)

![Unet Loader (GGUF) wiring diagram](docs-cn/art/node-005.svg)

</details>

## ComfyUI workflow

Start with [Unet Loader (GGUF)](docs-en/ports-01.md#node-5).

1. Load a GGUF diffusion model.
2. Choose the matching text encoder.
3. Encode the generation prompt.
4. Send the conditioning to the sampler.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-gguf-offline@2.0.6 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Unet Loader (GGUF)`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
