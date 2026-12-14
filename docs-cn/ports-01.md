# GGUF · 接线图册

[返回节点索引](../README.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [CLIPLoader (GGUF)](#node-1) | `CLIPLoaderGGUF` | 2 / 0 | `CLIP` |
| [DualCLIPLoader (GGUF)](#node-2) | `DualCLIPLoaderGGUF` | 3 / 0 | `CLIP` |
| [QuadrupleCLIPLoader (GGUF)](#node-3) | `QuadrupleCLIPLoaderGGUF` | 4 / 0 | `CLIP` |
| [TripleCLIPLoader (GGUF)](#node-4) | `TripleCLIPLoaderGGUF` | 3 / 0 | `CLIP` |
| [Unet Loader (GGUF)](#node-5) | `UnetLoaderGGUF` | 1 / 0 | `MODEL` |
| [Unet Loader (GGUF/Advanced)](#node-6) | `UnetLoaderGGUFAdvanced` | 4 / 0 | `MODEL` |

<a name="node-1"></a>

### CLIPLoader (GGUF)

工作流标识 `CLIPLoaderGGUF`　·　菜单 `bootleg`

![CLIPLoader (GGUF) · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip_name` | `COMBO` | 下拉选项 |
| 必填 | `type` | `COMBO` | 下拉选项 |
| 输出 1 | `CLIP` | `CLIP` | 文本编码器 |

<a name="node-2"></a>

### DualCLIPLoader (GGUF)

工作流标识 `DualCLIPLoaderGGUF`　·　菜单 `bootleg`

![DualCLIPLoader (GGUF) · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip_name1` | `COMBO` | 下拉选项 |
| 必填 | `clip_name2` | `COMBO` | 下拉选项 |
| 必填 | `type` | `COMBO` | 下拉选项 |
| 输出 1 | `CLIP` | `CLIP` | 文本编码器 |

<a name="node-3"></a>

### QuadrupleCLIPLoader (GGUF)

工作流标识 `QuadrupleCLIPLoaderGGUF`　·　菜单 `bootleg`

![QuadrupleCLIPLoader (GGUF) · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip_name1` | `COMBO` | 下拉选项 |
| 必填 | `clip_name2` | `COMBO` | 下拉选项 |
| 必填 | `clip_name3` | `COMBO` | 下拉选项 |
| 必填 | `clip_name4` | `COMBO` | 下拉选项 |
| 输出 1 | `CLIP` | `CLIP` | 文本编码器 |

<a name="node-4"></a>

### TripleCLIPLoader (GGUF)

工作流标识 `TripleCLIPLoaderGGUF`　·　菜单 `bootleg`

![TripleCLIPLoader (GGUF) · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip_name1` | `COMBO` | 下拉选项 |
| 必填 | `clip_name2` | `COMBO` | 下拉选项 |
| 必填 | `clip_name3` | `COMBO` | 下拉选项 |
| 输出 1 | `CLIP` | `CLIP` | 文本编码器 |

<a name="node-5"></a>

### Unet Loader (GGUF)

工作流标识 `UnetLoaderGGUF`　·　菜单 `bootleg`

![Unet Loader (GGUF) · 接线图](art/node-005.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `unet_name` | `COMBO` | 下拉选项 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-6"></a>

### Unet Loader (GGUF/Advanced)

工作流标识 `UnetLoaderGGUFAdvanced`　·　菜单 `bootleg`

![Unet Loader (GGUF/Advanced) · 接线图](art/node-006.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `dequant_dtype` | `COMBO` | 下拉选项 |
| 必填 | `patch_dtype` | `COMBO` | 下拉选项 |
| 必填 | `patch_on_device` | `BOOLEAN` | 布尔值 |
| 必填 | `unet_name` | `COMBO` | 下拉选项 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

[返回节点索引](../README.md#catalog)
