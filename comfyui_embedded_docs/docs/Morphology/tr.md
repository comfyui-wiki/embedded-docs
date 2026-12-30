# GörüntüMorfolojisi

Morphology düğümü, görüntü veya maskelerdeki şekilleri işlemek ve analiz etmek için kullanılan matematiksel işlemler olan çeşitli morfolojik işlemleri uygular. Giriş maske ise maske döndürülür. Efekt gücünü kontrol etmek için özelleştirilebilir bir çekirdek boyutu kullanarak erozyon, genişleme, açma, kapama ve daha fazlası gibi işlemleri gerçekleştirebilir.

## Girişler

| Parametre | Açıklama | Veri Türü | Zorunlu | Aralık |
| --- | --- | --- | --- | --- |
| `görüntü` | İşlenecek giriş görüntüsü veya maskesi | IMAGE veya MASK | Evet | - |
| `işlem` | Uygulanacak morfolojik işlem (varsayılan: "erode") | STRING | Evet | `"erode"`<br>`"dilate"`<br>`"open"`<br>`"close"`<br>`"gradient"`<br>`"bottom_hat"`<br>`"top_hat"` |
| `çekirdek_boyutu` | Yapılandırma elemanı çekirdeğinin boyutu (varsayılan: 3). Tek sayı olmalıdır. | INT | Evet | 3-999 |

## Çıktılar

| Çıktı Adı | Açıklama | Veri Türü |
| --- | --- | --- |
| `filtered` | Morfolojik işlem uygulandıktan sonraki işlenmiş görüntü veya maske | IMAGE veya MASK |

> Bu belge yapay zeka tarafından oluşturulmuştur. Herhangi bir hata bulursanız veya iyileştirme önerileriniz varsa, katkıda bulunmaktan çekinmeyin! [GitHub'da Düzenle](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Morphology/tr.md)

---
**Source fingerprint (SHA-256):** `0761006b6e794feb4e046cd17e18936d7d6aa4b84cca85deea475a73027aae91`
