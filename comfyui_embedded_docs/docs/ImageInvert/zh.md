# 反转图像/遮罩

`ImageInvert` 节点用于反转图像的颜色或遮罩的数值，将每个像素转换为其互补值。对于图像，每个颜色值都会被替换为色轮上的互补色，这适用于创建负片图像或视觉效果。对于遮罩，每个数值都会被替换为其反值（1 减去该值）；输入遮罩时返回的也是遮罩。

## 输入

| 参数 | 描述 | 数据类型 |
| --- | --- | --- |
| `图像` | 要反转的输入图像或遮罩。当连接带 Alpha 通道的图像时，Alpha 通道保持不变。 | `IMAGE 或 MASK` |

## 输出

| 参数 | 描述 | 数据类型 |
| --- | --- | --- |
| `inverted` | 反转后的图像或遮罩。 | `IMAGE 或 MASK` |

> 本文档由 AI 生成。如果您发现任何错误或有改进建议，欢迎贡献！ [在 GitHub 上编辑](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageInvert/zh.md)
