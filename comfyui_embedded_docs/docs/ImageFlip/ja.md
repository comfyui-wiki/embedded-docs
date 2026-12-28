# 画像反転

ImageFlipノードは、画像またはマスクを異なる軸に沿って反転させます。x軸に沿った垂直方向、またはy軸に沿った水平方向に反転できます。マスクを入力した場合はマスクが返されます。このノードは、選択された方法に基づいて反転処理を行うために、torch.flip操作を使用します。

## 入力

| パラメータ | 説明 | データ型 | 必須 | 範囲 |
| --- | --- | --- | --- | --- |
| `画像` | 反転する入力画像またはマスク | IMAGE または MASK | はい | - |
| `反転方法` | 適用する反転方向（デフォルト："x-axis: vertically"） | STRING | はい | "x-axis: vertically"<br>"y-axis: horizontally" |

## 出力

| 出力名 | 説明 | データ型 |
| --- | --- | --- |
| `flipped` | 反転された出力画像またはマスク | IMAGE または MASK |

> このドキュメントは AI によって生成されました。エラーを見つけた場合や改善のご提案がある場合は、ぜひ貢献してください！ [GitHub で編集](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageFlip/ja.md)

---
**Source fingerprint (SHA-256):** `4d05f40e5198c221859d3cfb7b61c6ffdf8a240134a66295fde0d3d05ac30554`
