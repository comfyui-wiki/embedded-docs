# 图像形态学

形态学节点对图像或遮罩应用各种形态学运算，这些运算是一种用于处理和分析形状的数学方法。输入遮罩时返回的也是遮罩。该节点可执行腐蚀、膨胀、开运算、闭运算等操作，并通过可自定义的内核大小来控制效果强度。

## 输入

| 参数 | 描述 | 数据类型 | 是否必填 | 范围 |
| --- | --- | --- | --- | --- |
| `图像` | 待处理的输入图像或遮罩 | IMAGE 或 MASK | 是 | - |
| `操作` | 要应用的形态学运算（默认值："erode"） | STRING | 是 | `"erode"`<br>`"dilate"`<br>`"open"`<br>`"close"`<br>`"gradient"`<br>`"bottom_hat"`<br>`"top_hat"` |
| `核心大小` | 结构元素内核的大小（默认值：3）。必须为奇数。 | INT | 是 | 3-999 |

## 输出

| 输出名称 | 描述 | 数据类型 |
| --- | --- | --- |
| `filtered` | 应用形态学运算后处理完成的图像或遮罩 | IMAGE 或 MASK |

> 本文档由 AI 生成。如果您发现任何错误或有改进建议，欢迎贡献！ [在 GitHub 上编辑](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Morphology/zh.md)

---
**Source fingerprint (SHA-256):** `0761006b6e794feb4e046cd17e18936d7d6aa4b84cca85deea475a73027aae91`
