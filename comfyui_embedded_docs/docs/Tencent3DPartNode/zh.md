# Hunyuan3D：3D部件

此节点使用腾讯 Hunyuan3D API，根据 3D 模型的结构自动识别并生成其组件。它接受 GLB 或 FBX 模型，进行处理后返回一个新的 GLB 文件。该 GLB 中每个部件对应一个独立对象，每个对象使用各自的颜色。原始贴图和绑定不会被保留。

## 输入
| 参数 | 描述 | 数据类型 | 必需 | 范围 |
|-----------|-------------|-----------|----------|-------|
| `model_3d` | GLB 或 FBX 格式的 3D 模型。模型应少于 30000 个面。 | FILE3D | 是 | GLB, FBX, Any |
| `seed` | 种子控制节点是否应重新运行；无论种子如何，结果都是不确定的。（默认值：0） | INT | 是 | 0 到 2147483647 |

**注意：** `model_3d` 输入仅支持 GLB 或 FBX 格式的文件。如果提供了其他 3D 文件格式，节点将引发错误。

## 输出
| 输出名称 | 描述 | 数据类型 |
|-------------|-------------|-----------|
| `FBX` | 处理后的 3D 模型，以 GLB 文件形式返回。 | FILE3DGLB |

> 本文档由 AI 生成。如果您发现任何错误或有改进建议，欢迎贡献！ [在 GitHub 上编辑](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Tencent3DPartNode/zh.md)

---
**Source fingerprint (SHA-256):** `54b5b9a1185fc061712385c0668f29df168ed5beefcd2ed16598bb5c71a4c37d`
