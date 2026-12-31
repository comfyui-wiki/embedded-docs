# Qwen Image 3 Text to Image

Qwen Image 3 Text to Image gera uma ou mais imagens a partir de um prompt de texto usando os modelos Qwen-Image 3.5 e 3.0. Você seleciona um modelo e fornece um prompt, e o nó retorna as imagens geradas como um lote.

## Entradas

### Entradas comuns

| Parâmetro | Descrição | Tipo de dados | Obrigatório | Faixa |
|-----------|-------------|-----------|----------|-------|
| `model` | Modelo a usar (padrão: "qwen-image-3.0-pro"). Este seletor composto também fornece o prompt, a largura e a altura específicos do modelo; `qwen-image-3.5` adiciona uma opção de fundo e não tem prompt negativo. | DYNAMIC_COMBO | Sim | "qwen-image-3.5"<br>"qwen-image-3.0-pro"<br>"qwen-image-3.0" |
| `n` | Número de imagens a gerar, retornadas como um lote (padrão: 1). | INT | Não | 1 a 6 |
| `seed` | Semente a usar na geração (padrão: 42). Pode ser definida para atualizar automaticamente após cada geração. | INT | Não | 0 a 2147483647 |
| `prompt_extend` | Se deve aprimorar o prompt com assistência de IA (padrão: true). Opção avançada. | BOOLEAN | Não | true<br>false |
| `watermark` | Se deve adicionar uma marca d'água gerada por IA ao resultado (padrão: false). Opção avançada. | BOOLEAN | Não | true<br>false |

### Entradas do qwen-image-3.5

Exibidas quando o modelo `qwen-image-3.5` está selecionado.

| Parâmetro | Descrição | Tipo de dados | Obrigatório | Faixa |
|-----------|-------------|-----------|----------|-------|
| `prompt` | Prompt que descreve a imagem. Suporta inglês e chinês. Deve conter pelo menos 1 caractere. | STRING | Sim | Texto livre |
| `background` | Tratamento do fundo (padrão: "auto"). `"transparent"` retorna uma imagem com canal alfa e funciona melhor quando o prompt descreve um sujeito isolado; `"auto"` segue o prompt. | COMBO | Sim | `"auto"`<br>`"transparent"` |
| `width` | A área total de pixels deve estar entre 512x512 e 2560x2560; qualquer proporção dentro dessa área funciona. (padrão: 1024) | INT | Não | 256 a 2560 (passo 16) |
| `height` | A área total de pixels deve estar entre 512x512 e 2560x2560; qualquer proporção dentro dessa área funciona. (padrão: 1024) | INT | Não | 256 a 2560 (passo 16) |

### Entradas do qwen-image-3.0-pro e qwen-image-3.0

Compartilhadas por qwen-image-3.0-pro e qwen-image-3.0.

| Parâmetro | Descrição | Tipo de dados | Obrigatório | Faixa |
|-----------|-------------|-----------|----------|-------|
| `prompt` | Prompt que descreve a imagem. Suporta inglês e chinês. Deve conter pelo menos 1 caractere. | STRING | Sim | Texto livre |
| `negative_prompt` | Prompt negativo que descreve o que evitar (padrão: ""). | STRING | Não | Texto livre |
| `width` | A área total de pixels deve estar entre 512x512 e 2560x2560; qualquer proporção dentro dessa área funciona. (padrão: 1024) | INT | Não | 256 a 2560 (passo 16) |
| `height` | A área total de pixels deve estar entre 512x512 e 2560x2560; qualquer proporção dentro dessa área funciona. (padrão: 1024) | INT | Não | 256 a 2560 (passo 16) |

Observação: a entrada `model` é um seletor composto com os subcampos `model` (ID do modelo), `prompt` (obrigatório, deve conter pelo menos 1 caractere), `negative_prompt` (opcional, apenas modelos 3.0), `background` (apenas `qwen-image-3.5`), `width` e `height`. A área combinada de pixels de `width` e `height` deve estar entre 262.144 pixels (512x512) e 6.553.600 pixels (2560x2560), e a proporção deve permanecer entre 1:8 e 8:1. Quando `background` é "transparent", o prompt é enviado com uma instrução final pedindo um fundo transparente e a imagem é solicitada em RGBA.

## Saídas

| Nome da saída | Descrição | Tipo de dados |
|-------------|-------------|-----------|
| `image` | A imagem ou imagens geradas, retornadas como um lote. | IMAGE |

> Esta documentação foi gerada por IA. Se você encontrar erros ou tiver sugestões de melhoria, sinta-se à vontade para contribuir! [Editar no GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/QwenImageTextToImageApi/pt-BR.md)

---
**Source fingerprint (SHA-256):** `47459c09cb46f262de0cf4ad452c7ce30faf145ccb906d5eacd0cb9d50be282e`
