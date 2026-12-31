# Qwen Image 3 Düzenle

Bu düğüm, metin istemiyle yönlendirilen referans görselleri düzenlemek veya birleştirmek için Qwen-Image 3.5 ve 3.0 modellerini kullanır. 3.0 modelleri en fazla 3 referans görsel kabul ederken `qwen-image-3.5` en fazla 10 kabul eder ve bir düzenleme `mode` değeri ekler. Bir model seçer, istemi ve referans görselleri sağlarsınız; düğüm bir veya daha fazla oluşturulmuş görsel döndürür.

## Girdiler

### Ortak Girdiler

| Parametre | Açıklama | Veri Türü | Gerekli | Aralık |
|-----------|-------------|-----------|----------|-------|
| `model` | Kullanılacak model. Bu seçim ayrıca metin istemini, referans görsel girdilerini ve isteğe bağlı negatif istem gibi modele özgü seçenekleri içerir. | DYNAMIC_COMBO | Evet | "qwen-image-3.5"<br>"qwen-image-3.0-pro"<br>"qwen-image-3.0" |
| `size` | Çıktı çözünürlüğü. "match input" ilk referans görselin boyutunu yeniden kullanır, "auto" modelin aynı en boy oranına sahip bir boyut seçmesini sağlar, "custom" açık bir genişlik ve yükseklik belirler. | DYNAMIC_COMBO | Evet | "match input"<br>"auto"<br>"custom" |
| `n` | Oluşturulacak görsel sayısı; toplu olarak döndürülür. (varsayılan: 1) | INT | Hayır | 1 ile 6 arası |
| `seed` | Oluşturma için kullanılacak tohum. (varsayılan: 42) | INT | Hayır | 0 ile 2147483647 arası |
| `prompt_extend` | İstemin yapay zekâ yardımıyla geliştirilip geliştirilmeyeceği. (varsayılan: True) | BOOLEAN | Hayır | True<br>False |
| `watermark` | Sonuca yapay zekâ tarafından oluşturulan bir filigran eklenip eklenmeyeceği. (varsayılan: False) | BOOLEAN | Hayır | True<br>False |

### qwen-image-3.5 Girdileri

`qwen-image-3.5` modeli seçildiğinde gösterilir.

| Parametre | Açıklama | Veri Türü | Gerekli | Aralık |
|-----------|-------------|-----------|----------|-------|
| `images` | Genişletilebilir yuva: 1 ile 10 arasında referans görsel bağlayın (`image_1` ile `image_10` arası). İstemde bunlara @Image1, @Image2 vb. olarak atıfta bulunun; girdi sırasına göre numaralandırılır; toplu bir girdi, görsel başına bir kez sayılır. | IMAGE | Evet | 1 ile 10 arası |
| `prompt` | Düzenleme talimatları. İngilizce ve Çince ile girdi görsellerine @Image1 tarzı referansları destekler. (varsayılan: "") | STRING | Evet | - |
| `mode` | Düzenleme modu (varsayılan: "standard"). `"standard"` normal bir düzenleme gerçekleştirir. `"consistent"` istenen düzenleme dışındaki her şeyi değişmeden tutmaya çalışır ve arka planı kaldıramaz; birden fazla görsel olduğunda istem hangisinin düzenleneceğine karar verir ve `prompt_extend` devre dışıyken her zaman ilk görseldir. `"transparent"` alfa kanallı bir görsel döndürür. | COMBO | Evet | `"standard"`<br>`"consistent"`<br>`"transparent"` |

### qwen-image-3.0-pro ve qwen-image-3.0 Girdileri

Her iki model de aynı alt parametreleri paylaşır.

| Parametre | Açıklama | Veri Türü | Gerekli | Aralık |
|-----------|-------------|-----------|----------|-------|
| `prompt` | Düzenleme talimatları. İngilizce ve Çince ile girdi görsellerine @Image1 tarzı referansları destekler. (varsayılan: "") | STRING | Evet | - |
| `negative_prompt` | Kaçınılması gerekenleri açıklayan negatif istem. (varsayılan: "") | STRING | Hayır | - |

### Referans Girdileri (qwen-image-3.0-pro ve qwen-image-3.0)

| Parametre | Açıklama | Veri Türü | Gerekli | Aralık |
|-----------|-------------|-----------|----------|-------|
| `images` | Genişletilebilir yuva: 1 ile 3 arasında referans görsel bağlayın (`image_1`, `image_2`, `image_3`). İstemde bunlara @Image1, @Image2, @Image3 olarak atıfta bulunun; girdi sırasına göre numaralandırılır; toplu bir girdi, görsel başına bir kez sayılır. | IMAGE | Evet | 1 ile 3 arası |

