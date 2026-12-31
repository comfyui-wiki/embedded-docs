# Görüntüyü/Maskeyi Ters Çevir

`ImageInvert` düğümü bir görüntünün renklerini veya bir maskenin değerlerini tersine çevirir ve her pikseli tamamlayıcı değerine dönüştürür. Bir görüntüde her renk, renk çemberindeki tamamlayıcı rengiyle değiştirilir; bu, negatif görüntüler veya görsel efektler oluşturmak için kullanışlıdır. Bir maskede her değer tersiyle (1 eksi değer) değiştirilir; giriş maske ise maske döndürülür.

## Girişler

| Parametre | Açıklama | Veri Türü |
| --- | --- | --- |
| `görüntü` | Ters çevrilecek giriş görüntüsü veya maskesi. Alfa kanalı olan bir görüntü bağlandığında alfa kanalı değişmeden kalır. | `IMAGE veya MASK` |

## Çıkışlar

| Parametre | Açıklama | Veri Türü |
| --- | --- | --- |
| `inverted` | Ters çevrilmiş görüntü veya maske. | `IMAGE veya MASK` |

> Bu belge yapay zeka tarafından oluşturulmuştur. Herhangi bir hata bulursanız veya iyileştirme önerileriniz varsa, katkıda bulunmaktan çekinmeyin! [GitHub'da Düzenle](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageInvert/tr.md)
