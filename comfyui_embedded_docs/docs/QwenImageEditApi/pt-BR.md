# Qwen Image 3 Edit

Este nó usa os modelos Qwen-Image 3.5 e 3.0 para editar ou combinar imagens de referência guiado por um prompt de texto. Os modelos 3.0 aceitam até 3 imagens de referência, enquanto `qwen-image-3.5` aceita até 10 e adiciona um `mode` de edição. Você seleciona um modelo, fornece o prompt e as imagens de referência, e o nó retorna uma ou mais imagens geradas.

## Entradas

### Entradas comuns

| Parâmetro | Descrição | Tipo de Dados | Obrigatório | Intervalo |
|-----------|-----------|---------------|-------------|-----------|
| `model` | Modelo a usar. Esta seleção também inclui o prompt de texto, as entradas de imagem de referência e opções específicas do modelo, como um prompt negativo opcional. | DYNAMIC_COMBO | Sim | "qwen-image-3.5"<br>"qwen-image-3.0-pro"<br>"qwen-image-3.0" |
| `size` | Resolução de saída. "match input" reutiliza o tamanho da primeira imagem de referência, "auto" permite que o modelo escolha um tamanho com a mesma proporção de aspecto, "custom" define largura e altura explícitas. | DYNAMIC_COMBO | Sim | "match input"<br>"auto"<br>"custom" |
| `n` | Número de imagens a gerar, retornadas como um lote. (padrão: 1) | INT | Não | 1 a 6 |
| `seed` | Semente a usar para a geração. (padrão: 42) | INT | Não | 0 a 2147483647 |
| `prompt_extend` | Se deve aprimorar o prompt com assistência de IA. (padrão: True) | BOOLEAN | Não | True<br>False |
| `watermark` | Se deve adicionar uma marca d'água gerada por IA ao resultado. (padrão: False) | BOOLEAN | Não | True<br>False |

### Entradas do qwen-image-3.5

Exibido quando o modelo `qwen-image-3.5` está selecionado.

| Parâmetro | Descrição | Tipo de Dados | Obrigatório | Intervalo |
|-----------|-----------|---------------|-------------|-----------|
| `images` | Slot expansível: conecte de 1 a 10 imagens de referência (`image_1` a `image_10`). Referencie-as no prompt como @Image1, @Image2 e assim por diante, numeradas na ordem de entrada; uma entrada em lote conta uma vez por imagem. | IMAGE | Sim | 1 a 10 |
| `prompt` | Instruções de edição. Suporta inglês e chinês, e referências no estilo @Image1 às imagens de entrada. (padrão: "") | STRING | Sim | - |
| `mode` | Modo de edição (padrão: "standard"). `"standard"` realiza uma edição normal. `"consistent"` tenta manter inalterado tudo fora da edição solicitada e não pode remover o fundo; com várias imagens, o prompt decide qual delas é editada e, com `prompt_extend` desativado, é sempre a primeira imagem. `"transparent"` retorna uma imagem com canal alfa. | COMBO | Sim | `"standard"`<br>`"consistent"`<br>`"transparent"` |

### Entradas do qwen-image-3.0-pro e do qwen-image-3.0

Ambos os modelos compartilham os mesmos subparâmetros.

| Parâmetro | Descrição | Tipo de Dados | Obrigatório | Intervalo |
|-----------|-----------|---------------|-------------|-----------|
| `prompt` | Instruções de edição. Suporta inglês e chinês, e referências no estilo @Image1 às imagens de entrada. (padrão: "") | STRING | Sim | - |
| `negative_prompt` | Prompt negativo descrevendo o que evitar. (padrão: "") | STRING | Não | - |

### Entradas de referência (qwen-image-3.0-pro e qwen-image-3.0)

| Parâmetro | Descrição | Tipo de Dados | Obrigatório | Intervalo |
|-----------|-----------|---------------|-------------|-----------|
| `images` | Slot expansível: conecte de 1 a 3 imagens de referência (`image_1`, `image_2`, `image_3`). Referencie-as no prompt como @Image1, @Image2, @Image3, numeradas na ordem de entrada; uma entrada em lote conta uma vez por imagem. | IMAGE | Sim | 1 a 3 |

