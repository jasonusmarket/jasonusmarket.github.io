# 겨울 이모티콘 전체 (winter_v2_full) — LINE 40종 · OGQ 24종 · 2026-12-24 (2026-12-25 보완 반영)

김석근님 **`[그대로 전체 제작]`** 승인(2026-12-24 06:42)으로 뮤즈 2·3번 겨울 기획을 바탕으로 제작한 **LINE 2차 40종**과 **OGQ 2탄 24종** 패키지입니다.
**LINE·OGQ 실제 업로드·심사 제출 없음** — 5번(뮤즈) 표준 검사표 검수 PASS + 김석근님 최종 승인 후 6번 업로드로 진행합니다.

## 1. 구성

| 세트 | 구성 | 규격 |
| --- | --- | --- |
| LINE 2차 40종 | 대표 시안 4종(01~04, winter-v2-test4 계승) + 신규 36종(05~40) · 무문구 4종(04·38·39·40) | 스티커 370×320 RGBA 8bit · main 240×240 · tab 96×74 · **72dpi** · 1MB 이하 |
| OGQ 2탄 24종 | 대표 시안 4종(01~04 계승) + 신규 20종(05~24, 블로그 댓글·답방 + 겨울 인사) · 무문구 1종(04) | 스티커 740×640 RGBA 8bit · main 240×240 · tab 96×74 · **72dpi** · 1MB 이하 |

- 확정 문구 반영: `멋져요`(LINE 23, 1차 `최고!`·`화이팅!`과 안 겹침) · `잘 쉬어요`(LINE 24, `수고했어요` 교체)
- 03 `집이 최고예요` 문구는 **그대로 유지**(변경 금지 지시)
- 원작 태비냥 특징 유지: 갈색 태비 M자 무늬·올리브 그린 눈·분홍 코·흰 턱·흰 수염, 방울 목걸이 없음, **크리스마스 소품(산타·루돌프·트리) 배제**
- 2026-12-24 뮤즈 5번 검수 보완사항(**72dpi 메타데이터**) 반영: 모든 PNG 저장 시 `dpi=(72, 72)` 명시 → 실측 최소 72.01dpi

## 2. 파일 구성

```
winter-v2-full/
├─ line/       01.png~40.png (370×320) · main.png (240×240) · tab.png (96×74)
├─ ogq/        01.png~24.png (740×640) · main.png (240×240) · tab.png (96×74)
├─ src_1024/   line_01_cold.png~line_40_heart.png · ogq_01_cold.png~ogq_24_blog_useful.png (1024×1024)
├─ raw/        신규 생성 원화 56장 (1024×1024 RGB 순백 배경)
├─ preview-line-40.png · preview-ogq-24.png  (라이트/다크 반반 미리보기, 2400px)
├─ verify/     규격검증.md · verification.json · verification.csv (132장 PASS 132 / FAIL 0)
├─ work/       build_full.py · make_previews.py · verify_full.py · gen_images.py · spec.py · cut_*.png · font_report.txt
├─ tmp/        제작 진단용 컨택트시트·줌 컷·업로드 로그
├─ 05_업로드_패키지/  LINE_winter_v2_40.zip (42 files) · OGQ_winter_v2_24.zip (26 files)
└─ README.md   이 문서
```

- `line/main.png`·`ogq/main.png` = `01_cold`(추워요) 1024 원본을 240×240으로 축소, `tab.png` = `01_cold` 얼굴 상단 58% 크롭(1차 `50388357`과 같은 방식).

## 3. 제작 방식

- **원화 생성**: Pickle 내장 `images` 명령(`--edit work/emoticon/test-4/raw/character_sheet.png`)으로 캐릭터 기준 시트를 베이스로 56종 생성(LAYER: 순백 배경, 글자·워터마크 없음, 크리스마스 소품 금지).
  - 1차 콘택트시트 검수 후 10종 재생성(구도·소품 차별화): LINE 09·13·28·30·38 / OGQ 10·13·15·18·19·24 → 최종본 반영.
- **후가공(Python)**: 순백 배경 flood-fill 투명화 → 수염 외곽선 다크 브라운 `#2F1D11` 보강 → 흰 스티커 테두리(R≈19.5px, 1024 기준) → Pretendard Black 3중 레이어 문구(다크 브라운 외곽선→흰 테두리→감정별 글자색, 자동 폰트 축소) → 규격별 합성(1024·OGQ 740×640·LINE 370×320) → 모든 PNG `dpi=(72,72)` 저장.
- **폰트**: Pretendard Black v1.309 (SIL Open Font License 1.1, 상업 사용 가능) — `2026-12-19_사용폰트_및_제작이력.md` 참조.
- **OGQ AI 신고 참고**: 외부 AI 생성 + 후가공·재구성이므로 표준 검사표 기준 **`AI 활용`** 예정(실제 비중으로 최종 판단).

## 4. 검증 결과 (`verify/규격검증.md`)

