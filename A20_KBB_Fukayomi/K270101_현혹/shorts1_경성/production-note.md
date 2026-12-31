# 현혹 쇼츠 1 제작 노트 — 왜 서울이 아니라 경성인가

제작: 2027-01-01, 로컬 저장만 (드라이브 업로드 안 함)
패키지: ../shorts-package.md 쇼츠 1

## 산출물
- cut-01.png ~ cut-05.png (1080x1920)
  - 01: 1935 경성 거리 전차 (AI 생성 일러스트, 글자·워터마크 없음, 인물 실루엣)
  - 02: 옛 지도풍 한성부 (AI 생성, 라벨 없음)
  - 03: 궁궐 문 실루엣 (AI 생성)
  - 04: 경기도 안 작아진 도시 개략지도 (PIL 코드 드로잉, 라벨·바다 이름 없음)
  - 05: 밤 호텔 창문 + 긴 검은머리 여주인 뒷모습 실루엣 (AI 생성, 실제 배우 얼굴 복사 없음)
- contact-sheet.jpg (5컷 나란히)
- narration-en.mp3 / narration-jp.mp3
  - EN voice avocado_v2:MAI_01, language en, speed 98
  - JP voice avocado_v2:vd4206_ja_jp_097915d9, language ja, speed 98
  - 대본: 패키지 English script / 日本語台本 그대로 + 앞에 훅 문장 추가
    - EN 훅: "Why wasn't Seoul called Seoul in 1935?"
    - JP 훅: 「1935年、ソウルはなぜソウルと呼ばれなかったのでしょうか」
  - 길이: EN 40.71초, JP 48.71초
- subs-en.ass / subs-jp.ass
  - 첫 3초 상단 훅 자막 크게: "Seoul Had Another Name" / 「ソウルには、別の名前があった」
  - 이후 나레이션 문장별 하단 자막, 문장 길이에 비례 배분
  - 폰트 Noto Serif CJK (EN: KR, JP: JP)
- shorts1-en.mp4 / shorts1-jp.mp4
  - 1080x1920, 24fps, H.264 CRF20, AAC 48kHz 192kbps
  - 컷 5장 균등 배분, 자막 burn-in (ffmpeg ass 필터)
- cover-en.jpg / cover-jp.jpg (1080x1920, 배경 cut-05 풀 이미지, PIL 제작)
  - 상단 12.5% 지점부터 제목 PORTRAITS OF DELUSION / 현혹, 금색+검은 외곽선+반투명 검은 띠
  - 아래 작은 줄 1935 · GYEONGSEONG / 1935年 · 京城
  - 하단 12% 이상 올려 훅 Seoul Had Another Name / ソウルには、別の名前があった
- cover-check.jpg: 썸네일 축소 + 상하 12% 크롭 확인 이미지

## 확인 결과
- 컨택트시트 눈 확인: 5컷 모두 글자·워터마크 없음, 인물은 실루엣/뒷모습, 배우 얼굴 없음
- 커버 체크 눈 확인: 축소·상하 12% 크롭 상태에서도 제목이 먼저, 훅이 그다음으로 읽힘 (EN/JP 모두)
- 영상 스펙·길이는 ffprobe로 확인 (아래 최종 수치 참조)

## 비고
- JP 커버 제목은 패키지 지시대로 한국어 제목 「현혹」 임시 사용 (공식 일본어 제목 확인 시 교체)
- cut-04는 AI 지도를 쓰지 않고 코드로 그린 개략지도
- raw/ 폴더에 AI 생성 원본 webp 보관
- ffprobe 최종: shorts1-en.mp4 40.71초 4.8MB, shorts1-jp.mp4 48.71초 4.5MB, 둘 다 h264 1080x1920 24fps, aac 48000Hz
- 프레임 추출 확인(frame-check.jpg): EN 1초 훅 자막 상단 + 하단 문장 자막, JP 20초 하단 자막 정상 burn-in
