# 图像翻转

ImageFlip 节点可沿不同轴翻转图像或遮罩。它能够沿 x 轴垂直翻转图像或遮罩，或沿 y 轴水平翻转图像或遮罩。输入遮罩时返回的也是遮罩。该节点基于所选方法，使用 `torch.flip` 操作执行翻转。

## 输入

| 参数 | 描述 | 数据类型 | 是否必填 | 范围 |
| --- | --- | --- | --- | --- |
| `图像` | 待翻转的输入图像或遮罩 | IMAGE 或 MASK | 是 | - |
| `翻转方法` | 应用的翻转方向（默认值："x-axis: vertically"） | STRING | 是 | "x-axis: vertically"<br>"y-axis: horizontally" |

## 输出

| 输出名称 | 描述 | 数据类型 |
| --- | --- | --- |
| `flipped` | 翻转后的输出图像或遮罩 | IMAGE 或 MASK |

> 本文档由 AI 生成。如果您发现任何错误或有改进建议，欢迎贡献！ [在 GitHub 上编辑](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageFlip/zh.md)

---
**Source fingerprint (SHA-256):** `4d05f40e5198c221859d3cfb7b61c6ffdf8a240134a66295fde0d3d05ac30554`