- 총 **132장 PASS 132 / FAIL 0** (line 42 + ogq 26 + src_1024 64)
- 전 PNG `RGBA`·`bit 8`·`color_type 6`·모서리 4곳 알파 0·**dpi 최소 72.01** (x·y)
- line 01~40: 370×320, 76.9~138.2KB(1MB 이하), 여백 상 10~26/하 10~18px(내용 폭에 따라 좌우 10~101px)
- ogq 01~24: 740×640, 227.5~365.4KB, 여백 상 16/하 16~24px(좌우 26~193px)
- main 240×240·tab 96×74 모두 RGBA 8bit·72dpi·모서리 알파 0
- 같은 세트 내 SHA256 중복 없음. 그룹 간 동일 파일은 의도된 사본(대표 시안 4종 공용, main/tab 01 대표 기준).
- **중복 비교(1차 `50388357` 24종·세트 내): 중복 0 · 유사 0 · 없음 64 → PASS** — `../2026-12-24_겨울전체_중복비교표.md`

## 5. 변경 이력

### 2026-12-25 — 뮤즈 5번 검수 보완 1 + 동일 원인 선제 정리

- **원인**: `work/build_full.py`의 `enhance_whiskers()`(수염 외곽선 보강)가 밝은 회색·베이지 소품을 수염 성분으로 오인해 `#2F1D11`로 덧칠했음(raw 원화에는 없음).
- **수정**: 보강 대상을 **얇은 수염 성분만**으로 제한 — ① 평균 두께 `2×면적/경계픽셀 ≤ 3.25px`, ② 성분 주변(13×13 링)이 흰색·투명 배경(비율 ≥ 0.6). 전체 56종 신규 스티커를 이 필터로 재합성.
- **재합성으로 바뀐 스티커 18종** (스티커·1024 원본 각 1장씩 총 36파일 변경, 나머지 96파일은 바이트 동일):
  - LINE: `07` 눈 와요(창틀) · `11` 붕어빵이다!(김) · `13` 호호 불어요(입김) · `16` 온천 가고 싶어요(증기) · `17` 눈사람 만들었어요 · `18` 눈싸움 하자 · `20` 썰매 타자 · `21` 새해 복 많이 받아요 · `22` 벌써 연말? · `29` 우산 챙기세요(우산 천·눈바닥) · `30` 따뜻한 물 마셔요 · `35` 국물이 땡겨요 · `38` (무문구) 코끝 눈송이 · `39` (무문구) 머리 위 눈뭉치
  - OGQ: `06` 답방 왔어요 · **`14` 또 왔어요(문틀 얼룩 — 뮤즈 보완 1)** · `18` 따뜻한 겨울 보내세요 · `23` 잘 보고 갑니다(눈바닥)
- **재검증**: 132장 PASS 132 / FAIL 0 · dpi 최소 72.01 · 모서리 알파 0 · 1MB 이하 유지 (`verify/규격검증.md`·`verification.json`·`verification.csv` 재생성).
- **패키지 재생성**: `05_업로드_패키지/LINE_winter_v2_40.zip` 3,761,235B · `OGQ_winter_v2_24.zip` 7,030,576B (루트 평면 main·tab·01~NN, 각 42/26장) · `preview-line-40.png`·`preview-ogq-24.png` 재생성.
- 수정 전 원본은 `tmp/fix14/backup_full/`에 보관.

## 6. 링크

- Drive `03_제작_중복비교표/winter_v2_full`: https://drive.google.com/drive/folders/1VyWqo02wPrTjHJ3NoP-08cn3RjGSj0km
  - line: https://drive.google.com/drive/folders/1hEJhIdEXzy8QkTXZUZIBOUdn74ySwscx
  - ogq: https://drive.google.com/drive/folders/1WwYlicM-uI853YAqA_8WjFnmH9pSeZWy
  - verify: https://drive.google.com/drive/folders/1z3d0dmfb2mueebhUGD91i_BiT2dGLedW
- Drive `05_업로드_패키지` (ZIP): https://drive.google.com/drive/folders/1SxmgLQBpKvqaojg1Rzakyhx9qK2Yy9Nv
  - LINE_winter_v2_40.zip: https://drive.google.com/file/d/1M7vOUpwcL50U3BeL-F-Az-3QPIH1qwnK/view
  - OGQ_winter_v2_24.zip: https://drive.google.com/file/d/1vUFLHJJxUPSvO0aBLkPhSiB21EGYz3TN/view
- 중복 비교표(Docs): https://docs.google.com/document/d/1lTKAFHtZbdrphDoF_OYR4jLqLjKjTKzB/edit
- 등록 메타데이터(2026-12-25 보완 2): `겨울_이모티콘_2차_등록_메타데이터.md` — https://docs.google.com/document/d/1W-iJW_RFD6n8Q55rxiOxtFFmdf5peKh0/edit?usp=drivesdk
- GitHub Pages `assets/review/emoticon-2026-12-24-winter-v2-full/`:
  - https://jasonusmarket.github.io/assets/review/emoticon-2026-12-24-winter-v2-full/preview-line-40.png
  - https://jasonusmarket.github.io/assets/review/emoticon-2026-12-24-winter-v2-full/preview-ogq-24.png
  - https://jasonusmarket.github.io/assets/review/emoticon-2026-12-24-winter-v2-full/2026-12-24_%EA%B2%A8%EC%9A%B8%EC%A0%84%EC%B2%B4_%EC%A4%91%EB%B3%B5%EB%B9%84%EA%B5%90%ED%91%9C.md
  - https://jasonusmarket.github.io/assets/review/emoticon-2026-12-24-winter-v2-full/verify/verification.json
  - 개별 PNG: `.../line/01.png`~`40.png` · `.../ogq/01.png`~`24.png` (+ main·tab)
