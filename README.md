# 🎄 Christmas Window — WebGL2 GLSL Shader

실사 느낌의 크리스마스 창가 장면을 **단일 HTML 파일 · 의존성 0**으로 그리는 WebGL2 프래그먼트 쉐이더입니다.
모든 이미지가 수식(SDF 레이마칭 + 절차적 노이즈)으로 실시간 생성되며, 외부 이미지·폰트·스크립트·네트워크 요청이 전혀 없습니다.

A photorealistic Christmas window scene rendered entirely in **one self-contained HTML file** with WebGL2 GLSL — no textures, no libraries, no network. Every pixel is procedural (SDF raymarching, analytic lighting, noise-based detail) and loops seamlessly every 5 seconds.

**Live demo ▶ https://hojobul.github.io/christmas-shader/**  
Single file: [`index.html`](./index.html) — just open it in a browser.

## Preview

| Wide (16:9) | Vertical (9:16) |
| --- | --- |
| ![Wide preview](preview-wide.png) | ![Vertical preview](preview-vertical.png) |

> 화면 비율에 맞춰 구도가 자동으로 바뀝니다. 세로(9:16)에서는 창문이 왼쪽, 나무가 오른쪽 전경에 크게 들어옵니다.

## Features

- **단일 파일 · 의존성 0** — `index.html` 하나에 GLSL, UI, 렌더 파이프라인이 모두 들어 있습니다.
- **SDF 레이마칭 실내 장면** — 나무 창틀·창대·몰딩·벽지·커튼, 머그컵(도자기 유약과 커피), 유리병 속 양초와 녹은 왁스, 전나무(층별 가지 + 바늘 결), 오너먼트.
- **창밖 겨울 풍경** — 달빛이 감도는 구름, 산등성이와 바위·눈 텍스처, 능선 침엽수 숲, 눈 덮인 들판과 멀리 보이는 작은 불빛들.
- **유리 표현** — 프레넬 반사(창문에 비친 나무와 전구의 잔상, 이중 유리 고스트), 물결 굴절, 아래쪽 결로와 물방울, 촛불 열기로 옅어지는 김 서림.
- **DSLR 야간 사진 룩** — 초점을 창유리에 맞춘 피사계 심도(보케), HDR 블룸과 헐레이션, 46개 전구의 부드러운 발광(2200K–3000K 텅스텐·호박색), 촛불 불꽃, 머그컵에서 피어오르는 김, ACES 필름 톤매핑, 비네팅, 필름 그레인.
- **5초 심리스 루프** — 촛불·김·눈·전구 반짝임·미세한 핸드헬드 카메라 호흡이 모두 5초 주기에 맞춰져 `t=0`과 `t=5`가 같습니다.
- **자동 화질 조절** — 기기 성능에 맞춰 내부 렌더 해상도를 조절해 실시간 재생을 유지합니다.
- **조작** — `Space` 일시정지 · `Q` 화질(auto → high → low) · `F` 전체화면 · 모바일에서는 화면을 탭하면 하단 HUD가 나타납니다.
- **캡처용 URL 옵션** — `?t=1.0` 특정 시점 고정, `?q=0.75` 고정 렌더 스케일, `?clean` HUD 숨김, `?frost=0..1`, `?snow=0..1`, `?dbg=1|2|3`.
  콘솔에서는 `window.__setShaderTime(t)` / `window.__resumeShader()`로 프레임 단위 캡처가 가능합니다.

## Run

```bash
# 방법 1: 그냥 파일 열기
open index.html            # macOS
xdg-open index.html        # Linux
start index.html           # Windows

# 방법 2: 로컬 서버
python3 -m http.server 8000
# → http://localhost:8000
```

WebGL2를 지원하는 최신 Chrome / Edge / Firefox / Safari에서 동작합니다.

## Notes

- 순수 절차적 렌더링이라 모든 애니메이션(촛불, 김, 눈, 전구, 카메라)이 코드로 계산됩니다.
- 해상도가 큰 화면이나 구형 기기에서는 자동으로 내부 해상도를 낮춰 부드럽게 재생합니다.
- `preview-wide.png` / `preview-vertical.png`는 이 쉐이더가 실제로 렌더링한 프레임입니다.

## License

[MIT License](./LICENSE) © 2026 hojobul
