# ByteDance Seedance 2.6 文本转视频

此节点使用字节跳动的 Seedance 2.6、2.5 或 2.0 模型，根据文本提示词生成视频。它会将提示词发送到所选模型，等待视频处理完成，并返回生成的视频文件。选择 `Seedance 2.5 Draft` 模型时，则会改为渲染一个快速的 480p 预览；将生成的 `draft_task_id` 连接到 ByteDance Seedance 2.5 Draft to Final Video 节点，即可渲染 1080p 或 4k 成片。

## 输入

### 通用输入

| 参数 | 描述 | 数据类型 | 是否必填 | 取值范围 |
|-----------|-------------|-----------|----------|-------|
| `模型` | 用于视频生成的 Seedance 模型。Seedance 2.6 是最新模型，支持 720p 到 4k 视频，时长最长 30 秒，并输出 mp4；Seedance 2.6 Flash 面向更低成本的 720p 和 1080p 视频，时长最长 30 秒；Seedance 2.5 支持 480p 到 4k 视频，时长最长 30 秒，并输出 mp4；Seedance 2.5 Draft 渲染一个快速的 480p 预览，其 `draft_task_id` 输出可在 ByteDance Seedance 2.5 Draft to Final Video 节点中渲染 1080p 或 4k 成片；Seedance 2.5 Flash 用于 480p 和 720p 视频，时长最长 30 秒；Seedance 2.0 用于追求最高质量和 4k；Seedance 2.0 Fast 用于速度优化；Seedance 2.0 Mini 用于最快、成本最低的生成。选择模型后会显示更多输入项，用于设置提示词、分辨率、宽高比、时长和音频生成。 | DYNAMIC_COMBO | 是 | `"Seedance 2.6"`<br>`"Seedance 2.6 Flash"`<br>`"Seedance 2.5"`<br>`"Seedance 2.5 Draft"`<br>`"Seedance 2.5 Flash"`<br>`"Seedance 2.0"`<br>`"Seedance 2.0 Fast"`<br>`"Seedance 2.0 Mini"` |
| `种子` | 控制节点是否重新运行；无论种子如何，结果都是非确定性的。（默认：0） | INT | 否 | 0 到 2147483647 |
| `水印` | 是否在视频中添加水印。（默认：False）这是一个高级设置。 | BOOLEAN | 否 | True / False |

### Seedance 2.6 输入

当选择 `Seedance 2.6` 时会出现这些输入。

| 参数 | 描述 | 数据类型 | 是否必填 | 取值范围 |
|-----------|-------------|-----------|----------|-------|
| `prompt` | 用于视频生成的文本提示词。将台词放在双引号中，以引导生成的对话。 | STRING | 是 | — |
| `resolution` | 输出视频的分辨率。使用精确的小写值 `"4k"` 以 4k 渲染。（默认：`"720p"`） | COMBO | 是 | `"720p"`<br>`"1080p"`<br>`"4k"` |
| `ratio` | 输出视频的宽高比。（默认：`"16:9"`） | COMBO | 是 | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | 输出视频的时长，单位为秒。（默认：5） | INT | 是 | 4 到 30 |
| `generate_audio` | 为输出视频启用音频生成。（默认：True） | BOOLEAN | 是 | True / False |
| `output_format` | 输出视频的容器格式。（默认：`"mp4"`） | COMBO | 是 | `"mp4"` |

### Seedance 2.6 Flash 输入

当选择 `Seedance 2.6 Flash` 时会出现这些输入。

| 参数 | 描述 | 数据类型 | 是否必填 | 取值范围 |
|-----------|-------------|-----------|----------|-------|
| `prompt` | 用于视频生成的文本提示词。将台词放在双引号中，以引导生成的对话。 | STRING | 是 | — |
| `resolution` | 输出视频的分辨率。（默认：`"720p"`） | COMBO | 是 | `"720p"`<br>`"1080p"` |
| `ratio` | 输出视频的宽高比。（默认：`"16:9"`） | COMBO | 是 | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | 输出视频的时长，单位为秒。（默认：5） | INT | 是 | 4 到 30 |
| `generate_audio` | 为输出视频启用音频生成。（默认：True） | BOOLEAN | 是 | True / False |
| `output_format` | 输出视频的容器格式。（默认：`"mp4"`） | COMBO | 是 | `"mp4"` |

### Seedance 2.5 输入

| 参数 | 描述 | 数据类型 | 是否必填 | 取值范围 |
|-----------|-------------|-----------|----------|-------|
| `prompt` | 用于视频生成的文本提示词。将台词放在双引号中，以引导生成的对话。 | STRING | 是 | — |
| `resolution` | 输出视频的分辨率。使用精确的小写值 `"4k"` 以 4k 渲染。Seedance 2.5 Draft 模型仅渲染 480p；如需 4k，请使用 ByteDance Seedance 2.5 Draft to Final Video 节点渲染草稿的成片，并将该节点的 `resolution` 设为 `"4k"`（其默认为 `"1080p"`）。如果重新运行 Draft，请先将其种子控制设为固定值（或把已审阅草稿的 `draft_task_id` 粘贴到该节点中）；否则重新运行会生成新的草稿，成片将与你审阅的草稿不一致。（默认：`"720p"`） | COMBO | 是 | `"480p"`<br>`"720p"`<br>`"1080p"`<br>`"4k"` |
| `ratio` | 输出视频的宽高比。（默认：`"16:9"`） | COMBO | 是 | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | 输出视频的时长，单位为秒。（默认：5） | INT | 是 | 4 到 30 |
| `generate_audio` | 为输出视频启用音频生成。（默认：True） | BOOLEAN | 是 | True / False |
| `output_format` | 输出视频的容器格式。（默认：`"mp4"`） | COMBO | 是 | `"mp4"` |

