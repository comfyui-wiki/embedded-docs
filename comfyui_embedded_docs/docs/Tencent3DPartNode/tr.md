# Hunyuan3D: 3D Parça

Bu düğüm, Tencent Hunyuan3D API'sini kullanarak 3D modelin bileşenlerini yapısına göre otomatik olarak tanımlar ve üretir. Bir GLB veya FBX modeli kabul eder, işler ve yeni bir GLB dosyası döndürür. GLB'de her parça ayrı bir nesnedir ve her biri kendi rengine sahiptir. Orijinal dokular ve rigging korunmaz.

## Girdiler

| Parametre | Açıklama | Veri Türü | Zorunlu | Aralık |
|-----------|-------------|-----------|----------|-------|
| `model_3d` | GLB veya FBX formatında 3D model. Modelin 30000'den az yüzü olmalıdır. | FILE3D | Evet | GLB, FBX, Any |
| `seed` | Tohum, düğümün yeniden çalıştırılıp çalıştırılmayacağını kontrol eder; sonuçlar tohumdan bağımsız olarak deterministik değildir. (varsayılan: 0) | INT | Evet | 0 ile 2147483647 |

**Not:** `model_3d` girdisi yalnızca GLB veya FBX formatındaki dosyaları destekler. Farklı bir 3D dosya formatı sağlanırsa düğüm hata verir.

## Çıktılar

| Çıktı Adı | Açıklama | Veri Türü |
|-------------|-------------|-----------|
| `FBX` | İşlenmiş 3D model, GLB dosyası olarak döndürülür. | FILE3DGLB |

> Bu belge yapay zeka tarafından oluşturulmuştur. Herhangi bir hata bulursanız veya iyileştirme önerileriniz varsa, katkıda bulunmaktan çekinmeyin! [GitHub'da Düzenle](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Tencent3DPartNode/tr.md)

---
**Source fingerprint (SHA-256):** `54b5b9a1185fc061712385c0668f29df168ed5beefcd2ed16598bb5c71a4c37d`
