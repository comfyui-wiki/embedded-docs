# 反轉影像/遮罩

`ImageInvert` 節點旨在反轉圖片的顏色或遮罩的數值，將每個像素轉換為其互補值。對於圖片，每個色彩值會被轉換為色環上的互補色，這適用於建立負片影像或視覺效果。對於遮罩，每個數值會被替換為其反值（1 減去該值）；輸入遮罩時返回的也是遮罩。

## 輸入

| 參數 | 描述 | 資料類型 |
| --- | --- | --- |
| `影像` | 要反轉的輸入影像或遮罩。連接帶有 Alpha 通道的影像時，Alpha 通道保持不變。 | `IMAGE 或 MASK` |

## 輸出

| 參數 | 描述 | 資料類型 |
| --- | --- | --- |
| `inverted` | 反轉後的影像或遮罩。 | `IMAGE 或 MASK` |

> 本文檔由 AI 生成。如果您發現任何錯誤或有改進建議，歡迎貢獻！ [在 GitHub 上編輯](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageInvert/zh-TW.md)
