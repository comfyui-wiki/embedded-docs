# ByteDance Seedance 2.6 參考圖轉影片

ByteDance Seedance 2.5 Reference to Video 會使用 ByteDance Seedance 模型（Seedance 2.6、2.5、2.5 Draft、2.0、2.0 Fast 與 2.0 Mini），在文字提示詞與可選的參考影像、影片、音訊或先前上傳的媒體庫資產引導下，產生、編輯或延伸影片。它會上傳參考素材、提交生成任務、等待完成，並傳回完成的影片檔案。選擇 `Seedance 2.5 Draft` 會改為渲染快速的 480p 預覽；將產生的 `draft_task_id` 連接到 ByteDance Seedance 2.5 Draft to Final Video 節點，以渲染 1080p 或 4k 最終影片。

## 輸入

### 通用輸入

| 參數 | 描述 | 資料類型 | 必填 | 範圍 |
|------|------|----------|------|------|
| `模型` | 模型選擇器。Seedance 2.6 為最新模型，可生成 720p 至 4k、最長 30 秒的影片；Seedance 2.6 Flash 適用於成本較低的 720p 與 1080p、最長 30 秒的影片；Seedance 2.5 可生成 480p 至 4k、最長 30 秒的影片；Seedance 2.5 Draft 可快速生成 480p 預覽，其 `draft_task_id` 輸出可在 ByteDance Seedance 2.5 Draft to Final Video 節點中渲染 1080p 或 4k 最終影片；Seedance 2.5 Flash 可生成 480p 與 720p、最長 30 秒的影片；Seedance 2.0 可提供最高品質與 4k；Fast 用於速度最佳化；Mini 用於最快、成本最低的生成。選擇模型會變更下方顯示的輸入控制項。 | DYNAMIC_COMBO | 是 | "Seedance 2.6"<br>"Seedance 2.6 Flash"<br>"Seedance 2.5"<br>"Seedance 2.5 Draft"<br>"Seedance 2.5 Flash"<br>"Seedance 2.0"<br>"Seedance 2.0 Fast"<br>"Seedance 2.0 Mini" |
| `種子` | 種子碼控制此節點是否應重新執行；無論種子碼為何，結果皆為非確定性。預設：0。 | INT | 是 | 0 至 2147483647 |
| `浮水印` | 是否在影片中加入浮水印。預設：False。進階設定。 | BOOLEAN | 是 | true<br>false |

### Seedance 2.6 輸入

當 `model` 設為 "Seedance 2.6" 時，會顯示這些輸入。

| 參數 | 描述 | 資料類型 | 必填 | 範圍 |
|------|------|----------|------|------|
| `prompt` | 用於影片生成的文字提示詞。將台詞放在雙引號中，以引導生成的對話。預設：空字串。 | STRING | 是 | 多行文字 |
| `resolution` | 輸出影片的解析度。預設：720p。使用完全小寫的值 `"4k"` 以 4k 渲染。 | COMBO | 是 | "720p"<br>"1080p"<br>"4k" |
| `ratio` | 輸出影片的長寬比。預設：16:9。 | COMBO | 是 | "16:9"<br>"4:3"<br>"1:1"<br>"3:4"<br>"9:16"<br>"21:9"<br>"adaptive" |
| `duration` | 輸出影片的持續時間（秒）（4-30）。預設：5。 | INT | 是 | 4 至 30 |
| `generate_audio` | 啟用輸出影片的音訊生成。預設：True。 | BOOLEAN | 是 | true<br>false |
| `task_type` | 如何處理參考媒體。除 auto 以外的每個值都會在提交任務時驗證，因此設定不符會在生成開始前失敗。<br>auto：模型會從提示詞與輸入推斷任務，若設定與其判讀衝突，只會在生成開始後失敗。<br>reference：在參考影像、影片與音訊的引導下生成新影片。<br>edit：變更已連接的參考影片（新增、移除、取代）；輸出會保留來源片段本身的長度與長寬比，且會忽略 `duration` 與 `ratio` 控制項。<br>extend：向前或向後延伸已連接的參考影片；提示詞應包含 "extend forward"、"extend backward" 或 "continue"，長寬比會跟隨來源片段，且輸出只包含你設定長度的新生成片段，不包含來源片段。預設：auto。 | COMBO | 是 | "auto"<br>"reference"<br>"edit"<br>"extend" |
| `output_format` | 輸出影片的容器格式。預設：mp4。 | COMBO | 是 | "mp4" |

### Seedance 2.6 Flash 輸入

當 `model` 設為 "Seedance 2.6 Flash" 時，會顯示這些輸入。

