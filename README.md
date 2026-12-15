# GGUF

简体中文 · [English](README.en.md)

## 简介

在 ComfyUI 工作流中使用 GGUF 模型和文本编码器。

**主要功能**

- 加载 GGUF 格式的量化扩散模型
- 提供单路、双路、三路和四路文本编码器加载器
- 支持基础和高级扩散模型加载模式

<a name="catalog"></a>

[查看全部 6 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>加载量化模型与文本编码器</summary>

相关节点　[Unet Loader (GGUF)](docs-cn/ports-01.md#node-5) · [CLIPLoader (GGUF)](docs-cn/ports-01.md#node-1)

![加载量化模型与文本编码器](docs-cn/art/workflow.svg)

![Unet Loader (GGUF) 接线图](docs-cn/art/node-005.svg)

</details>

## ComfyUI 工作流

在画布上添加 [Unet Loader (GGUF)](docs-cn/ports-01.md#node-5)。

将 GGUF 扩散模型接入采样器，按模型架构需要选择单路至四路文本编码器加载器。提示词完成编码后，将生成的条件一并送入采样流程。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-gguf-offline@2.0.6 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Unet Loader (GGUF)`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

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
