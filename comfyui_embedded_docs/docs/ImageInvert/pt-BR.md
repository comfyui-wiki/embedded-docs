# Inverter Imagem/Máscara

O nó `ImageInvert` inverte as cores de uma imagem ou os valores de uma máscara, transformando cada pixel em seu valor complementar. Para uma imagem, cada cor é substituída pela sua cor complementar no círculo cromático, o que é útil para criar imagens negativas ou efeitos visuais. Para uma máscara, cada valor é substituído pelo seu inverso (1 menos o valor); se a entrada for uma máscara, uma máscara é retornada.

## Entradas

| Parâmetro | Descrição | Tipo de Dados |
| --- | --- | --- |
| `imagem` | A imagem ou máscara de entrada a ser invertida. Quando uma imagem com canal alfa é conectada, o canal alfa permanece inalterado. | `IMAGE ou MASK` |

## Saídas

| Parâmetro | Descrição | Tipo de Dados |
| --- | --- | --- |
| `inverted` | A imagem ou máscara invertida. | `IMAGE ou MASK` |

> Esta documentação foi gerada por IA. Se você encontrar erros ou tiver sugestões de melhoria, sinta-se à vontade para contribuir! [Editar no GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageInvert/pt-BR.md)