| 參數 | 描述 | 資料類型 | 必填 | 範圍 |
|------|------|----------|------|------|
| `prompt` | 用於影片生成的文字提示詞。將台詞放在雙引號中，以引導生成的對話。預設：空字串。 | STRING | 是 | 多行文字 |
| `resolution` | 輸出影片的解析度。（預設：`"720p"`） | COMBO | 是 | "720p"<br>"1080p" |
| `ratio` | 輸出影片的長寬比。預設：16:9。 | COMBO | 是 | "16:9"<br>"4:3"<br>"1:1"<br>"3:4"<br>"9:16"<br>"21:9"<br>"adaptive" |
| `duration` | 輸出影片的持續時間（秒）（4-30）。預設：5。 | INT | 是 | 4 至 30 |
| `generate_audio` | 啟用輸出影片的音訊生成。預設：True。 | BOOLEAN | 是 | true<br>false |
| `task_type` | 如何處理參考媒體。除 auto 以外的每個值都會在提交任務時驗證，因此設定不符會在生成開始前失敗。<br>auto：模型會從提示詞與輸入推斷任務，若設定與其判讀衝突，只會在生成開始後失敗。<br>reference：在參考影像、影片與音訊的引導下生成新影片。<br>edit：變更已連接的參考影片（新增、移除、取代）；輸出會保留來源片段本身的長度與長寬比，且會忽略 `duration` 與 `ratio` 控制項。<br>extend：向前或向後延伸已連接的參考影片；提示詞應包含 "extend forward"、"extend backward" 或 "continue"，長寬比會跟隨來源片段，且輸出只包含你設定長度的新生成片段，不包含來源片段。預設：auto。 | COMBO | 是 | "auto"<br>"reference"<br>"edit"<br>"extend" |
| `output_format` | 輸出影片的容器格式。預設：mp4。 | COMBO | 是 | "mp4" |

### Seedance 2.5 輸入

當 `model` 設為 "Seedance 2.5" 時，會顯示這些輸入。

| 參數 | 描述 | 資料類型 | 必填 | 範圍 |
|------|------|----------|------|------|
| `prompt` | 用於影片生成的文字提示詞。將台詞放在雙引號中，以引導生成的對話。預設：空字串。 | STRING | 是 | 多行文字 |
| `resolution` | 輸出影片的解析度。預設：720p。使用完全小寫的值 `"4k"` 以 4k 渲染。Seedance 2.5 Draft 模型僅渲染 480p；若要取得 4k，請使用 ByteDance Seedance 2.5 Draft to Final Video 節點渲染草稿的最終影片，並將該節點的 `resolution` 設為 `"4k"`（其預設為 `"1080p"`）。若你重新執行 Draft，請先將其種子碼控制設為固定（或將你檢視過的草稿之 `draft_task_id` 貼到該節點）；否則重新執行會產生新草稿，最終影片將與你檢視過的版本不符。 | COMBO | 是 | "480p"<br>"720p"<br>"1080p"<br>"4k" |
| `ratio` | 輸出影片的長寬比。預設：16:9。 | COMBO | 是 | "16:9"<br>"4:3"<br>"1:1"<br>"3:4"<br>"9:16"<br>"21:9"<br>"adaptive" |
| `duration` | 輸出影片的持續時間（秒）（4-30）。預設：5。 | INT | 是 | 4 至 30 |
| `generate_audio` | 啟用輸出影片的音訊生成。預設：True。 | BOOLEAN | 是 | true<br>false |
| `task_type` | 如何處理參考媒體。除 auto 以外的每個值都會在提交任務時驗證，因此設定不符會在生成開始前失敗。<br>auto：模型會從提示詞與輸入推斷任務，若設定與其判讀衝突，只會在生成開始後失敗。<br>reference：在參考影像、影片與音訊的引導下生成新影片。<br>edit：變更已連接的參考影片（新增、移除、取代）；輸出會保留來源片段本身的長度與長寬比，且會忽略 `duration` 與 `ratio` 控制項。<br>extend：向前或向後延伸已連接的參考影片；提示詞應包含 "extend forward"、"extend backward" 或 "continue"，長寬比會跟隨來源片段，且輸出只包含你設定長度的新生成片段，不包含來源片段。預設：auto。 | COMBO | 是 | "auto"<br>"reference"<br>"edit"<br>"extend" |
| `output_format` | 輸出影片的容器格式。預設：mp4。 | COMBO | 是 | "mp4" |

### Seedance 2.5 Draft 輸入

當 `model` 設為 "Seedance 2.5 Draft" 時，會顯示這些輸入。參數集與上方的 Seedance 2.5 相同，但 `resolution` 僅提供 `"480p"`（預設 `"480p"`）。

### Seedance 2.5 Flash 輸入

當 `model` 設為 "Seedance 2.5 Flash" 時，會顯示這些輸入。