### Özel Boyut Girdileri

`size` "custom" olarak ayarlandığında gösterilir.

| Parametre | Açıklama | Veri Türü | Gerekli | Aralık |
|-----------|-------------|-----------|----------|-------|
| `width` | Çıktı genişliği. Toplam piksel alanı 512x512 ile 2448x2448 arasında olmalıdır; bu alan içindeki herhangi bir en boy oranı çalışır. (varsayılan: 1024) | INT | Evet (`size` "custom" olduğunda) | 256 ile 2560 arası, adım 16 |
| `height` | Çıktı yüksekliği. Toplam piksel alanı 512x512 ile 2448x2448 arasında olmalıdır; bu alan içindeki herhangi bir en boy oranı çalışır. (varsayılan: 1024) | INT | Evet (`size` "custom" olduğunda) | 256 ile 2560 arası, adım 16 |

### Kısıtlamalar

- Metin istemi zorunludur ve en az bir karakter içermelidir.
- Maksimum referans görsel sayısı modele bağlıdır: `qwen-image-3.0-pro` ve `qwen-image-3.0` için 3, `qwen-image-3.5` için 10. Daha fazlası sağlanırsa hata verilir (toplu bir girdi, görsel başına bir kez sayılır).
- `size` "custom" olarak ayarlandığında açık genişlik ve yükseklik değerleri sağlanmalıdır ve doğrulanır: toplam piksel alanı 262,144 (512x512) ile 5,992,704 (2448x2448) piksel arasında olmalı ve en boy oranı 1:8 ile 8:1 arasında olmalıdır.
- `size` "match input" olarak ayarlandığında en az bir referans görsel gerekir çünkü ilk referans görselin boyutları kullanılır; boyutlar desteklenen alan ve en boy oranı aralığına sığacak şekilde ölçeklenir.
- `size` "auto" olarak ayarlandığında model, girdi en boy oranını koruyarak çıktı boyutunu (1.9-4.2 megapiksel) seçer.
- İstem referansları @Image1, @Image2 vb. kullanır ve girdi sırasına göre numaralandırılır; bağlı görsel sayısından daha yüksek bir dizine yapılan referans hata verir. Etiketler yalnızca sözcük sınırlarında tanınır, bu nedenle user@image1.com gibi adresler değiştirilmeden bırakılır.
- `qwen-image-3.5` ile her referans görsel, alfa kanalı korunarak dosya olarak yüklenir: görsel 2448x2448 piksele sığacak şekilde PNG olarak, ardından 2048x2048 piksele PNG olarak, ardından 2048x2048 piksele WebP olarak küçültülür ve API'nin 10 MB sınırı içinde kalan ilk biçim kullanılır. 3.0 modelleri her görseli satır içi veri URI'si olarak gönderir; görsel en fazla 2048x2048 piksele küçültülür ve PNG API boyut sınırını aşarsa JPEG olarak yeniden kodlanır.
- `qwen-image-3.5` ile `mode` düzenleme davranışını seçer: "standard" normal bir düzenleme gerçekleştirir; "consistent" istenen düzenleme dışındaki her şeyi değişmeden tutmaya çalışır ve arka planı kaldıramaz (alfa kanalı olan referans görseller önce beyaz üzerine düzleştirilir ve birden fazla görsel olduğunda istem hangisinin düzenleneceğine karar verir veya `prompt_extend` kapalıyken ilk görsel düzenlenir); "transparent" alfa kanallı bir görsel döndürür ve istemin sonuna saydam arka plan isteyen bir talimat ekleyerek gönderir.

## Çıktılar

| Çıktı Adı | Açıklama | Veri Türü |
|-------------|-------------|-----------|
| `IMAGE` | Toplu olarak döndürülen oluşturulan görsel veya görseller. En fazla `n` görsel döndürülür. | IMAGE |

> Bu belge yapay zeka tarafından oluşturulmuştur. Herhangi bir hata bulursanız veya iyileştirme önerileriniz varsa, katkıda bulunmaktan çekinmeyin! [GitHub'da Düzenle](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/QwenImageEditApi/tr.md)

---
**Source fingerprint (SHA-256):** `070635495e3545d339a1cbd0b2e6f0c4ef4af22d26175778ae9e120fb30f549d`
