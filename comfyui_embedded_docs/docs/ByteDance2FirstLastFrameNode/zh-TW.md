# ByteDance Seedance 2.6 首尾影格轉影片

此節點使用 ByteDance Seedance 模型，從必填的第一幀影像與選填的最後一幀影像生成影片。您以文字提示詞描述影片；第一幀引導影片的開頭，最後一幀引導影片的結尾。它支援 Seedance 2.6、Seedance 2.5 以及 Seedance 2.0 系列（Seedance 2.0、Seedance 2.0 Fast 與 Seedance 2.0 Mini）。選取 `Seedance 2.5 Draft` 模型時，會改為渲染快速的 480p 預覽；將產生的 `draft_task_id` 連線至 ByteDance Seedance 2.5 Draft to Final Video 節點，即可渲染 1080p 或 4k 的最終成品。

## 輸入

### 通用輸入

| 參數 | 描述 | 資料類型 | 必填 | 範圍 |
|-----------|-------------|-----------|----------|-------|
| `模型` | Seedance 2.6 為最新模型，可生成 720p 至 4k、最長 30 秒的影片；Seedance 2.6 Flash 提供成本較低的 720p 與 1080p 影片，最長 30 秒；Seedance 2.5 可生成 480p 至 4k 影片，最長 30 秒；Seedance 2.5 Draft 用於快速產生 480p 預覽，其 `draft_task_id` 輸出可在 ByteDance Seedance 2.5 Draft to Final Video 節點中渲染 1080p 或 4k 的最終成品；Seedance 2.5 Flash 用於 480p 與 720p、最長 30 秒的影片；Seedance 2.0 用於最高品質與 4k；Fast 用於速度最佳化；Mini 用於最快、成本最低的生成。選取模型後，下方會顯示該模型專屬的輸入。 | DYNAMIC_COMBO | 是 | `"Seedance 2.6"`<br>`"Seedance 2.6 Flash"`<br>`"Seedance 2.5"`<br>`"Seedance 2.5 Draft"`<br>`"Seedance 2.5 Flash"`<br>`"Seedance 2.0"`<br>`"Seedance 2.0 Fast"`<br>`"Seedance 2.0 Mini"` |
| `首幀圖像` | 影片的第一幀影像。 | IMAGE | 否 | - |
| `末幀圖像` | 影片的最後一幀影像。 | IMAGE | 否 | - |
| `first_frame_asset_id` | 用作第一幀的 Seedance asset_id。與 `first_frame` 影像輸入互斥。預設為空字串。 | STRING | 否 | - |
| `last_frame_asset_id` | 用作最後一幀的 Seedance asset_id。與 `last_frame` 影像輸入互斥。預設為空字串。 | STRING | 否 | - |
| `種子` | Seed 控制節點是否應重新執行；無論 seed 為何，結果都是非確定性的。預設為 0。 | INT | 是 | 0 至 2147483647 |
| `浮水印` | 是否在影片中加入浮水印。預設為 False。 | BOOLEAN | 是 | False<br>True |

### Seedance 2.6 輸入

選取 `Seedance 2.6` 時會顯示這些輸入。

| 參數 | 描述 | 資料類型 | 必填 | 範圍 |
|-----------|-------------|-----------|----------|-------|
| `prompt` | 影片生成的文字提示詞。將台詞放在雙引號中，以引導生成的對話。 | STRING | 是 | - |
| `resolution` | 輸出影片的解析度。使用完全小寫的值 `"4k"` 以 4k 渲染。預設為 720p。 | COMBO | 是 | `"720p"`<br>`"1080p"`<br>`"4k"` |
| `duration` | 輸出影片的長度（秒）（4-30）。預設為 5。 | INT | 是 | 4 至 30 |
| `generate_audio` | 為輸出影片啟用音訊生成。預設為 True。 | BOOLEAN | 是 | False<br>True |
| `output_format` | 輸出影片的容器格式。預設為 mp4。 | COMBO | 是 | `"mp4"` |

### Seedance 2.6 Flash 輸入

選取 `Seedance 2.6 Flash` 時會顯示這些輸入。

| 參數 | 描述 | 資料類型 | 必填 | 範圍 |
|-----------|-------------|-----------|----------|-------|
| `prompt` | 影片生成的文字提示詞。將台詞放在雙引號中，以引導生成的對話。 | STRING | 是 | - |
| `resolution` | 輸出影片的解析度。（預設：`"720p"`） | COMBO | 是 | `"720p"`<br>`"1080p"` |
| `duration` | 輸出影片的長度（秒）（4-30）。預設為 5。 | INT | 是 | 4 至 30 |
| `generate_audio` | 為輸出影片啟用音訊生成。預設為 True。 | BOOLEAN | 是 | False<br>True |
| `output_format` | 輸出影片的容器格式。預設為 mp4。 | COMBO | 是 | `"mp4"` |

### Seedance 2.5 輸入

選取 `Seedance 2.5` 時會顯示這些輸入。

| 參數 | 描述 | 資料類型 | 必填 | 範圍 |
|-----------|-------------|-----------|----------|-------|
| `prompt` | 影片生成的文字提示詞。將台詞放在雙引號中，以引導生成的對話。 | STRING | 是 | - |
| `resolution` | 輸出影片的解析度。預設為 720p。使用完全小寫的值 `"4k"` 以 4k 渲染。Seedance 2.5 Draft 模型僅渲染 480p；若要取得 4k，請使用 ByteDance Seedance 2.5 Draft to Final Video 節點渲染草稿的最終成品，並將該節點的 `resolution` 設為 `"4k"`（其預設為 `"1080p"`）。若您重新執行 Draft，請先將其 seed 控制設為固定（或將您檢視過的草稿的 `draft_task_id` 貼入該節點）；否則重新執行會產生新的草稿，最終成品將與您檢視的版本不符。 | COMBO | 是 | `"480p"`<br>`"720p"`<br>`"1080p"`<br>`"4k"` |
| `duration` | 輸出影片的長度（秒）（4-30）。預設為 5。 | INT | 是 | 4 至 30 |
| `generate_audio` | 為輸出影片啟用音訊生成。預設為 True。 | BOOLEAN | 是 | False<br>True |
| `output_format` | 輸出影片的容器格式。預設為 mp4。 | COMBO | 是 | `"mp4"` |

