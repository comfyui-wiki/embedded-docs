# 影像翻轉

## 概述

ImageFlip 節點可沿不同軸翻轉影像或遮罩。它能沿 x 軸垂直翻轉影像或遮罩，或沿 y 軸水平翻轉影像或遮罩。輸入遮罩時傳回的也是遮罩。此節點根據所選方法使用 torch.flip 操作來執行翻轉。

## 輸入

| 參數 | 說明 | 資料類型 | 必要 | 範圍 |
| --- | --- | --- | --- | --- |
| `影像` | 要翻轉的輸入影像或遮罩 | IMAGE 或 MASK | 是 | - |
| `翻轉方式` | 要套用的翻轉方向（預設值："x-axis: vertically"） | STRING | 是 | "x-axis: vertically"<br>"y-axis: horizontally" |

## 輸出

| 輸出名稱 | 說明 | 資料類型 |
| --- | --- | --- |
| `flipped` | 翻轉後的輸出影像或遮罩 | IMAGE 或 MASK |

> 本文檔由 AI 生成。如果您發現任何錯誤或有改進建議，歡迎貢獻！ [在 GitHub 上編輯](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageFlip/zh-TW.md)

---
**Source fingerprint (SHA-256):** `4d05f40e5198c221859d3cfb7b61c6ffdf8a240134a66295fde0d3d05ac30554`
