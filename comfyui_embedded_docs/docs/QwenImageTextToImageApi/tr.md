# Qwen Image 3 Metinden Görsele

Qwen Image 3 Metinden Görüntüye, Qwen-Image 3.5 ve 3.0 modellerini kullanarak bir metin isteminden bir veya daha fazla görüntü üretir. Bir model seçip bir istem sağlarsınız ve düğüm, üretilen görüntüleri toplu olarak döndürür.

## Girdiler

### Ortak Girdiler

| Parametre | Açıklama | Veri Türü | Zorunlu | Aralık |
|-----------|-------------|-----------|----------|-------|
| `model` | Kullanılacak model (varsayılan: "qwen-image-3.0-pro"). Bu bileşik seçici ayrıca modele özgü istemi, genişliği ve yüksekliği sağlar; `qwen-image-3.5` bir arka plan seçeneği ekler ve negatif istemi yoktur. | DYNAMIC_COMBO | Evet | "qwen-image-3.5"<br>"qwen-image-3.0-pro"<br>"qwen-image-3.0" |
| `n` | Üretilecek görüntü sayısı; toplu olarak döndürülür (varsayılan: 1). | INT | Hayır | 1 ile 6 arası |
| `seed` | Üretim için kullanılacak tohum (varsayılan: 42). Her üretimden sonra otomatik olarak güncellenecek şekilde ayarlanabilir. | INT | Hayır | 0 ile 2147483647 arası |
| `prompt_extend` | İstemin yapay zekâ desteğiyle iyileştirilip iyileştirilmeyeceği (varsayılan: true). Gelişmiş seçenek. | BOOLEAN | Hayır | true<br>false |
| `watermark` | Sonuca yapay zekâ tarafından oluşturulmuş bir filigran eklenip eklenmeyeceği (varsayılan: false). Gelişmiş seçenek. | BOOLEAN | Hayır | true<br>false |

### qwen-image-3.5 Girdileri

`qwen-image-3.5` modeli seçildiğinde gösterilir.

| Parametre | Açıklama | Veri Türü | Zorunlu | Aralık |
|-----------|-------------|-----------|----------|-------|
| `prompt` | Görüntüyü açıklayan istem. İngilizce ve Çince destekler. En az 1 karakter içermelidir. | STRING | Evet | Serbest metin |
| `background` | Arka plan işleme (varsayılan: "auto"). `"transparent"` alfa kanallı bir görüntü döndürür ve istem yalıtılmış bir konuyu tanımladığında en iyi çalışır; `"auto"` istemi izler. | COMBO | Evet | `"auto"`<br>`"transparent"` |
| `width` | Toplam piksel alanı 512x512 ile 2560x2560 arasında olmalıdır; bu alan içindeki herhangi bir en boy oranı çalışır. (varsayılan: 1024) | INT | Hayır | 256 ile 2560 arası (adım 16) |
| `height` | Toplam piksel alanı 512x512 ile 2560x2560 arasında olmalıdır; bu alan içindeki herhangi bir en boy oranı çalışır. (varsayılan: 1024) | INT | Hayır | 256 ile 2560 arası (adım 16) |

### qwen-image-3.0-pro ve qwen-image-3.0 Girdileri

qwen-image-3.0-pro ve qwen-image-3.0 için ortaktır.

| Parametre | Açıklama | Veri Türü | Zorunlu | Aralık |
|-----------|-------------|-----------|----------|-------|
| `prompt` | Görüntüyü açıklayan istem. İngilizce ve Çince destekler. En az 1 karakter içermelidir. | STRING | Evet | Serbest metin |
| `negative_prompt` | Kaçınılması gerekenleri açıklayan negatif istem (varsayılan: ""). | STRING | Hayır | Serbest metin |
| `width` | Toplam piksel alanı 512x512 ile 2560x2560 arasında olmalıdır; bu alan içindeki herhangi bir en boy oranı çalışır. (varsayılan: 1024) | INT | Hayır | 256 ile 2560 arası (adım 16) |
| `height` | Toplam piksel alanı 512x512 ile 2560x2560 arasında olmalıdır; bu alan içindeki herhangi bir en boy oranı çalışır. (varsayılan: 1024) | INT | Hayır | 256 ile 2560 arası (adım 16) |

Not: `model` girdisi, `model` (model kimliği), `prompt` (zorunlu, en az 1 karakter içermelidir), `negative_prompt` (isteğe bağlı, yalnızca 3.0 modelleri), `background` (yalnızca `qwen-image-3.5`), `width` ve `height` alt alanlarına sahip bileşik bir seçicidir. `width` ve `height` değerlerinin birleşik piksel alanı 262,144 piksel (512x512) ile 6,553,600 piksel (2560x2560) arasında olmalıdır ve en boy oranı 1:8 ile 8:1 arasında kalmalıdır. `background` "transparent" olduğunda, istem sonuna saydam bir arka plan isteyen bir talimat eklenerek gönderilir ve görüntü RGBA olarak istenir.

## Çıktılar

| Çıktı Adı | Açıklama | Veri Türü |
|-------------|-------------|-----------|
| `image` | Üretilen görüntü veya görüntüler, toplu olarak döndürülür. | IMAGE |

> Bu belge yapay zeka tarafından oluşturulmuştur. Herhangi bir hata bulursanız veya iyileştirme önerileriniz varsa, katkıda bulunmaktan çekinmeyin! [GitHub'da Düzenle](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/QwenImageTextToImageApi/tr.md)

---
**Source fingerprint (SHA-256):** `47459c09cb46f262de0cf4ad452c7ce30faf145ccb906d5eacd0cb9d50be282e`
