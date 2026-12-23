# ByteDance Seedance 2.6 de Primeiro-Último-Quadro para Vídeo

Este nó gera um vídeo a partir de uma imagem de primeiro quadro obrigatória e de uma imagem de último quadro opcional, usando os modelos ByteDance Seedance. Você descreve o vídeo com um prompt de texto; o primeiro quadro orienta o início do vídeo e o último quadro orienta o final. Ele suporta Seedance 2.6, Seedance 2.5 e a família Seedance 2.0 (Seedance 2.0, Seedance 2.0 Fast e Seedance 2.0 Mini). Selecionar o modelo `Seedance 2.5 Draft` renderiza, em vez disso, uma pré-visualização rápida em 480p; conecte o `draft_task_id` resultante ao nó ByteDance Seedance 2.5 Draft to Final Video para renderizar o final em 1080p ou 4k.

## Entradas

### Entradas comuns

| Parâmetro | Descrição | Tipo de dados | Obrigatório | Intervalo |
|-----------|-----------|---------------|-------------|-----------|
| `modelo` | Seedance 2.6 para o modelo mais recente, vídeos de 720p a 4k com até 30 segundos; Seedance 2.6 Flash para vídeos de 720p e 1080p de menor custo com até 30 segundos; Seedance 2.5 para vídeos de 480p a 4k com até 30 segundos; Seedance 2.5 Draft para uma pré-visualização rápida em 480p cuja saída `draft_task_id` renderiza o final em 1080p ou 4k no nó ByteDance Seedance 2.5 Draft to Final Video; Seedance 2.5 Flash para vídeos de 480p e 720p com até 30 segundos; Seedance 2.0 para máxima qualidade e 4k; Fast para otimização de velocidade; Mini para a geração mais rápida e de menor custo. Selecionar um modelo revela as entradas específicas do modelo abaixo. | DYNAMIC_COMBO | Sim | `"Seedance 2.6"`<br>`"Seedance 2.6 Flash"`<br>`"Seedance 2.5"`<br>`"Seedance 2.5 Draft"`<br>`"Seedance 2.5 Flash"`<br>`"Seedance 2.0"`<br>`"Seedance 2.0 Fast"`<br>`"Seedance 2.0 Mini"` |
| `primeiro_frame` | Imagem do primeiro quadro para o vídeo. | IMAGE | Não | - |
| `último_frame` | Imagem do último quadro para o vídeo. | IMAGE | Não | - |
| `first_frame_asset_id` | asset_id do Seedance a ser usado como primeiro quadro. Mutuamente exclusivo com a entrada de imagem `first_frame`. O padrão é uma string vazia. | STRING | Não | - |
| `last_frame_asset_id` | asset_id do Seedance a ser usado como último quadro. Mutuamente exclusivo com a entrada de imagem `last_frame`. O padrão é uma string vazia. | STRING | Não | - |
| `semente` | O seed controla se o nó deve ser executado novamente; os resultados são não determinísticos independentemente do seed. O padrão é 0. | INT | Sim | 0 a 2147483647 |
| `marca_d'água` | Se deve adicionar uma marca-d'água ao vídeo. O padrão é False. | BOOLEAN | Sim | False<br>True |

### Entradas do Seedance 2.6

Essas entradas aparecem quando `Seedance 2.6` está selecionado.

| Parâmetro | Descrição | Tipo de dados | Obrigatório | Intervalo |
|-----------|-----------|---------------|-------------|-----------|
| `prompt` | Prompt de texto para geração de vídeo. Coloque as falas entre aspas duplas para orientar o diálogo gerado. | STRING | Sim | - |
| `resolution` | Resolução do vídeo de saída. Use o valor exato em minúsculas `"4k"` para renderizar em 4k. O padrão é 720p. | COMBO | Sim | `"720p"`<br>`"1080p"`<br>`"4k"` |
| `duration` | Duração do vídeo de saída em segundos (4-30). O padrão é 5. | INT | Sim | 4 a 30 |
| `generate_audio` | Ativa a geração de áudio para o vídeo de saída. O padrão é True. | BOOLEAN | Sim | False<br>True |
| `output_format` | Formato de contêiner do vídeo de saída. O padrão é mp4. | COMBO | Sim | `"mp4"` |