| 參數 | 描述 | 資料類型 | 必填 | 範圍 |
|------|------|----------|------|------|
| `prompt` | 用於影片生成的文字提示詞。將台詞放在雙引號中，以引導生成的對話。預設：空字串。 | STRING | 是 | 多行文字 |
| `resolution` | 輸出影片的解析度。（預設：`"720p"`） | COMBO | 是 | "480p"<br>"720p" |
| `ratio` | 輸出影片的長寬比。預設：16:9。 | COMBO | 是 | "16:9"<br>"4:3"<br>"1:1"<br>"3:4"<br>"9:16"<br>"21:9"<br>"adaptive" |
| `duration` | 輸出影片的持續時間（秒）（4-30）。預設：5。 | INT | 是 | 4 至 30 |
| `generate_audio` | 啟用輸出影片的音訊生成。預設：True。 | BOOLEAN | 是 | true<br>false |
| `task_type` | 如何處理參考媒體。除 auto 以外的每個值都會在提交任務時驗證，因此設定不符會在生成開始前失敗。<br>auto：模型會從提示詞與輸入推斷任務，若設定與其判讀衝突，只會在生成開始後失敗。<br>reference：在參考影像、影片與音訊的引導下生成新影片。<br>edit：變更已連接的參考影片（新增、移除、取代）；輸出會保留來源片段本身的長度與長寬比，且會忽略 `duration` 與 `ratio` 控制項。<br>extend：向前或向後延伸已連接的參考影片；提示詞應包含 "extend forward"、"extend backward" 或 "continue"，長寬比會跟隨來源片段，且輸出只包含你設定長度的新生成片段，不包含來源片段。預設：auto。 | COMBO | 是 | "auto"<br>"reference"<br>"edit"<br>"extend" |
| `output_format` | 輸出影片的容器格式。預設：mp4。 | COMBO | 是 | "mp4" |

### Seedance 2.0 輸入

當 `model` 設為 "Seedance 2.0" 時，會顯示這些輸入。

| 參數 | 描述 | 資料類型 | 必填 | 範圍 |
|------|------|----------|------|------|
| `prompt` | 用於影片生成的文字提示詞。預設：空字串。 | STRING | 是 | 多行文字 |
| `resolution` | 輸出影片的解析度。 | COMBO | 是 | "480p"<br>"720p"<br>"1080p"<br>"4k" |
| `ratio` | 輸出影片的長寬比。預設：adaptive。 | COMBO | 是 | "16:9"<br>"4:3"<br>"1:1"<br>"3:4"<br>"9:16"<br>"21:9"<br>"adaptive" |
| `duration` | 輸出影片的持續時間（秒）（4-15）。預設：7。 | INT | 是 | 4 至 15 |
| `generate_audio` | 啟用輸出影片的音訊生成。預設：True。 | BOOLEAN | 是 | true<br>false |

### Seedance 2.0 Fast 與 Seedance 2.0 Mini 輸入

當 `model` 設為 "Seedance 2.0 Fast" 或 "Seedance 2.0 Mini" 時，會顯示這些輸入。兩個模型共用相同的輸入集。

| 參數 | 描述 | 資料類型 | 必填 | 範圍 |
|------|------|----------|------|------|
| `prompt` | 用於影片生成的文字提示詞。預設：空字串。 | STRING | 是 | 多行文字 |
| `resolution` | 輸出影片的解析度。 | COMBO | 是 | "480p"<br>"720p" |
| `ratio` | 輸出影片的長寬比。預設：adaptive。 | COMBO | 是 | "16:9"<br>"4:3"<br>"1:1"<br>"3:4"<br>"9:16"<br>"21:9"<br>"adaptive" |
| `duration` | 輸出影片的持續時間（秒）（4-15）。預設：7。 | INT | 是 | 4 至 15 |
| `generate_audio` | 啟用輸出影片的音訊生成。預設：True。 | BOOLEAN | 是 | true<br>false |

### 參考輸入

這些可擴充的參考插槽適用於所有模型。每個模型的最大插槽數不同：Seedance 2.6 與 Seedance 2.5 最多支援 30 張影像、10 部影片、10 段音訊與 30 個資產；Seedance 2.6 Flash 與 Seedance 2.5 Flash 最多支援 10 張影像、5 部影片、5 段音訊與 10 個資產；Seedance 2.0、2.0 Fast 與 2.0 Mini 最多支援 9 張影像、3 部影片、3 段音訊與 9 個資產。Seedance 2.5 Draft 與 Seedance 2.5 的限制相同。

