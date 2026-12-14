# Prompt Stash

将常用提示词按列表和名称保存，生成前可选择旧版本或暂停修改。保存节点同时输出正文和相关信息，便于后续复用。

[节点索引](#catalog)　·　[示例工作流 ↗](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/077-stash-passthrough.json)　·　[打包说明](PACKAGING.md)　·　[许可协议](LICENSE)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["建立提示词列表"] --> B["按名称保存常用描述"] --> C["调取旧版并编辑"] --> D["将正文送入文本编码器"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.7.4**　·　**3** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-prompt-stash-offline@1.7.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Prompt Stash Manager**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Prompt Stash Manager](#node-1) | `PromptStashManager` | 0 / 1 | 无输出端口 |
| [Prompt Stash Passthrough](#node-2) | `PromptStashPassthrough` | 0 / 4 | `STRING` |
| [Prompt Stash Saver](#node-3) | `PromptStashSaver` | 0 / 6 | `STRING` |

<a name="node-1"></a>

### Prompt Stash Manager

工作流标识 `PromptStashManager`　·　菜单 `utils`

```mermaid
flowchart LR
    N["Prompt Stash Manager"]
    B["new_list_name · STRING"] -->|可选| N
    N --> Z["无数据输出端口"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `new_list_name` | `STRING` | 文本 |

<a name="node-2"></a>

### Prompt Stash Passthrough

工作流标识 `PromptStashPassthrough`　·　菜单 `utils`

```mermaid
flowchart LR
    N["Prompt Stash Passthrough"]
    B["use_input_text · BOOLEAN<br/>text · STRING<br/>prompt_text · STRING<br/>pause_to_edit · BOOLEAN"] -->|可选| N
    N -->|输出| Z["text · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `use_input_text` | `BOOLEAN` | 布尔值 |
| 可选 | `text` | `STRING` | 接线输入 |
| 可选 | `prompt_text` | `STRING` | 文本 |
| 可选 | `pause_to_edit` | `BOOLEAN` | 布尔值 |
| 输出 1 | `text` | `STRING` | 文本 |

<a name="node-3"></a>

### Prompt Stash Saver

工作流标识 `PromptStashSaver`　·　菜单 `utils`

```mermaid
flowchart LR
    N["Prompt Stash Saver"]
    B["use_input_text · BOOLEAN<br/>text · STRING<br/>prompt_text · STRING<br/>save_as_key · STRING<br/>另有 2 项"] -->|可选| N
    N -->|输出| Z["text · STRING<br/>meta · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

<a name="original"></a>

## 原版说明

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