### Entradas do Seedance 2.6 Flash

Essas entradas aparecem quando `Seedance 2.6 Flash` está selecionado.

| Parâmetro | Descrição | Tipo de dados | Obrigatório | Intervalo |
|-----------|-----------|---------------|-------------|-----------|
| `prompt` | Prompt de texto para geração de vídeo. Coloque as falas entre aspas duplas para orientar o diálogo gerado. | STRING | Sim | - |
| `resolution` | Resolução do vídeo de saída. (padrão: `"720p"`) | COMBO | Sim | `"720p"`<br>`"1080p"` |
| `duration` | Duração do vídeo de saída em segundos (4-30). O padrão é 5. | INT | Sim | 4 a 30 |
| `generate_audio` | Ativa a geração de áudio para o vídeo de saída. O padrão é True. | BOOLEAN | Sim | False<br>True |
| `output_format` | Formato de contêiner do vídeo de saída. O padrão é mp4. | COMBO | Sim | `"mp4"` |

### Entradas do Seedance 2.5

Essas entradas aparecem quando `Seedance 2.5` está selecionado.

| Parâmetro | Descrição | Tipo de dados | Obrigatório | Intervalo |
|-----------|-----------|---------------|-------------|-----------|
| `prompt` | Prompt de texto para geração de vídeo. Coloque as falas entre aspas duplas para orientar o diálogo gerado. | STRING | Sim | - |
| `resolution` | Resolução do vídeo de saída. O padrão é 720p. Use o valor exato em minúsculas `"4k"` para renderizar em 4k. O modelo Seedance 2.5 Draft renderiza apenas em 480p; para obter 4k, renderize o final do rascunho com o nó ByteDance Seedance 2.5 Draft to Final Video e defina o `resolution` desse nó como `"4k"` (o padrão dele é `"1080p"`). Se você executar o Draft novamente, defina primeiro seu controle de seed como fixo (ou cole o `draft_task_id` do rascunho que você revisou nesse nó); caso contrário, a nova execução cria um novo rascunho e o final não corresponderá ao que você revisou. | COMBO | Sim | `"480p"`<br>`"720p"`<br>`"1080p"`<br>`"4k"` |
| `duration` | Duração do vídeo de saída em segundos (4-30). O padrão é 5. | INT | Sim | 4 a 30 |
| `generate_audio` | Ativa a geração de áudio para o vídeo de saída. O padrão é True. | BOOLEAN | Sim | False<br>True |
| `output_format` | Formato de contêiner do vídeo de saída. O padrão é mp4. | COMBO | Sim | `"mp4"` |

### Entradas do Seedance 2.5 Draft

Essas entradas aparecem quando `Seedance 2.5 Draft` está selecionado. O conjunto de parâmetros corresponde ao do Seedance 2.5 acima, exceto que `resolution` oferece apenas `"480p"` (padrão `"480p"`).

### Entradas do Seedance 2.5 Flash

Essas entradas aparecem quando `Seedance 2.5 Flash` está selecionado.

| Parâmetro | Descrição | Tipo de dados | Obrigatório | Intervalo |
|-----------|-----------|---------------|-------------|-----------|
| `prompt` | Prompt de texto para geração de vídeo. Coloque as falas entre aspas duplas para orientar o diálogo gerado. | STRING | Sim | - |
| `resolution` | Resolução do vídeo de saída. (padrão: `"720p"`) | COMBO | Sim | `"480p"`<br>`"720p"` |
| `duration` | Duração do vídeo de saída em segundos (4-30). O padrão é 5. | INT | Sim | 4 a 30 |
| `generate_audio` | Ativa a geração de áudio para o vídeo de saída. O padrão é True. | BOOLEAN | Sim | False<br>True |
| `output_format` | Formato de contêiner do vídeo de saída. O padrão é mp4. | COMBO | Sim | `"mp4"` |

### Entradas do Seedance 2.0

Essas entradas aparecem quando `Seedance 2.0` está selecionado.

