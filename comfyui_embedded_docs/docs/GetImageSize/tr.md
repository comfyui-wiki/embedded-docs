# Resim Boyutunu Al

GetImageSize, bir girdi görüntüsünü veya maskesini okur ve genişliğini, yüksekliğini ve parti boyutunu döndürür. Düğüm ayrıca bu ölçülen değerleri doğrudan düğüm arayüzünde görüntüler.

## Girdiler

| Parametre | Açıklama | Veri Türü | Gerekli | Aralık |
|-----------|-----------|-----------|---------|--------|
| `image` | Genişlik, yükseklik ve parti boyutunun çıkarıldığı girdi görüntüsü veya maskesi | IMAGE veya MASK | Evet | - |

## Çıktılar

| Çıktı Adı | Açıklama | Veri Türü |
|-----------|----------|-----------|
| `genişlik` | Girdi görüntüsünün veya maskesinin piksel cinsinden genişliği | INT |
| `yükseklik` | Girdi görüntüsünün veya maskesinin piksel cinsinden yüksekliği | INT |
| `toplu_boyut` | Girdi partisinde bulunan görüntü veya maske sayısı | INT |

> Bu belge yapay zeka tarafından oluşturulmuştur. Herhangi bir hata bulursanız veya iyileştirme önerileriniz varsa, katkıda bulunmaktan çekinmeyin! [GitHub'da Düzenle](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/GetImageSize/tr.md)

---
**Source fingerprint (SHA-256):** `daa1c6f4d13363de04753daa28ebda50dab262d4b687d899a731f96d9f6268fd`
