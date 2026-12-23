# 겨울 대표 시안 4종 (winter_v2_test4) — 2026-12-24

김석근님 `[시안 4종 먼저]` 지시(2026-12-24 00:30)로 뮤즈 2·3번 겨울 기획을 바탕으로 제작한 대표 시안 4종입니다. **LINE/OGQ 실제 업로드·심사 제출 없음.**

## 1. 시안 4종

| 번호 | 식별 코드 | 문구 | 표정·포즈·소품 |
| --- | --- | --- | --- |
| 01 | `01_cold` | 추워요 | 청록·크림 니트 목도리로 목까지 감고 두 앞발을 넣은 채 웅크림, 잔떨림·입김, 반쯤 뜬 새침한 눈 |
| 02 | `02_hotpack` | 핫팩 챙겨요 | 두 앞발로 하얀 사각 핫팩을 각각 들고 김 모락모락, 다정+새침한 눈 |
| 03 | `03_home` | 집이 최고예요 | 크림 담요 속에 쏙 들어가 연분홍-민트 머그컵을 양손으로 감싸고 김, 눈 감은 만족 미소 |
| 04 | `04_snow_textless` | (무문구) | 청록 목도리, 입김, 내리는 눈송이를 올려다보며 한 앞발로 받는 궁금한 표정 |

- 원본 태비냥 특징 유지: 갈색 태비 M자 무늬·올리브 그린 눈·분홍 코·흰 턱·수염, **방울 목걸이 없음**.
- 크리스마스 소품(산타·루돌프·트리) 없음.

## 2. 파일 구성

```
winter-v2-test4/
├─ line/              01.png ~ 04.png  (370×320 RGBA, 공식 산출명)
│                     01_cold.png · 02_hotpack.png · 03_home.png · 04_snow_textless.png (동일 파일 별칭)
├─ ogq/               01.png ~ 04.png  (740×640 RGBA, 공식 산출명)
│                     01_cold.png · 02_hotpack.png · 03_home.png · 04_snow_textless.png (동일 파일 별칭)
├─ src_1024/          01_cold.png ~ 04_snow_textless.png (1024×1024 RGBA)
├─ raw/               이미지 생성 원화 4종 (순백 배경 RGB)
├─ preview-winter4.png  라이트/다크 반반 미리보기 (1800×1320)
├─ verify/            규격검증.md · verification.json · verification.csv
├─ work/              build_winter4.py · make_preview.py · verify_winter4.py · cut_*.png
└─ tmp/               생성·검수 진단용 컷
```

## 3. 제작 방식

- `images --edit work/emoticon/test-4/raw/character_sheet.png`로 캐릭터 기준 시트를 편집 베이스로 4종 생성.
- 순백 배경 flood-fill 제거 → 수염 윤곽선 다크 브라운 `#2F1D11` 보강 → 흰 스티커 테두리(R≈19.5px, 1024 기준) → Pretendard Black 3중 레이어 문구 합성(01~03) → 규격별 리사이즈.
- 04는 문구 레이어 없이 무문구.

## 4. 검증 결과

- `verify/규격검증.md` 기준 **12/12 PASS** (src_1024 4 + line 4 + ogq 4)
- line: 370×320, RGBA 8bit, 모서리 알파 0, 여백 10px 이상, 77.6~102.3 KB
- ogq: 740×640, RGBA 8bit, 모서리 알파 0, 여백 16px 이상, 258.0~339.8 KB
- 파일 SHA256 중복 없음.
- 1차 `50388357` 24종 중복 비교: `../2026-12-24_겨울4종_중복비교표.md` — 중복 0 · 없음 4 → PASS.

## 5. 검토 링크

- 미리보기: https://jasonusmarket.github.io/assets/review/emoticon-2026-12-24-winter-v2-test4/preview-winter4.png
- 비교표: https://jasonusmarket.github.io/assets/review/emoticon-2026-12-24-winter-v2-test4/2026-12-24_%EA%B2%A8%EC%9A%B84%EC%A2%85_%EC%A4%91%EB%B3%B5%EB%B9%84%EA%B5%90%ED%91%9C.md
- 검증 JSON: https://jasonusmarket.github.io/assets/review/emoticon-2026-12-24-winter-v2-test4/verify/verification.json
