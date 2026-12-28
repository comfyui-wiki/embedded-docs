# Flip Image

The ImageFlip node flips images or masks along different axes. It can flip an image or mask vertically along the x-axis or horizontally along the y-axis. A mask input is returned as a mask. The node uses torch.flip operations to perform the flipping based on the selected method.

## Inputs

| Parameter | Description | Data Type | Required | Range |
| --- | --- | --- | --- | --- |
| `image` | The input image or mask to be flipped | IMAGE or MASK | Yes | - |
| `flip_method` | The flipping direction to apply (default: "x-axis: vertically") | STRING | Yes | "x-axis: vertically"<br>"y-axis: horizontally" |

## Outputs

| Output Name | Description | Data Type |
| --- | --- | --- |
| `flipped` | The flipped output image or mask | IMAGE or MASK |

> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageFlip/en.md)

---
**Source fingerprint (SHA-256):** `4d05f40e5198c221859d3cfb7b61c6ffdf8a240134a66295fde0d3d05ac30554`
