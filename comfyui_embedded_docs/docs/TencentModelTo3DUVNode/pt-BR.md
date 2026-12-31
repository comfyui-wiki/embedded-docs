# Hunyuan3D: Modelo para UV

Este nó utiliza a API Tencent Hunyuan3D para realizar o desdobramento UV em um modelo 3D. Ele recebe um arquivo de modelo 3D como entrada, envia-o para a API para processamento e retorna o modelo processado nos formatos OBJ e FBX, juntamente com uma imagem de textura UV gerada. O modelo de entrada deve ter menos de 30.000 faces.

**Nota:** Este nó está marcado como obsoleto no código-fonte.

## Entradas

| Parâmetro | Descrição | Tipo de Dados | Obrigatório | Faixa |
| --- | --- | --- | --- | --- |
| `modelo_3d` | Modelo 3D de entrada (GLB, OBJ ou FBX). O modelo deve ter menos de 30.000 faces. | FILE3D | Sim | GLB<br>OBJ<br>FBX |
| `semente` | Um valor de semente (padrão: 1). Isso controla se o nó deve ser executado novamente, mas os resultados são não determinísticos independentemente do valor da semente. | INT | Não | 0 a 2147483647 |

## Saídas

| Nome da Saída | Descrição | Tipo de Dados |
| --- | --- | --- |
| `OBJ` | O arquivo de modelo 3D processado no formato OBJ. | FILE3D |
| `FBX` | O arquivo de modelo 3D processado no formato FBX. | FILE3D |
| `imagem UV` | A imagem de textura UV gerada. | IMAGE |

> Esta documentação foi gerada por IA. Se você encontrar erros ou tiver sugestões de melhoria, sinta-se à vontade para contribuir! [Editar no GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TencentModelTo3DUVNode/pt-BR.md)

---
**Source fingerprint (SHA-256):** `b040feae3acf6b22a086b9b60a7f1c6b930666ed4c6ded26c6a607c3f9d00f56`
