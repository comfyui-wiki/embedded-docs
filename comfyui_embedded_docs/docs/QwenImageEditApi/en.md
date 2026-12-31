# Qwen Image 3 Edit

This node uses the Qwen-Image 3.5 and 3.0 models to edit or combine reference images guided by a text prompt. The 3.0 models accept up to 3 reference images, while `qwen-image-3.5` accepts up to 10 and adds an editing `mode`. You select a model, provide the prompt and reference images, and the node returns one or more generated images.

## Inputs

### Common Inputs

| Parameter | Description | Data Type | Required | Range |
|-----------|-------------|-----------|----------|-------|
| `model` | Model to use. This selection also includes the text prompt, the reference image inputs, and model-specific options such as an optional negative prompt. | DYNAMIC_COMBO | Yes | "qwen-image-3.5"<br>"qwen-image-3.0-pro"<br>"qwen-image-3.0" |
| `size` | Output resolution. "match input" reuses the first reference image's size, "auto" lets the model pick a size with the same aspect ratio, "custom" sets an explicit width and height. | DYNAMIC_COMBO | Yes | "match input"<br>"auto"<br>"custom" |
| `n` | Number of images to generate, returned as a batch. (default: 1) | INT | No | 1 to 6 |
| `seed` | Seed to use for generation. (default: 42) | INT | No | 0 to 2147483647 |
| `prompt_extend` | Whether to enhance the prompt with AI assistance. (default: True) | BOOLEAN | No | True<br>False |
| `watermark` | Whether to add an AI-generated watermark to the result. (default: False) | BOOLEAN | No | True<br>False |

### qwen-image-3.5 Inputs

Shown when the `qwen-image-3.5` model is selected.

| Parameter | Description | Data Type | Required | Range |
|-----------|-------------|-----------|----------|-------|
| `images` | Growable slot: connect 1 to 10 reference images (`image_1` to `image_10`). Refer to them in the prompt as @Image1, @Image2, and so on, numbered in input order; a batched input counts once per image. | IMAGE | Yes | 1 to 10 |
| `prompt` | Editing instructions. Supports English and Chinese, and @Image1-style references to the input images. (default: "") | STRING | Yes | - |
| `mode` | Editing mode (default: "standard"). `"standard"` performs a normal edit. `"consistent"` tries to keep everything outside the requested edit unchanged and cannot remove the background; with several images the prompt decides which one is edited, and with `prompt_extend` disabled it is always the first image. `"transparent"` returns an image with an alpha channel. | COMBO | Yes | `"standard"`<br>`"consistent"`<br>`"transparent"` |

### qwen-image-3.0-pro and qwen-image-3.0 Inputs

Both models share the same sub-parameters.

| Parameter | Description | Data Type | Required | Range |
|-----------|-------------|-----------|----------|-------|
| `prompt` | Editing instructions. Supports English and Chinese, and @Image1-style references to the input images. (default: "") | STRING | Yes | - |
| `negative_prompt` | Negative prompt describing what to avoid. (default: "") | STRING | No | - |

### Reference Inputs (qwen-image-3.0-pro and qwen-image-3.0)

| Parameter | Description | Data Type | Required | Range |
|-----------|-------------|-----------|----------|-------|
| `images` | Growable slot: connect 1 to 3 reference images (`image_1`, `image_2`, `image_3`). Refer to them in the prompt as @Image1, @Image2, @Image3, numbered in input order; a batched input counts once per image. | IMAGE | Yes | 1 to 3 |

### Custom Size Inputs

Shown when `size` is set to "custom".

| Parameter | Description | Data Type | Required | Range |
|-----------|-------------|-----------|----------|-------|
| `width` | Output width. The total pixel area must be between 512x512 and 2448x2448; any aspect ratio within that area works. (default: 1024) | INT | Yes (when `size` is "custom") | 256 to 2560, step 16 |
| `height` | Output height. The total pixel area must be between 512x512 and 2448x2448; any aspect ratio within that area works. (default: 1024) | INT | Yes (when `size` is "custom") | 256 to 2560, step 16 |

### Constraints

- The text prompt is required and must contain at least one character.
- The maximum number of reference images depends on the model: 3 for `qwen-image-3.0-pro` and `qwen-image-3.0`, 10 for `qwen-image-3.5`. An error is raised if more are provided (a batched input counts once per image).
- When `size` is set to "custom", explicit width and height values must be provided and are validated: the total pixel area must be between 262,144 (512x512) and 5,992,704 (2448x2448) pixels, and the aspect ratio must be between 1:8 and 8:1.
- When `size` is set to "match input", at least one reference image is required because the first reference image's dimensions are used; the dimensions are scaled to fit the supported area and aspect ratio range.
- When `size` is set to "auto", the model picks the output size (1.9-4.2 megapixels) while preserving the input aspect ratio.
- Prompt references use @Image1, @Image2, and so on, numbered in input order; a reference to an index higher than the number of connected images raises an error. Tags are recognized only at word boundaries, so addresses like user@image1.com are left unchanged.
- With `qwen-image-3.5`, each reference image is uploaded as a file with its alpha channel kept: the image is downscaled to fit 2448x2448 pixels as PNG, then to 2048x2048 pixels as PNG, then to 2048x2048 pixels as WebP, using the first form within the API's 10 MB limit. The 3.0 models send each image as an inline data URI, downscaled to at most 2048x2048 pixels and re-encoded as JPEG if the PNG exceeds the API size limit.
- With `qwen-image-3.5`, `mode` selects the editing behaviour: "standard" performs a normal edit; "consistent" tries to keep everything outside the requested edit unchanged and cannot remove the background (reference images that have an alpha channel are flattened onto white first, and with several images the prompt decides which one is edited, or the first image when `prompt_extend` is off); "transparent" returns an image with an alpha channel and sends the prompt with a trailing instruction asking for a transparent background.

## Outputs

| Output Name | Description | Data Type |
|-------------|-------------|-----------|
| `IMAGE` | The generated image or images returned as a batch. Up to `n` images are returned. | IMAGE |

> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/QwenImageEditApi/en.md)

---
**Source fingerprint (SHA-256):** `070635495e3545d339a1cbd0b2e6f0c4ef4af22d26175778ae9e120fb30f549d`
