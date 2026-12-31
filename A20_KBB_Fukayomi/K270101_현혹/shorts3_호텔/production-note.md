# 현혹 쇼츠 3 — 1935년 경성 호텔과 모던한 밤 제작 노트

작성: 2027-01-01, 코리아 BB / K드라마 후카요미 v2
패키지: `../shorts-package.md` 쇼츠 3
저장: 로컬만 (`~/workspace/korea-bb/hyeonhok/shorts3/`), 드라이브 업로드 안 함

## 산출물

| 파일 | 내용 |
|---|---|
| cut-01.png ~ cut-05.png | 1080x1920, 글자·워터마크 없음 |
| contact-sheet.jpg | 컷 5장 나란히 (1800x640) |
| narration-en.mp3 | EN 나레이션 39.60초 |
| narration-jp.mp3 | JP 나레이션 42.54초 |
| subs-en.ass / subs-jp.ass | 첫 3초 상단 훅 + 문장별 하단 자막 |
| shorts3-en.mp4 | EN 완성본 39.60초 |
| shorts3-jp.mp4 | JP 완성본 42.54초 |
| cover-en.jpg / cover-jp.jpg | 1080x1920 커버 |
| cover-check.jpg | 상하 12% 크롭 + 축소 확인용 |
| production-note.md | 이 문서 |

## 화면 구성 (5컷)

1. cut-01: 밤 호텔 외관, 창문마다 다른 불빛, 젖은 거리 반사. 여주인은 입구 근처 작은 뒷모습 실루엣.
2. cut-02: 전차 지나는 경성 거리, 빈 간판 불빛(글자 없음), 긴 검은머리 여주인 뒷모습.
3. cut-03: 백화점 황동 승강기 배경 + 다방 창가 테이블·축음기, 여주인 뒷모습 실루엣.
4. cut-04: 호텔 로비, 짐 든 여행자 실루엣과 긴 그림자, 계단 위 여주인 뒷모습.
5. cut-05: cut-01에서 파생. 전체를 어둡고 차갑게 낮추고 창문 하나만 불빛을 남김.

- 젊은 여주인은 우아한 긴 검은머리 1935년 한국 여성 분위기만 유사하게, 전 컷 실루엣/뒷모습 위주. 실제 배우 얼굴 복사 없음.
- cut-05는 별도 생성이 아니라 cut-01을 가공해 같은 호텔로 보이게 했다. 마지막 창문 외에 아주 희미한 잔광이 남아 있다.

## 나레이션

- 도구: `/opt/hatch/bin/tts`, speed 98
- EN: voice `avocado_v2:MAI_01`, language en. 첫 훅 문장 "What did a grand hotel mean in 1935 Gyeongseong?" 앞에 붙이고 패키지 English script 그대로.
- JP: voice `avocado_v2:vd4206_ja_jp_097915d9`, language ja. 첫 훅 문장 「1935年の京城で、大きなホテルはどんな場所だったのでしょうか」 앞에 붙이고 패키지 日本語台本 그대로.

## 자막

- 첫 3초 상단 크게: EN "A Hotel in 1935 Gyeongseong" / JP 「1935年京城のホテル」 (금색 세리프, 검은 외곽선)
- 이후 나레이션 문장별 하단 자막, 문장 길이에 비례해 시간 배분. 하단 여백 270px로 쇼츠 UI 영역 회피.
- 폰트: Noto Serif CJK (훅), Noto Sans CJK (본문)

## 영상

- 1080x1920, 24fps, H.264 CRF 20, AAC 48kHz 192kbps, faststart
- 컷 5장 균등 배분 (EN 각 약 7.92초, JP 각 약 8.51초), 컷마다 아주 느린 줌인
- 자막 burn-in (ffmpeg ass 필터)

## 커버

- 배경: cut-01 풀 이미지 (가장 강한 호텔 외관 컷)
- 상단 12.5%(240px)부터 제목: EN PORTRAITS OF / DELUSION 두 줄 122px 금색+검은 외곽선+반투명 검은 띠, JP 현혹 210px
  - EN 제목을 한 줄로 하면 72px까지 줄어 훅보다 작아져서 두 줄로 키웠다.
- 제목 아래 작은 줄: 1935 · GYEONGSEONG / 1935年 · 京城
- 하단 훅: 블록 하단이 하단에서 260px(13.5%) 위. EN "A Hotel in 1935 / Gyeongseong", JP 「1935年京城のホテル」 84px (제목 다음으로 큼)
- cover-check.jpg로 상하 12% 크롭+축소 상태 확인: 제목 먼저, 훅 그다음으로 읽힘. 제목 상단이 크롭 경계 바로 아래라 잘리지 않음.

## 확인 결과

- 컷 5장·커버 2장 모두 1080x1920 확인, 컨택트시트·커버체크 눈으로 확인.
- 영상 스펙은 ffprobe로 확인 (아래 최종 보고 참조).
- 드라이브 업로드 안 함. 중간 생성 파일(webp/json)은 삭제함.