### Seedance 2.5 Draft 输入

当选择 `Seedance 2.5 Draft` 时会出现这些输入。参数集与上方的 Seedance 2.5 相同，只是 `resolution` 仅提供 `"480p"`（默认 `"480p"`）。

### Seedance 2.5 Flash 输入

当选择 `Seedance 2.5 Flash` 时会出现这些输入。

| 参数 | 描述 | 数据类型 | 是否必填 | 取值范围 |
|-----------|-------------|-----------|----------|-------|
| `prompt` | 用于视频生成的文本提示词。将台词放在双引号中，以引导生成的对话。 | STRING | 是 | — |
| `resolution` | 输出视频的分辨率。（默认：`"720p"`） | COMBO | 是 | `"480p"`<br>`"720p"` |
| `ratio` | 输出视频的宽高比。（默认：`"16:9"`） | COMBO | 是 | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | 输出视频的时长，单位为秒。（默认：5） | INT | 是 | 4 到 30 |
| `generate_audio` | 为输出视频启用音频生成。（默认：True） | BOOLEAN | 是 | True / False |
| `output_format` | 输出视频的容器格式。（默认：`"mp4"`） | COMBO | 是 | `"mp4"` |

### Seedance 2.0 输入

| 参数 | 描述 | 数据类型 | 是否必填 | 取值范围 |
|-----------|-------------|-----------|----------|-------|
| `prompt` | 用于视频生成的文本提示词。 | STRING | 是 | — |
| `resolution` | 输出视频的分辨率。 | COMBO | 是 | `"480p"`<br>`"720p"`<br>`"1080p"`<br>`"4k"` |
| `ratio` | 输出视频的宽高比。（默认：`"16:9"`） | COMBO | 是 | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | 输出视频的时长，单位为秒。（默认：7） | INT | 是 | 4 到 15 |
| `generate_audio` | 为输出视频启用音频生成。（默认：True） | BOOLEAN | 是 | True / False |

### Seedance 2.0 Fast 和 Seedance 2.0 Mini 输入

由 Seedance 2.0 Fast 和 Seedance 2.0 Mini 共用；两个模型暴露的参数相同。

| 参数 | 描述 | 数据类型 | 是否必填 | 取值范围 |
|-----------|-------------|-----------|----------|-------|
| `prompt` | 用于视频生成的文本提示词。 | STRING | 是 | — |
| `resolution` | 输出视频的分辨率。 | COMBO | 是 | `"480p"`<br>`"720p"` |
| `ratio` | 输出视频的宽高比。（默认：`"16:9"`） | COMBO | 是 | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | 输出视频的时长，单位为秒。（默认：7） | INT | 是 | 4 到 15 |
| `generate_audio` | 为输出视频启用音频生成。（默认：True） | BOOLEAN | 是 | True / False |

**注意：** `model` 选择器是动态的；各模型小节下的输入项会在选中该模型时出现。移除空白字符后，提示词长度必须至少为 1 个字符。分辨率和时长限制取决于所选模型：Seedance 2.5 支持 480p/720p/1080p/4k 和 4 到 30 秒，Seedance 2.0 支持 480p/720p/1080p/4k 和 4 到 15 秒，Seedance 2.0 Fast 和 Seedance 2.0 Mini 仅支持 480p/720p 和 4 到 15 秒；Seedance 2.5 Draft 仅支持 480p 和 4 到 30 秒。Seedance 2.5 Flash 支持 480p/720p 和 4 到 30 秒。Seedance 2.6 支持 720p/1080p/4k 和 4 到 30 秒。Seedance 2.6 Flash 支持 720p/1080p 和 4 到 30 秒。每次运行都会将其任务 ID 作为 `draft_task_id` 返回，但只有 `Seedance 2.5 Draft` 运行的 ID 才能被 ByteDance Seedance 2.5 Draft to Final Video 节点渲染，因此使用其他模型时必须将该输出保持未连接状态，否则运行会失败。`seed` 值仅控制节点是否重新运行，并不会使结果变为确定性。

## 输出

| 输出名称 | 描述 | 数据类型 |
|-------------|-------------|-----------|
| `video` | 生成的视频文件。 | VIDEO |
| `draft_task_id` | 运行返回的任务 ID。只有 `Seedance 2.5 Draft` 运行才会生成可被 ByteDance Seedance 2.5 Draft to Final Video 节点渲染的草稿；使用其他模型时必须将该输出保持未连接状态，否则运行会失败。 | STRING |

> 本文档由 AI 生成。如果您发现任何错误或有改进建议，欢迎贡献！ [在 GitHub 上编辑](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ByteDance2TextToVideoNode/zh.md)

---
**Source fingerprint (SHA-256):** `642d6e52163473566b9013804d026d3fc2e435aa870532923c5ab684e0fc9f62`
