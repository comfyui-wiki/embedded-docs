# Invert Image/Mask

The `ImageInvert` node inverts the colors of an image or the values of a mask, turning each pixel into its complementary value. For an image, each color is replaced by its complementary color on the color wheel, which is useful for creating negative images or visual effects. For a mask, each value is replaced by its inverse (1 minus the value); a mask input is returned as a mask.

## Inputs

| Parameter | Description | Data Type |
| --- | --- | --- |
| `image` | The input image or mask to invert. When an image with an alpha channel is connected, the alpha channel is kept unchanged. | `IMAGE or MASK` |

## Outputs

| Parameter | Description | Data Type |
| --- | --- | --- |
| `inverted` | The inverted image or mask. | `IMAGE or MASK` |

> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageInvert/en.md)