| Parâmetro | Descrição | Tipo de dados | Obrigatório | Intervalo |
|-----------|-----------|---------------|-------------|-----------|
| `prompt` | Prompt de texto para geração de vídeo. | STRING | Sim | - |
| `resolution` | Resolução do vídeo de saída. | COMBO | Sim | `"480p"`<br>`"720p"`<br>`"1080p"`<br>`"4k"` |
| `ratio` | Proporção de aspecto do vídeo de saída. O padrão é `adaptive`, que usa a proporção suportada mais próxima da proporção de aspecto do quadro de entrada. | COMBO | Sim | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | Duração do vídeo de saída em segundos (4-15). O padrão é 7. | INT | Sim | 4 a 15 |
| `generate_audio` | Ativa a geração de áudio para o vídeo de saída. O padrão é True. | BOOLEAN | Sim | False<br>True |

### Entradas do Seedance 2.0 Fast e Seedance 2.0 Mini

Compartilhado por `Seedance 2.0 Fast` e `Seedance 2.0 Mini`.

| Parâmetro | Descrição | Tipo de dados | Obrigatório | Intervalo |
|-----------|-----------|---------------|-------------|-----------|
| `prompt` | Prompt de texto para geração de vídeo. | STRING | Sim | - |
| `resolution` | Resolução do vídeo de saída. | COMBO | Sim | `"480p"`<br>`"720p"` |
| `ratio` | Proporção de aspecto do vídeo de saída. O padrão é `adaptive`, que usa a proporção suportada mais próxima da proporção de aspecto do quadro de entrada. | COMBO | Sim | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | Duração do vídeo de saída em segundos (4-15). O padrão é 7. | INT | Sim | 4 a 15 |
| `generate_audio` | Ativa a geração de áudio para o vídeo de saída. O padrão é True. | BOOLEAN | Sim | False<br>True |

**Restrições de parâmetros**

- Você deve fornecer o primeiro quadro como uma imagem `first_frame` ou como um `first_frame_asset_id`. Fornecer ambos gera um erro; não fornecer nenhum também gera um erro.
- As entradas `last_frame` e `last_frame_asset_id` são opcionais, mas você não pode fornecer ambas para o mesmo quadro.
- Os IDs de asset devem referenciar assets Seedance Image existentes e ativos.
- A entrada `prompt` é obrigatória e não pode estar vazia.
- Toda execução retorna seu ID de tarefa como `draft_task_id`, mas apenas o ID de uma execução de `Seedance 2.5 Draft` pode ser renderizado pelo nó ByteDance Seedance 2.5 Draft to Final Video. Com qualquer outro modelo, a saída deve ser deixada desconectada, caso contrário a execução falha.
- Com `Seedance 2.6`, `Seedance 2.6 Flash`, `Seedance 2.5` e `Seedance 2.5 Flash`, a proporção de aspecto da saída é sempre adaptativa e segue a proporção de aspecto do primeiro quadro, portanto nenhuma entrada `ratio` é exibida.
- Com modelos da família Seedance 2.0 e imagens de quadro locais, as imagens são recortadas centralmente e redimensionadas para a resolução e proporção de saída alvo antes da geração. Quando `ratio` é `adaptive`, a proporção suportada mais próxima da imagem de entrada é usada.
- Imagens de quadro locais são validadas quanto à proporção de aspecto e às dimensões suportadas; imagens muito grandes são reduzidas.

## Saídas

| Nome da saída | Descrição | Tipo de dados |
|---------------|-----------|---------------|
| `output` | O vídeo gerado. | VIDEO |
| `draft_task_id` | ID de tarefa retornado pela execução. Apenas uma execução de `Seedance 2.5 Draft` produz um rascunho que o nó ByteDance Seedance 2.5 Draft to Final Video pode renderizar; com qualquer outro modelo, a saída deve ser deixada desconectada, caso contrário a execução falha. | STRING |

> Esta documentação foi gerada por IA. Se você encontrar erros ou tiver sugestões de melhoria, sinta-se à vontade para contribuir! [Editar no GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ByteDance2FirstLastFrameNode/pt-BR.md)

---
**Source fingerprint (SHA-256):** `4b21af2dbf4291c1eea8f362aae900fa1fd740460e396a41ea446fa46bc60303`
