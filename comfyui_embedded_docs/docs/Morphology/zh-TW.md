# ImageMorphology

## 概述

形態學節點對影像或遮罩應用各種形態學運算，這些是用於處理和分析形狀的數學運算。輸入遮罩時傳回的也是遮罩。它可以執行侵蝕、膨脹、開運算、閉運算等操作，並使用可自訂的核心大小來控制效果強度。

## 輸入

| 參數 | 說明 | 資料類型 | 必要 | 範圍 |
| --- | --- | --- | --- | --- |
| `影像` | 要處理的輸入影像或遮罩 | IMAGE 或 MASK | 是 | - |
| `操作` | 要套用的形態學運算（預設值："erode"） | STRING | 是 | `"erode"`<br>`"dilate"`<br>`"open"`<br>`"close"`<br>`"gradient"`<br>`"bottom_hat"`<br>`"top_hat"` |
| `核心大小` | 結構元素核心的大小（預設值：3）。必須為奇數。 | INT | 是 | 3-999 |

## 輸出

| 輸出名稱 | 說明 | 資料類型 |
| --- | --- | --- |
| `filtered` | 應用形態學運算後處理完成的影像或遮罩 | IMAGE 或 MASK |

> 本文檔由 AI 生成。如果您發現任何錯誤或有改進建議，歡迎貢獻！ [在 GitHub 上編輯](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Morphology/zh-TW.md)

---
**Source fingerprint (SHA-256):** `0761006b6e794feb4e046cd17e18936d7d6aa4b84cca85deea475a73027aae91`
