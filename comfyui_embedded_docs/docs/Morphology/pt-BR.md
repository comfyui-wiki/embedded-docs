# ImageMorphology

O nó Morphology aplica várias operações morfológicas em imagens ou máscaras, que são operações matemáticas usadas para processar e analisar formas. Se a entrada for uma máscara, uma máscara é retornada. Ele pode realizar operações como erosão, dilatação, abertura, fechamento e outras, utilizando um tamanho de kernel personalizável para controlar a intensidade do efeito.

## Entradas

| Parâmetro | Descrição | Tipo de Dado | Obrigatório | Faixa |
| --- | --- | --- | --- | --- |
| `image` | A imagem ou máscara de entrada a ser processada | IMAGE ou MASK | Sim | - |
| `operation` | A operação morfológica a ser aplicada (padrão: "erode") | STRING | Sim | `"erode"`<br>`"dilate"`<br>`"open"`<br>`"close"`<br>`"gradient"`<br>`"bottom_hat"`<br>`"top_hat"` |
| `kernel_size` | O tamanho do kernel do elemento estruturante (padrão: 3). Deve ser um número ímpar. | INT | Sim | 3-999 |

## Saídas

| Nome da Saída | Descrição | Tipo de Dado |
| --- | --- | --- |
| `filtered` | A imagem ou máscara processada após a aplicação da operação morfológica | IMAGE ou MASK |

> Esta documentação foi gerada por IA. Se você encontrar erros ou tiver sugestões de melhoria, sinta-se à vontade para contribuir! [Editar no GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Morphology/pt-BR.md)

---
**Source fingerprint (SHA-256):** `0761006b6e794feb4e046cd17e18936d7d6aa4b84cca85deea475a73027aae91`