### Seedance 2.5 Draft 輸入

選取 `Seedance 2.5 Draft` 時會顯示這些輸入。參數集與上述 Seedance 2.5 相同，但 `resolution` 僅提供 `"480p"`（預設 `"480p"`）。

### Seedance 2.5 Flash 輸入

選取 `Seedance 2.5 Flash` 時會顯示這些輸入。

| 參數 | 描述 | 資料類型 | 必填 | 範圍 |
|-----------|-------------|-----------|----------|-------|
| `prompt` | 影片生成的文字提示詞。將台詞放在雙引號中，以引導生成的對話。 | STRING | 是 | - |
| `resolution` | 輸出影片的解析度。（預設：`"720p"`） | COMBO | 是 | `"480p"`<br>`"720p"` |
| `duration` | 輸出影片的長度（秒）（4-30）。預設為 5。 | INT | 是 | 4 至 30 |
| `generate_audio` | 為輸出影片啟用音訊生成。預設為 True。 | BOOLEAN | 是 | False<br>True |
| `output_format` | 輸出影片的容器格式。預設為 mp4。 | COMBO | 是 | `"mp4"` |

### Seedance 2.0 輸入

選取 `Seedance 2.0` 時會顯示這些輸入。

| 參數 | 描述 | 資料類型 | 必填 | 範圍 |
|-----------|-------------|-----------|----------|-------|
| `prompt` | 影片生成的文字提示詞。 | STRING | 是 | - |
| `resolution` | 輸出影片的解析度。 | COMBO | 是 | `"480p"`<br>`"720p"`<br>`"1080p"`<br>`"4k"` |
| `ratio` | 輸出影片的長寬比。預設為 `adaptive`，會使用與輸入幀長寬比最接近的支援比例。 | COMBO | 是 | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | 輸出影片的長度（秒）（4-15）。預設為 7。 | INT | 是 | 4 至 15 |
| `generate_audio` | 為輸出影片啟用音訊生成。預設為 True。 | BOOLEAN | 是 | False<br>True |

### Seedance 2.0 Fast 與 Seedance 2.0 Mini 輸入

由 `Seedance 2.0 Fast` 與 `Seedance 2.0 Mini` 共用。

| 參數 | 描述 | 資料類型 | 必填 | 範圍 |
|-----------|-------------|-----------|----------|-------|
| `prompt` | 影片生成的文字提示詞。 | STRING | 是 | - |
| `resolution` | 輸出影片的解析度。 | COMBO | 是 | `"480p"`<br>`"720p"` |
| `ratio` | 輸出影片的長寬比。預設為 `adaptive`，會使用與輸入幀長寬比最接近的支援比例。 | COMBO | 是 | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | 輸出影片的長度（秒）（4-15）。預設為 7。 | INT | 是 | 4 至 15 |
| `generate_audio` | 為輸出影片啟用音訊生成。預設為 True。 | BOOLEAN | 是 | False<br>True |

**參數限制**

- 您必須以 `first_frame` 影像或 `first_frame_asset_id` 提供第一幀。兩者都提供會引發錯誤；兩者都不提供也會引發錯誤。
- `last_frame` 與 `last_frame_asset_id` 輸入為選填，但同一幀不可同時提供兩者。
- Asset ID 必須參照現有且啟用中的 Seedance Image 資產。
- `prompt` 輸入為必填，且不可為空。
- 每次執行都會將其任務 ID 作為 `draft_task_id` 回傳，但只有 `Seedance 2.5 Draft` 執行的 ID 可由 ByteDance Seedance 2.5 Draft to Final Video 節點渲染。使用任何其他模型時，該輸出必須保持未連線，否則執行會失敗。
- 使用 `Seedance 2.6`、`Seedance 2.6 Flash`、`Seedance 2.5` 與 `Seedance 2.5 Flash` 時，輸出長寬比一律為自適應，並依第一幀本身的長寬比，因此不顯示 `ratio` 輸入。
- 使用 Seedance 2.0 系列模型與本機幀影像時，影像會在生成前先置中裁切並縮放至目標輸出解析度與比例。當 `ratio` 為 `adaptive` 時，會使用與輸入影像最接近的支援比例。
- 本機幀影像會驗證其長寬比與尺寸是否受支援；過大的影像會進行縮小。

## 輸出

| 輸出名稱 | 描述 | 資料類型 |
|-------------|-------------|-----------|
| `output` | 生成的影片。 | VIDEO |
| `draft_task_id` | 執行回傳的任務 ID。只有 `Seedance 2.5 Draft` 執行會產生可由 ByteDance Seedance 2.5 Draft to Final Video 節點渲染的草稿；使用任何其他模型時，該輸出必須保持未連線，否則執行會失敗。 | STRING |

> 本文檔由 AI 生成。如果您發現任何錯誤或有改進建議，歡迎貢獻！ [在 GitHub 上編輯](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ByteDance2FirstLastFrameNode/zh-TW.md)

---
**Source fingerprint (SHA-256):** `4b21af2dbf4291c1eea8f362aae900fa1fd740460e396a41ea446fa46bc60303`
