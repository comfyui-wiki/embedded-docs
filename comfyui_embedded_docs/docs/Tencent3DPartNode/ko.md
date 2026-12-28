# Hunyuan3D: 3D 파트

이 노드는 Tencent Hunyuan3D API를 사용하여 3D 모델의 구조를 기반으로 구성 요소를 자동으로 식별하고 생성합니다. GLB 또는 FBX 모델을 입력받아 처리한 후 새 GLB 파일을 반환합니다. GLB에는 파트마다 하나의 개체가 있으며 각자 고유한 색상을 가집니다. 원본 텍스처와 리깅은 유지되지 않습니다.

## 입력

| 매개변수 | 설명 | 데이터 타입 | 필수 여부 | 범위 |
|-----------|-------------|-----------|----------|-------|
| `model_3d` | GLB 또는 FBX 형식의 3D 모델입니다. 모델은 30000개 미만의 면을 가져야 합니다. | FILE3D | 예 | GLB, FBX, Any |
| `seed` | seed는 노드가 다시 실행되어야 하는지 여부를 제어합니다. 결과는 seed와 관계없이 비결정적입니다. (기본값: 0) | INT | 예 | 0 ~ 2147483647 |

**참고:** `model_3d` 입력은 GLB 또는 FBX 형식의 파일만 지원합니다. 다른 3D 파일 형식이 제공되면 노드에서 오류가 발생합니다.

## 출력

| 출력 이름 | 설명 | 데이터 타입 |
|-------------|-------------|-----------|
| `FBX` | 처리된 3D 모델로, GLB 파일로 반환됩니다. | FILE3DGLB |

> 이 문서는 AI에 의해 생성되었습니다. 오류를 발견하거나 개선 제안이 있으시면 기여해 주세요! [GitHub에서 편집](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Tencent3DPartNode/ko.md)

---
**Source fingerprint (SHA-256):** `54b5b9a1185fc061712385c0668f29df168ed5beefcd2ed16598bb5c71a4c37d`
