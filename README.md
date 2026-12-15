# Prompt Stash

简体中文 · [English](README.en.md)

## 简介

将常用提示词按列表和名称保存，生成前可选择旧版本或暂停修改。

**主要功能**

- 按列表和名称整理提示词
- 支持节点内编辑和上游文本输入
- 分别输出提示词正文和元数据

<a name="catalog"></a>

[查看全部 3 个节点及接线图](#ports)

## 示例

<details>
<summary>保存并复用提示词版本</summary>

把常用的场景或风格描述按名称存入提示词列表。需要修改时，先取出旧版调整措辞，再将正文送入文本编码器，并保留对应的版本信息。

相关节点　[Prompt Stash Saver](#node-3) · [Prompt Stash Manager](#node-1)

![保存并复用提示词版本](docs-cn/art/workflow.svg)

![Prompt Stash Saver 接线图](docs-cn/art/node-003.svg)

</details>

<details>
<summary>直接传递内置提示词</summary>

将 `use_input_text` 和 `pause_to_edit` 都设为 `false`，直接传递 `prompt_text` 的内容。

示例节点　[Prompt Stash Passthrough](#node-2)

![直接传递内置提示词](docs-cn/art/node-002.svg)

</details>

<details>
<summary>用收藏的提示词生成日落场景</summary>

![用收藏的提示词生成日落场景](workflow.png)

</details>

## ComfyUI 工作流

[直接传递内置提示词 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/077-stash-passthrough.json)

预览文本应包含 `rosebud`。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-prompt-stash-offline@1.7.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Prompt Stash Manager`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>Prompt Stash Manager</summary>

工作流标识 `PromptStashManager`　·　菜单 `utils`

![Prompt Stash Manager · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `new_list_name` | `STRING` | 文本 |

</details>

<a name="node-2"></a>

<details>
<summary>Prompt Stash Passthrough</summary>

工作流标识 `PromptStashPassthrough`　·　菜单 `utils`

![Prompt Stash Passthrough · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `use_input_text` | `BOOLEAN` | 布尔值 |
| 可选 | `text` | `STRING` | 接线输入 |
| 可选 | `prompt_text` | `STRING` | 文本 |
| 可选 | `pause_to_edit` | `BOOLEAN` | 布尔值 |
| 输出 1 | `text` | `STRING` | 文本 |

</details>

<a name="node-3"></a>

<details>
<summary>Prompt Stash Saver</summary>

工作流标识 `PromptStashSaver`　·　菜单 `utils`

![Prompt Stash Saver · 接线图](docs-cn/art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `use_input_text` | `BOOLEAN` | 布尔值 |
| 可选 | `text` | `STRING` | 接线输入 |
| 可选 | `prompt_text` | `STRING` | 文本 |
| 可选 | `save_as_key` | `STRING` | 文本 |
| 可选 | `load_saved` | `COMBO` | 下拉选项 |
| 可选 | `prompt_lists` | `COMBO` | 下拉选项 |
| 输出 1 | `text` | `STRING` | 文本 |
| 输出 2 | `meta` | `STRING` | 文本 |

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-prompt-stash-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-Prompt-Stash](https://github.com/phazei/ComfyUI-Prompt-Stash) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
