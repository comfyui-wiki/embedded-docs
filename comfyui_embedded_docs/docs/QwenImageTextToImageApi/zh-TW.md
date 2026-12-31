# Qwen Image 3 文生圖

Qwen Image 3 Text to Image 會使用 Qwen-Image 3.5 與 3.0 模型，根據文字提示詞生成一張或多張影像。您選擇模型並提供提示詞，節點便會以批次形式傳回生成的影像。

## 輸入

### 通用輸入

| 參數 | 描述 | 資料類型 | 必填 | 範圍 |
|-----------|-------------|-----------|----------|-------|
| `model` | 要使用的模型（預設："qwen-image-3.0-pro"）。此複合選擇器也會提供模型專屬的提示詞、寬度與高度；`qwen-image-3.5` 新增背景選項，且沒有負面提示詞。 | DYNAMIC_COMBO | 是 | "qwen-image-3.5"<br>"qwen-image-3.0-pro"<br>"qwen-image-3.0" |
| `n` | 要生成的影像數量，會以批次形式傳回（預設：1）。 | INT | 否 | 1 至 6 |
| `seed` | 用於生成的種子（預設：42）。可設定為在每次生成後自動更新。 | INT | 否 | 0 至 2147483647 |
| `prompt_extend` | 是否使用 AI 輔助增強提示詞（預設：true）。進階選項。 | BOOLEAN | 否 | true<br>false |
| `watermark` | 是否在結果中加入 AI 生成的水印（預設：false）。進階選項。 | BOOLEAN | 否 | true<br>false |

### qwen-image-3.5 輸入

當選取 `qwen-image-3.5` 模型時顯示。

| 參數 | 描述 | 資料類型 | 必填 | 範圍 |
|-----------|-------------|-----------|----------|-------|
| `prompt` | 描述影像的提示詞。支援英文與中文。必須至少包含 1 個字元。 | STRING | 是 | 自由文字 |
| `background` | 背景處理方式（預設："auto"）。`"transparent"` 會傳回含 Alpha 通道的影像，且當提示詞描述孤立主體時效果最佳；`"auto"` 會依提示詞決定。 | COMBO | 是 | `"auto"`<br>`"transparent"` |
| `width` | 總像素面積必須介於 512x512 與 2560x2560 之間；該面積內的任何長寬比皆可使用。（預設：1024） | INT | 否 | 256 至 2560（步進值：16） |
| `height` | 總像素面積必須介於 512x512 與 2560x2560 之間；該面積內的任何長寬比皆可使用。（預設：1024） | INT | 否 | 256 至 2560（步進值：16） |

### qwen-image-3.0-pro 與 qwen-image-3.0 輸入

由 qwen-image-3.0-pro 與 qwen-image-3.0 共用。

| 參數 | 描述 | 資料類型 | 必填 | 範圍 |
|-----------|-------------|-----------|----------|-------|
| `prompt` | 描述影像的提示詞。支援英文與中文。必須至少包含 1 個字元。 | STRING | 是 | 自由文字 |
| `negative_prompt` | 描述應避免內容的負面提示詞（預設：""）。 | STRING | 否 | 自由文字 |
| `width` | 總像素面積必須介於 512x512 與 2560x2560 之間；該面積內的任何長寬比皆可使用。（預設：1024） | INT | 否 | 256 至 2560（步進值：16） |
| `height` | 總像素面積必須介於 512x512 與 2560x2560 之間；該面積內的任何長寬比皆可使用。（預設：1024） | INT | 否 | 256 至 2560（步進值：16） |

注意：`model` 輸入是複合選擇器，包含子欄位 `model`（模型 ID）、`prompt`（必填，必須至少包含 1 個字元）、`negative_prompt`（選填，僅 3.0 模型）、`background`（僅 `qwen-image-3.5`）、`width` 與 `height`。`width` 與 `height` 的合併像素面積必須介於 262,144 像素（512x512）與 6,553,600 像素（2560x2560）之間，且長寬比必須維持在 1:8 與 8:1 之間。當 `background` 為 "transparent" 時，提示詞會附帶一項結尾指示，要求透明背景，並以 RGBA 請求影像。

## 輸出

| 輸出名稱 | 描述 | 資料類型 |
|-------------|-------------|-----------|
| `image` | 生成的一張或多張影像，會以批次形式傳回。 | IMAGE |

> 本文檔由 AI 生成。如果您發現任何錯誤或有改進建議，歡迎貢獻！ [在 GitHub 上編輯](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/QwenImageTextToImageApi/zh-TW.md)

---
**Source fingerprint (SHA-256):** `47459c09cb46f262de0cf4ad452c7ce30faf145ccb906d5eacd0cb9d50be282e`
