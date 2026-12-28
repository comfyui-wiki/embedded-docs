# Görüntü Çevirme

ImageFlip düğümü, görüntüleri veya maskeleri farklı eksenler boyunca çevirir. Bir görüntüyü veya maskeyi x ekseni boyunca dikey olarak ya da y ekseni boyunca yatay olarak çevirebilir. Giriş maske ise maske döndürülür. Düğüm, seçilen yönteme göre çevirme işlemini gerçekleştirmek için torch.flip işlemlerini kullanır.

## Girişler

| Parametre | Açıklama | Veri Türü | Gerekli | Aralık |
| --- | --- | --- | --- | --- |
| `görüntü` | Çevrilecek giriş görüntüsü veya maskesi | IMAGE veya MASK | Evet | - |
| `çevirme yöntemi` | Uygulanacak döndürme yönü (varsayılan: "x-axis: vertically") | STRING | Evet | "x-axis: vertically"<br>"y-axis: horizontally" |

## Çıkışlar

| Çıkış Adı | Açıklama | Veri Türü |
| --- | --- | --- |
| `flipped` | Çevrilmiş çıkış görüntüsü veya maskesi | IMAGE veya MASK |

> Bu belge yapay zeka tarafından oluşturulmuştur. Herhangi bir hata bulursanız veya iyileştirme önerileriniz varsa, katkıda bulunmaktan çekinmeyin! [GitHub'da Düzenle](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageFlip/tr.md)

---
**Source fingerprint (SHA-256):** `4d05f40e5198c221859d3cfb7b61c6ffdf8a240134a66295fde0d3d05ac30554`
