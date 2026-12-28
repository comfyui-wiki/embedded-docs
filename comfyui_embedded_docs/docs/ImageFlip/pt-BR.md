# Espelhar Imagem

O nó ImageFlip inverte imagens ou máscaras ao longo de diferentes eixos. Ele pode inverter uma imagem ou máscara verticalmente ao longo do eixo x ou horizontalmente ao longo do eixo y. Se a entrada for uma máscara, uma máscara é retornada. O nó utiliza operações torch.flip para realizar a inversão com base no método selecionado.

## Entradas

| Parâmetro | Descrição | Tipo de Dados | Obrigatório | Faixa |
| --- | --- | --- | --- | --- |
| `imagem` | A imagem ou máscara de entrada a ser invertida | IMAGE ou MASK | Sim | - |
| `método_de_espelhamento` | A direção da inversão a ser aplicada (padrão: "x-axis: vertically") | STRING | Sim | "x-axis: vertically"<br>"y-axis: horizontally" |

## Saídas

| Nome da Saída | Descrição | Tipo de Dados |
| --- | --- | --- |
| `flipped` | A imagem ou máscara de saída invertida | IMAGE ou MASK |

> Esta documentação foi gerada por IA. Se você encontrar erros ou tiver sugestões de melhoria, sinta-se à vontade para contribuir! [Editar no GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageFlip/pt-BR.md)

---
**Source fingerprint (SHA-256):** `4d05f40e5198c221859d3cfb7b61c6ffdf8a240134a66295fde0d3d05ac30554`
