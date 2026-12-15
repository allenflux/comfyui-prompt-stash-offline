# Prompt Stash

[简体中文](README.md) · English

## About

Save named prompts in lists, revisit earlier versions, and pass the selected text directly to an encoder.

**Features**

- Organize prompts into named lists
- Edit text in place or accept it from upstream
- Retrieve prompt text and metadata separately

<a name="catalog"></a>

[Browse all 3 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Save and reuse a prompt revision</summary>

1. Create a prompt list.
2. Save descriptions by name.
3. Retrieve and edit a previous version.
4. Send text to the encoder.

Nodes · [Prompt Stash Saver](#node-3) · [Prompt Stash Manager](#node-1)

![Save and reuse a prompt revision (Chinese diagram)](docs-cn/art/workflow.svg)

![Prompt Stash Saver wiring diagram](docs-cn/art/node-003.svg)

</details>

<details>
<summary>Pass through inline prompt text</summary>

Pass through `prompt_text` with both `use_input_text` and `pause_to_edit` set to `false`.

Example node · [Prompt Stash Passthrough](#node-2)

![Pass through inline prompt text](docs-cn/art/node-002.svg)

</details>

<details>
<summary>Generate a sunset scene from a saved prompt</summary>

![Generate a sunset scene from a saved prompt](workflow.png)

</details>

## ComfyUI workflow

[Pass through inline prompt text · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/077-stash-passthrough.json)

The preview should contain `rosebud`.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-prompt-stash-offline@1.7.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Prompt Stash Manager`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>Prompt Stash Manager</summary>

Workflow ID `PromptStashManager` · Menu `utils`

![Prompt Stash Manager · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `new_list_name` | `STRING` | Text |

</details>

<a name="node-2"></a>

<details>
<summary>Prompt Stash Passthrough</summary>

Workflow ID `PromptStashPassthrough` · Menu `utils`

![Prompt Stash Passthrough · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `use_input_text` | `BOOLEAN` | Boolean |
| Optional | `text` | `STRING` | Connected input |
| Optional | `prompt_text` | `STRING` | Text |
| Optional | `pause_to_edit` | `BOOLEAN` | Boolean |
| Output 1 | `text` | `STRING` | Text |

</details>

<a name="node-3"></a>

<details>
<summary>Prompt Stash Saver</summary>

Workflow ID `PromptStashSaver` · Menu `utils`

![Prompt Stash Saver · wiring diagram](docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `use_input_text` | `BOOLEAN` | Boolean |
| Optional | `text` | `STRING` | Connected input |
| Optional | `prompt_text` | `STRING` | Text |
| Optional | `save_as_key` | `STRING` | Text |
| Optional | `load_saved` | `COMBO` | Dropdown |
| Optional | `prompt_lists` | `COMBO` | Dropdown |
| Output 1 | `text` | `STRING` | Text |
| Output 2 | `meta` | `STRING` | Text |

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
