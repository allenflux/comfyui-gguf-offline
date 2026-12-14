<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="GGUF · 加载量化扩散模型与配套文本编码器"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a></p>

加载 GGUF 格式的扩散模型和文本编码器。可按工作流所需的编码器数量选择单路、双路、三路或四路加载器，再把模型和文本条件分别送入采样流程。

## 使用示例

![载入GGUF扩散模型 → 选择配套文本编码器 → 编码生成提示词 → 送入采样流程](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **2.0.6**　·　**6** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-gguf-offline@2.0.6 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **CLIPLoader (GGUF)**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [CLIPLoader (GGUF)](docs-cn/ports-01.md#node-1) | `CLIPLoaderGGUF` | 2 / 0 | `CLIP` |
| [DualCLIPLoader (GGUF)](docs-cn/ports-01.md#node-2) | `DualCLIPLoaderGGUF` | 3 / 0 | `CLIP` |
| [QuadrupleCLIPLoader (GGUF)](docs-cn/ports-01.md#node-3) | `QuadrupleCLIPLoaderGGUF` | 4 / 0 | `CLIP` |
| [TripleCLIPLoader (GGUF)](docs-cn/ports-01.md#node-4) | `TripleCLIPLoaderGGUF` | 3 / 0 | `CLIP` |
| [Unet Loader (GGUF)](docs-cn/ports-01.md#node-5) | `UnetLoaderGGUF` | 1 / 0 | `MODEL` |
| [Unet Loader (GGUF/Advanced)](docs-cn/ports-01.md#node-6) | `UnetLoaderGGUFAdvanced` | 4 / 0 | `MODEL` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-gguf-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-GGUF](https://github.com/city96/ComfyUI-GGUF) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
