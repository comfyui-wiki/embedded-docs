# Get Image Size

GetImageSize reads an input image or mask and returns its width, height, and batch size. The node also displays these measured values directly on the node interface.

## Inputs

| Parameter | Description | Data Type | Required | Range |
|-----------|-------------|-----------|----------|-------|
| `image` | The input image or mask from which the width, height, and batch size are extracted | IMAGE or MASK | Yes | - |

## Outputs

| Output Name | Description | Data Type |
|-------------|-------------|-----------|
| `width` | The width of the input image or mask in pixels | INT |
| `height` | The height of the input image or mask in pixels | INT |
| `batch_size` | The number of images or masks contained in the input batch | INT |

> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/GetImageSize/en.md)

---
**Source fingerprint (SHA-256):** `daa1c6f4d13363de04753daa28ebda50dab262d4b687d899a731f96d9f6268fd`
