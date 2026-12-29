# Hunyuan3D: Parte 3D

Este nó usa a API Tencent Hunyuan3D para identificar e gerar automaticamente componentes de um modelo 3D com base em sua estrutura. Ele aceita um modelo GLB ou FBX, processa-o e retorna um novo arquivo GLB. O GLB contém um objeto por peça, cada um com sua própria cor. Texturas e rigging originais não são mantidos.

## Entradas

| Parâmetro | Descrição | Tipo de Dados | Obrigatório | Intervalo |
|-----------|-------------|-----------|----------|-------|
| `modelo_3d` | Modelo 3D no formato GLB ou FBX. O modelo deve ter menos de 30000 faces. | FILE3D | Sim | GLB, FBX, Any |
| `semente` | A seed controla se o nó deve ser executado novamente; os resultados são não determinísticos independentemente da seed. (padrão: 0) | INT | Sim | 0 a 2147483647 |

**Nota:** A entrada `model_3d` suporta apenas arquivos no formato GLB ou FBX. Se um formato de arquivo 3D diferente for fornecido, o nó gerará um erro.

## Saídas

| Nome da Saída | Descrição | Tipo de Dados |
|-------------|-------------|-----------|
| `FBX` | O modelo 3D processado, retornado como um arquivo GLB. | FILE3DGLB |

> Esta documentação foi gerada por IA. Se você encontrar erros ou tiver sugestões de melhoria, sinta-se à vontade para contribuir! [Editar no GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Tencent3DPartNode/pt-BR.md)

---
**Source fingerprint (SHA-256):** `54b5b9a1185fc061712385c0668f29df168ed5beefcd2ed16598bb5c71a4c37d`
