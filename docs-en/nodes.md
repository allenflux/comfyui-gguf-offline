# GGUF · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### bootleg

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [CLIPLoader (GGUF)](ports-01.md#node-1) | `CLIPLoaderGGUF` | 2 / 0 | `CLIP` |
| [DualCLIPLoader (GGUF)](ports-01.md#node-2) | `DualCLIPLoaderGGUF` | 3 / 0 | `CLIP` |
| [QuadrupleCLIPLoader (GGUF)](ports-01.md#node-3) | `QuadrupleCLIPLoaderGGUF` | 4 / 0 | `CLIP` |
| [TripleCLIPLoader (GGUF)](ports-01.md#node-4) | `TripleCLIPLoaderGGUF` | 3 / 0 | `CLIP` |
| [Unet Loader (GGUF)](ports-01.md#node-5) | `UnetLoaderGGUF` | 1 / 0 | `MODEL` |
| [Unet Loader (GGUF/Advanced)](ports-01.md#node-6) | `UnetLoaderGGUFAdvanced` | 4 / 0 | `MODEL` |
