# Hunyuan3D：3D零件

此節點使用騰訊 Hunyuan3D API，根據 3D 模型的結構自動識別並生成其組成部分。它接受 GLB 或 FBX 模型，進行處理後，回傳新的 GLB 檔案。該 GLB 中每個部件對應一個獨立物件，每個物件各用自己的顏色。原始貼圖與綁定不會保留。

## 輸入

| 參數 | 描述 | 資料類型 | 必填 | 範圍 |
|-----------|-------------|-----------|----------|-------|
| `model_3d` | GLB 或 FBX 格式的 3D 模型。模型應少於 30000 個面。 | FILE3D | 是 | GLB, FBX, Any |
| `seed` | 種子控制節點是否重新執行；無論種子為何，結果均為非確定性。（預設值：0） | INT | 是 | 0 至 2147483647 |

**注意：** `model_3d` 輸入僅支援 GLB 或 FBX 格式的檔案。如果提供了其他 3D 檔案格式，節點將觸發錯誤。

## 輸出

| 輸出名稱 | 描述 | 資料類型 |
|-------------|-------------|-----------|
| `FBX` | 處理後的 3D 模型，以 GLB 檔案的形式回傳。 | FILE3DGLB |

> 本文檔由 AI 生成。如果您發現任何錯誤或有改進建議，歡迎貢獻！ [在 GitHub 上編輯](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Tencent3DPartNode/zh-TW.md)

---
**Source fingerprint (SHA-256):** `54b5b9a1185fc061712385c0668f29df168ed5beefcd2ed16598bb5c71a4c37d`
