# Hunyuan3D: Parte 3D

Este nodo utiliza la API Tencent Hunyuan3D para identificar y generar automáticamente los componentes de un modelo 3D según su estructura. Acepta un modelo GLB o FBX, lo procesa y devuelve un nuevo archivo GLB. El GLB tiene un objeto por pieza, cada uno con su propio color. Las texturas y el rigging originales no se conservan.

## Entradas

| Parámetro | Descripción | Tipo de datos | Requerido | Rango |
|-----------|-------------|---------------|-----------|-------|
| `modelo_3d` | Modelo 3D en formato GLB o FBX. El modelo debe tener menos de 30000 caras. | FILE3D | Sí | GLB, FBX, Any |
| `semilla` | La semilla controla si el nodo debe volver a ejecutarse; los resultados son no deterministas independientemente de la semilla. (predeterminado: 0) | INT | Sí | 0 a 2147483647 |

**Nota:** La entrada `model_3d` solo admite archivos en formato GLB o FBX. Si se proporciona un formato de archivo 3D diferente, el nodo generará un error.

## Salidas

| Nombre de salida | Descripción | Tipo de datos |
|------------------|-------------|---------------|
| `FBX` | El modelo 3D procesado, devuelto como archivo GLB. | FILE3DGLB |

> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Tencent3DPartNode/es.md)

---
**Source fingerprint (SHA-256):** `54b5b9a1185fc061712385c0668f29df168ed5beefcd2ed16598bb5c71a4c37d`
