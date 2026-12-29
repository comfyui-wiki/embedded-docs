# Hunyuan3D: 3D Part

This node uses the Tencent Hunyuan3D API to automatically identify and generate components of a 3D model based on its structure. It accepts a GLB or FBX model, processes it, and returns a new GLB file. The GLB has one object per part, each in its own color. Original textures and rigging are not kept.

## Inputs

| Parameter | Description | Data Type | Required | Range |
|-----------|-------------|-----------|----------|-------|
| `model_3d` | 3D model in GLB or FBX format. Model should have less than 30000 faces. | FILE3D | Yes | GLB, FBX, Any |
| `seed` | Seed controls whether the node should re-run; results are non-deterministic regardless of seed. (default: 0) | INT | Yes | 0 to 2147483647 |

**Note:** The `model_3d` input only supports files in the GLB or FBX format. If a different 3D file format is provided, the node will raise an error.

## Outputs

| Output Name | Description | Data Type |
|-------------|-------------|-----------|
| `GLB` | The processed 3D model, returned as a GLB file. | FILE3DGLB |

> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Tencent3DPartNode/en.md)

---
**Source fingerprint (SHA-256):** `54b5b9a1185fc061712385c0668f29df168ed5beefcd2ed16598bb5c71a4c37d`
