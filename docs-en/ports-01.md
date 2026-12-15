# GGUF · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [CLIPLoader (GGUF)](#node-1) | `CLIPLoaderGGUF` | 2 / 0 | `CLIP` |
| [DualCLIPLoader (GGUF)](#node-2) | `DualCLIPLoaderGGUF` | 3 / 0 | `CLIP` |
| [QuadrupleCLIPLoader (GGUF)](#node-3) | `QuadrupleCLIPLoaderGGUF` | 4 / 0 | `CLIP` |
| [TripleCLIPLoader (GGUF)](#node-4) | `TripleCLIPLoaderGGUF` | 3 / 0 | `CLIP` |
| [Unet Loader (GGUF)](#node-5) | `UnetLoaderGGUF` | 1 / 0 | `MODEL` |
| [Unet Loader (GGUF/Advanced)](#node-6) | `UnetLoaderGGUFAdvanced` | 4 / 0 | `MODEL` |

<a name="node-1"></a>

### CLIPLoader (GGUF)

Workflow ID `CLIPLoaderGGUF` · Menu `bootleg`

![CLIPLoader (GGUF) · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip_name` | `COMBO` | Dropdown |
| Required | `type` | `COMBO` | Dropdown |
| Output 1 | `CLIP` | `CLIP` | Text encoder |

<a name="node-2"></a>

### DualCLIPLoader (GGUF)

Workflow ID `DualCLIPLoaderGGUF` · Menu `bootleg`

![DualCLIPLoader (GGUF) · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip_name1` | `COMBO` | Dropdown |
| Required | `clip_name2` | `COMBO` | Dropdown |
| Required | `type` | `COMBO` | Dropdown |
| Output 1 | `CLIP` | `CLIP` | Text encoder |

<a name="node-3"></a>

### QuadrupleCLIPLoader (GGUF)

Workflow ID `QuadrupleCLIPLoaderGGUF` · Menu `bootleg`

![QuadrupleCLIPLoader (GGUF) · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip_name1` | `COMBO` | Dropdown |
| Required | `clip_name2` | `COMBO` | Dropdown |
| Required | `clip_name3` | `COMBO` | Dropdown |
| Required | `clip_name4` | `COMBO` | Dropdown |
| Output 1 | `CLIP` | `CLIP` | Text encoder |

<a name="node-4"></a>

### TripleCLIPLoader (GGUF)

Workflow ID `TripleCLIPLoaderGGUF` · Menu `bootleg`

![TripleCLIPLoader (GGUF) · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip_name1` | `COMBO` | Dropdown |
| Required | `clip_name2` | `COMBO` | Dropdown |
| Required | `clip_name3` | `COMBO` | Dropdown |
| Output 1 | `CLIP` | `CLIP` | Text encoder |

<a name="node-5"></a>

### Unet Loader (GGUF)

Workflow ID `UnetLoaderGGUF` · Menu `bootleg`

![Unet Loader (GGUF) · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `unet_name` | `COMBO` | Dropdown |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-6"></a>

### Unet Loader (GGUF/Advanced)

Workflow ID `UnetLoaderGGUFAdvanced` · Menu `bootleg`

![Unet Loader (GGUF/Advanced) · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `dequant_dtype` | `COMBO` | Dropdown |
| Required | `patch_dtype` | `COMBO` | Dropdown |
| Required | `patch_on_device` | `BOOLEAN` | Boolean |
| Required | `unet_name` | `COMBO` | Dropdown |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

[Node index](nodes.md)
