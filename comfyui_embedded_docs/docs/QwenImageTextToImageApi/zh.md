# Qwen Image 3 文生图

Qwen Image 3 Text to Image 节点使用 Qwen-Image 3.5 与 3.0 模型，根据文本提示词生成一张或多张图像。你选择模型并提供提示词，节点将以批次形式返回生成的图像。

## 输入

### 通用输入

| 参数 | 描述 | 数据类型 | 必填 | 范围 |
|-----------|-------------|-----------|----------|-------|
| `model` | 要使用的模型（默认："qwen-image-3.0-pro"）。此复合选择器还会提供该模型专属的提示词、宽度和高度；`qwen-image-3.5` 额外提供一个背景选项，且没有负面提示词。 | DYNAMIC_COMBO | 是 | "qwen-image-3.5"<br>"qwen-image-3.0-pro"<br>"qwen-image-3.0" |
| `n` | 要生成的图像数量，以批次形式返回（默认：1）。 | INT | 否 | 1 到 6 |
| `seed` | 用于生成的种子（默认：42）。可设置为在每次生成后自动更新。 | INT | 否 | 0 到 2147483647 |
| `prompt_extend` | 是否使用 AI 辅助增强提示词（默认：true）。高级选项。 | BOOLEAN | 否 | true<br>false |
| `watermark` | 是否在结果中添加 AI 生成水印（默认：false）。高级选项。 | BOOLEAN | 否 | true<br>false |

### qwen-image-3.5 输入

当选中 `qwen-image-3.5` 模型时显示。

| 参数 | 描述 | 数据类型 | 必填 | 范围 |
|-----------|-------------|-----------|----------|-------|
| `prompt` | 描述图像的提示词。支持英文和中文。必须至少包含 1 个字符。 | STRING | 是 | 自由文本 |
| `background` | 背景处理方式（默认："auto"）。`"transparent"` 返回带 alpha 通道的图像，当提示词描述一个孤立主体时效果最佳；`"auto"` 则遵循提示词的描述。 | COMBO | 是 | `"auto"`<br>`"transparent"` |
| `width` | 总像素面积必须在 512x512 到 2560x2560 之间；该面积内的任意宽高比均可。（默认：1024） | INT | 否 | 256 到 2560（步长：16） |
| `height` | 总像素面积必须在 512x512 到 2560x2560 之间；该面积内的任意宽高比均可。（默认：1024） | INT | 否 | 256 到 2560（步长：16） |

### qwen-image-3.0-pro 与 qwen-image-3.0 输入

由 qwen-image-3.0-pro 和 qwen-image-3.0 共用。

| 参数 | 描述 | 数据类型 | 必填 | 范围 |
|-----------|-------------|-----------|----------|-------|
| `prompt` | 描述图像的提示词。支持英文和中文。必须至少包含 1 个字符。 | STRING | 是 | 自由文本 |
| `negative_prompt` | 描述应避免出现的内容的负面提示词（默认：""）。 | STRING | 否 | 自由文本 |
| `width` | 总像素面积必须在 512x512 到 2560x2560 之间；该面积内的任意宽高比均可。（默认：1024） | INT | 否 | 256 到 2560（步长：16） |
| `height` | 总像素面积必须在 512x512 到 2560x2560 之间；该面积内的任意宽高比均可。（默认：1024） | INT | 否 | 256 到 2560（步长：16） |

注意：`model` 输入是一个复合选择器，包含以下子字段：`model`（模型 ID）、`prompt`（必填，必须至少包含 1 个字符）、`negative_prompt`（可选，仅 3.0 模型支持）、`background`（仅 `qwen-image-3.5` 支持）、`width` 和 `height`。`width` 与 `height` 的合计像素面积必须在 262,144 像素（512x512）到 6,553,600 像素（2560x2560）之间，宽高比必须保持在 1:8 到 8:1 之间。当 `background` 为 "transparent" 时，提示词会附带一条位于末尾的指令以请求透明背景，并以 RGBA 形式请求图像。

## 输出

| 输出名称 | 描述 | 数据类型 |
|-------------|-------------|-----------|
| `image` | 生成的图像，以批次形式返回。 | IMAGE |

> 本文档由 AI 生成。如果您发现任何错误或有改进建议，欢迎贡献！ [在 GitHub 上编辑](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/QwenImageTextToImageApi/zh.md)

---
**Source fingerprint (SHA-256):** `47459c09cb46f262de0cf4ad452c7ce30faf145ccb906d5eacd0cb9d50be282e`