### Entradas de tamanho personalizado

Exibido quando `size` está definido como "custom".

| Parâmetro | Descrição | Tipo de Dados | Obrigatório | Intervalo |
|-----------|-----------|---------------|-------------|-----------|
| `width` | Largura de saída. A área total em pixels deve estar entre 512x512 e 2448x2448; qualquer proporção de aspecto dentro dessa área funciona. (padrão: 1024) | INT | Sim (quando `size` é "custom") | 256 a 2560, passo 16 |
| `height` | Altura de saída. A área total em pixels deve estar entre 512x512 e 2448x2448; qualquer proporção de aspecto dentro dessa área funciona. (padrão: 1024) | INT | Sim (quando `size` é "custom") | 256 a 2560, passo 16 |

### Restrições

- O prompt de texto é obrigatório e deve conter pelo menos um caractere.
- O número máximo de imagens de referência depende do modelo: 3 para `qwen-image-3.0-pro` e `qwen-image-3.0`, 10 para `qwen-image-3.5`. Um erro é gerado se mais imagens forem fornecidas (uma entrada em lote conta uma vez por imagem).
- Quando `size` está definido como "custom", valores explícitos de largura e altura devem ser fornecidos e são validados: a área total em pixels deve estar entre 262.144 (512x512) e 5.992.704 (2448x2448) pixels, e a proporção de aspecto deve estar entre 1:8 e 8:1.
- Quando `size` está definido como "match input", pelo menos uma imagem de referência é obrigatória, pois as dimensões da primeira imagem de referência são usadas; as dimensões são redimensionadas para se ajustar à área suportada e à faixa de proporção de aspecto.
- Quando `size` está definido como "auto", o modelo escolhe o tamanho de saída (1,9–4,2 megapixels), preservando a proporção de aspecto da entrada.
- As referências no prompt usam @Image1, @Image2 e assim por diante, numeradas na ordem de entrada; uma referência a um índice maior que o número de imagens conectadas gera um erro. As tags são reconhecidas apenas em limites de palavra, portanto endereços como user@image1.com são deixados inalterados.
- Com `qwen-image-3.5`, cada imagem de referência é enviada como um arquivo com seu canal alfa preservado: a imagem é reduzida para se ajustar a 2448x2448 pixels como PNG, depois para 2048x2048 pixels como PNG e, em seguida, para 2048x2048 pixels como WebP, usando a primeira forma dentro do limite de 10 MB da API. Os modelos 3.0 enviam cada imagem como um data URI inline, reduzida para no máximo 2048x2048 pixels e recodificada como JPEG se o PNG exceder o limite de tamanho da API.
- Com `qwen-image-3.5`, `mode` seleciona o comportamento de edição: "standard" realiza uma edição normal; "consistent" tenta manter inalterado tudo fora da edição solicitada e não pode remover o fundo (imagens de referência que têm canal alfa são achatadas sobre branco primeiro e, com várias imagens, o prompt decide qual delas é editada, ou a primeira imagem quando `prompt_extend` está desativado); "transparent" retorna uma imagem com canal alfa e envia o prompt com uma instrução final solicitando um fundo transparente.

## Saídas

| Nome da Saída | Descrição | Tipo de Dados |
|---------------|-----------|---------------|
| `IMAGE` | A imagem ou imagens geradas retornadas como um lote. Até `n` imagens são retornadas. | IMAGE |

> Esta documentação foi gerada por IA. Se você encontrar erros ou tiver sugestões de melhoria, sinta-se à vontade para contribuir! [Editar no GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/QwenImageEditApi/pt-BR.md)

---
**Source fingerprint (SHA-256):** `070635495e3545d339a1cbd0b2e6f0c4ef4af22d26175778ae9e120fb30f549d`
