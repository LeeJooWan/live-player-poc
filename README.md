# live-player-poc

DASH / HLS / CMAF 라이브·VOD를 재생하고 **재생 품질(QoE)과 종단 지연(E2E Latency)** 을 화면에서 바로 확인하는 정적 웹 플레이어 데모입니다.
빌드 도구 없이 HTML 한 장씩으로 동작하며, 재생 엔진은 [hls.js](https://github.com/video-dev/hls.js)와 [dash.js](https://github.com/Dash-Industry-Forum/dash.js)를 CDN에서 불러 씁니다(번들/재배포 없음, 버전·SRI 고정).

> A static web player demo for DASH / HLS / CMAF that shows QoE metrics and PDT-based end-to-end latency. No build step; hls.js and dash.js are loaded from a CDN (pinned + SRI).

**Live demo (GitHub Pages)**: [범용 플레이어](https://leejoowan.github.io/live-player-poc/) · [live-latency (지연 측정)](https://leejoowan.github.io/live-player-poc/live-latency/)

## 스크린샷

**범용 플레이어** (`index.html`) — DASH-IF 라이브 테스트 패턴 재생, QoE 오버레이
![범용 플레이어](docs/player.jpg)

**live-latency** (`live-latency/index.html`) — PDT 기반 E2E Latency, Edge Latency, 세션 시작 기준 패널. PDT가 포함된 로컬 모의 라이브 playlist로 만든 화면이라 수치는 예시입니다.
![live-latency](docs/live-latency.jpg)

> 스크린샷의 영상: *Big Buck Bunny* © Blender Foundation | [peach.blender.org](https://peach.blender.org), [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)

## 구성

| 파일 | 설명 |
|---|---|
| [`index.html`](index.html) | 범용 플레이어. `.mpd` → dash.js, `.m3u8` → hls.js 자동 선택, QoE 오버레이, 프리셋 스트림 |
| [`live-latency/index.html`](live-latency/index.html) | 지연 측정용 확장판. PDT 기반 **E2E Latency**, Audio-only 처리, DVR 탐색 바, MediaPackage v2 Startover(`start=`) 지원 |

## 기능

**공통**
- URL 확장자로 dash.js / hls.js 자동 선택, Safari 네이티브 HLS 폴백
- QoE 오버레이: 해상도, 비트레이트, 대역폭 추정, 버퍼, 드롭 프레임, Edge Latency, 상태 차트
- 라이브 목표 지연 고정(선택): 스크립트 상단 `LIVE_TARGET_DELAY_SEC` (기본 `null` = 라이브러리 기본값)

**`live-latency` 추가 기능**
- **Playing PDT / E2E Latency**: `E2E = 현재 시각 − 재생 중인 PROGRAM-DATE-TIME` (PC 시계 기준 근사치). Edge Latency(라이브 엣지 기준)와 함께 표시
- **탐색 바를 `video.seekable` 기준으로** 표시(라이브는 "라이브 엣지 대비 −mm:ss / DVR 창 mm:ss"), `⏮ 처음부터`, `● LIVE` 버튼
- **Audio-only 스트림** 감지 및 표시, media playlist 단독 URL의 비트레이트 근사(`~`)
- **Live Sync(segments)** 선택, 최근 로드한 URL 5개 저장(localStorage)
- **Start offset(분 전)**: URL에 `start=<epoch초>` 부착 (AWS Elemental MediaPackage v2 Startover)
- **세션 시작 기준**(KST 입력): 직접 입력 또는 주기(기본 50분) 자동 계산 → `start=<세션 시작 epoch초>`. 새 세션이 시작되면 로그 + 선택적 자동 재로드. 경로에 `/out/v1/`이 있는 URL에만 적용
- 에러 로그에 **실패한 요청 URL / HTTP 상태** 표시 (`HTTP 0` = CORS 차단·DNS·연결 실패)

### URL 파라미터 (`live-latency`)

| 파라미터 | 설명 |
|---|---|
| `?src=<인코딩된 URL>` | 열자마자 로드 (주소에 `?`·`&`가 있으면 반드시 인코딩) |
| `?sessionStart=<epoch초>` | 세션 시작 시각을 직접 지정 |
| `?sessionAnchor=<epoch초>&sessionPeriod=50` | 기준 시각 + 주기로 가장 최근 세션 시작을 자동 계산 |

## 실행

정적 파일이라 아무 정적 서버로 열면 됩니다. `file://`로 열면 브라우저 보안 정책 때문에 스트림 요청이 막힐 수 있으니 로컬 서버를 권장합니다.

```bash
# Python
python -m http.server 8080
# 또는 Node
npx serve .
```

`http://localhost:8080/` (범용), `http://localhost:8080/live-latency/` (지연 측정). GitHub Pages 같은 정적 호스팅에도 그대로 올라갑니다.

## 알아 둘 점

- **E2E Latency는 매니페스트에 `#EXT-X-PROGRAM-DATE-TIME`이 있어야 표시됩니다.** 없으면 `-`입니다. MediaPackage는 `ProgramDateTimeIntervalSeconds`를 0보다 크게 설정해야 합니다. DASH는 PDT 개념이 없어 `-`입니다.
- **CORS**: 스트림 서버는 브라우저 요청에 `Access-Control-Allow-Origin`을 돌려줘야 합니다. 특히 CloudFront의 `Managed-SimpleCORS` 응답 헤더 정책은 `Access-Control-Allow-Headers`가 비어 있어서, Chrome/Edge가 fetch/XHR마다 자동으로 붙이는 `Priority` 헤더가 있으면 CORS 헤더를 붙이지 않습니다(curl로는 정상으로 보여 원인 찾기가 어렵습니다). 허용 헤더를 `*`로 지정한 커스텀 응답 헤더 정책을 사용하세요.
- 프리셋의 스트림(Akamai, Mux, Apple, DASH-IF, Deutsche Welle 등)은 **제3자가 운영하는 공개 테스트 스트림**이라 언제든 바뀌거나 사라질 수 있습니다. 본인의 스트림 URL을 직접 입력해서 쓰세요.
- `live-latency`는 hls.js의 `liveDurationInfinity: true`를 사용합니다. 기본값(false)에서는 슬라이딩 윈도우 라이브의 `video.seekable.start(0)`이 항상 0이라 실제 DVR 범위를 반영하지 못합니다.
- 데모/측정 용도입니다. DRM, 광고, 접근성, 키보드 단축키 등 상용 플레이어 기능은 없습니다.

## 서드파티

| 라이브러리 | 버전 | 라이선스 | 로드 방식 |
|---|---|---|---|
| hls.js | 1.7.4 | Apache-2.0 | jsDelivr CDN (SRI) |
| dash.js | 5.3.0 | BSD-3-Clause | jsDelivr CDN (SRI) |
