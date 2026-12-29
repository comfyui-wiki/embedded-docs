# Obter Tamanho da Imagem

O nó GetImageSize lê uma imagem ou máscara de entrada e retorna sua largura, altura e tamanho do lote. O nó também exibe esses valores medidos diretamente na interface do nó.

## Entradas

| Parâmetro | Descrição | Tipo de Dados | Obrigatório | Intervalo |
|-----------|-------------|-----------|----------|-------|
| `imagem` | A imagem ou máscara de entrada da qual a largura, altura e tamanho do lote são extraídos | IMAGE ou MASK | Sim | - |

## Saídas

| Nome da Saída | Descrição | Tipo de Dados |
|-------------|-------------|-----------|
| `largura` | A largura da imagem ou máscara de entrada em pixels | INT |
| `altura` | A altura da imagem ou máscara de entrada em pixels | INT |
| `tamanho_do_lote` | O número de imagens ou máscaras contidas no lote de entrada | INT |

> Esta documentação foi gerada por IA. Se você encontrar erros ou tiver sugestões de melhoria, sinta-se à vontade para contribuir! [Editar no GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/GetImageSize/pt-BR.md)

---
**Source fingerprint (SHA-256):** `daa1c6f4d13363de04753daa28ebda50dab262d4b687d899a731f96d9f6268fd`
