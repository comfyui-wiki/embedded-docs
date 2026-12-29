# Apply Morphology

The Morphology node applies various morphological operations to images or masks, which are mathematical operations used to process and analyze shapes. A mask input is returned as a mask. It can perform operations like erosion, dilation, opening, closing, and more using a customizable kernel size to control the effect strength.

## Inputs

| Parameter | Description | Data Type | Required | Range |
| --- | --- | --- | --- | --- |
| `image` | The input image or mask to process | IMAGE or MASK | Yes | - |
| `operation` | The morphological operation to apply (default: "erode") | STRING | Yes | `"erode"`<br>`"dilate"`<br>`"open"`<br>`"close"`<br>`"gradient"`<br>`"bottom_hat"`<br>`"top_hat"` |
| `kernel_size` | The size of the structuring element kernel (default: 3). Must be an odd number. | INT | Yes | 3-999 |

## Outputs

| Output Name | Description | Data Type |
| --- | --- | --- |
| `filtered` | The processed image or mask after applying the morphological operation | IMAGE or MASK |

> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Morphology/en.md)

---
**Source fingerprint (SHA-256):** `0761006b6e794feb4e046cd17e18936d7d6aa4b84cca85deea475a73027aae91`