| 參數 | 描述 | 資料類型 | 必填 | 範圍 |
|------|------|----------|------|------|
| `reference_images` | 可擴充插槽：連接 1..N 張引導輸出的參考影像。數量限制依模型而定（請參閱各模型章節）。影像會驗證長寬比（0.4 至 2.5），並自動縮小至最大邊長 6000 像素。 | IMAGE | 否 | 1..9 個插槽（Seedance 2.0 系列）<br>1..30 個插槽（Seedance 2.6 / 2.5 / 2.5 Draft）<br>1..10 個插槽（Seedance 2.6 Flash / 2.5 Flash） |
| `reference_videos` | 可擴充插槽：連接 1..N 部參考影片。數量限制依模型而定（請參閱各模型章節）。每部影片長度至少須為 1.8 秒，且必須符合所選模型與解析度的像素限制。 | VIDEO | 否 | 1..3 個插槽（Seedance 2.0 系列）<br>1..10 個插槽（Seedance 2.6 / 2.5 / 2.5 Draft）<br>1..5 個插槽（Seedance 2.6 Flash / 2.5 Flash） |
| `reference_audios` | 可擴充插槽：連接 1..N 段參考音訊軌。數量限制依模型而定（請參閱各模型章節）。每段音訊長度至少須為 1.8 秒。 | AUDIO | 否 | 1..3 個插槽（Seedance 2.0 系列）<br>1..10 個插槽（Seedance 2.6 / 2.5 / 2.5 Draft）<br>1..5 個插槽（Seedance 2.5 Flash） |
| `reference_assets` | 可擴充插槽：連接 1..N 個資產 ID 字串，這些資產已上傳至 Seedance 虛擬媒體庫。每個資產必須為 Active 狀態。你可以在提示詞中使用如 `asset1` 或 `asset 1` 的標記來參照資產；節點會將其替換為資產的位置標籤（例如 "Image 2" 或 "Video 1"）。 | STRING | 否 | 1..9 個插槽（Seedance 2.0 系列）<br>1..30 個插槽（Seedance 2.6 / 2.5 / 2.5 Draft）<br>1..10 個插槽（Seedance 2.5 Flash） |
| `auto_downscale` | 自動縮小超過所選解析度之模型像素預算的參考影片。長寬比會保留；已在限制內的影片不會更動。預設：True。 | BOOLEAN | 否 | true<br>false |
| `auto_upscale` | 自動放大低於所選解析度之模型最小像素數的參考影片。長寬比會保留；已符合最小值的影片不會更動。注意：放大低解析度來源不會增加真實細節，且可能產生品質較低的生成結果。預設：False。進階設定。 | BOOLEAN | 否 | true<br>false |

**注意：** 執行此節點至少需要一個參考影像、影片或資產（Seedance 2.6、Seedance 2.6 Flash、Seedance 2.5 與 Seedance 2.5 Flash 也接受僅音訊的參考）。參考影片與音訊每段長度至少須為 1.8 秒，且所有參考影片的合併長度（以及另外計算的所有參考音訊合併長度）不得超過所選模型的最大總秒數。參考影像的長寬比必須約在 2:5 至 5:2 之間（0.4 至 2.5），尺寸至少為 300x300 像素，並會自動縮小至最大邊長 6000 像素。`task_type` 的 "edit" 與 "extend" 選項僅適用於 Seedance 2.6、Seedance 2.6 Flash、Seedance 2.5 與 Seedance 2.5 Flash，且兩者都至少需要一部參考影片；使用 "edit" 時，輸出會保留來源片段本身的長度與長寬比，並忽略 `duration` 與 `ratio` 控制項；使用 "extend" 時，輸出只包含你設定長度的新生成片段。參照的資產必須處於 Active 狀態，否則任務會失敗。每次執行都會將其任務 ID 傳回為 `draft_task_id`，但只有 `Seedance 2.5 Draft` 執行的 ID 可由 ByteDance Seedance 2.5 Draft to Final Video 節點渲染，因此使用其他模型時，該輸出必須保持未連接，否則執行會失敗。

## 輸出

| 輸出名稱 | 描述 | 資料類型 |
|----------|------|----------|
| `video` | 生成的影片，會在生成任務完成後從提供者下載。當啟用音訊生成時，會包含音訊。 | VIDEO |
| `draft_task_id` | 執行時傳回的任務 ID。只有 `Seedance 2.5 Draft` 執行會產生可由 ByteDance Seedance 2.5 Draft to Final Video 節點渲染的草稿；使用其他模型時，該輸出必須保持未連接，否則執行會失敗。 | STRING |

> 本文檔由 AI 生成。如果您發現任何錯誤或有改進建議，歡迎貢獻！ [在 GitHub 上編輯](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ByteDance2ReferenceNodeV2/zh-TW.md)

---
**Source fingerprint (SHA-256):** `e87f82060e3aa58ae70c06b4bc07cbecc0a7485e43699d9d7dc2e38997c7061f`
