# Blair Archive

7년차 여성복 디자이너 블레어(@by.blair_)의 착장 · 숙소 아카이브.

- 배포 주소: https://blair-archive.vercel.app/
- 빌드 없는 정적 페이지 — `index.html` 하나에 CSS·JS 인라인

## 구성
- **착장 정보** (기본 랜딩) — `2026.12 —` 타임라인
- **숙소** — `2026.11 —` 아남 깜란 리조트 카드
- **홈** — 프로필 + 인스타그램 · 협업 문의 + 최근 업데이트

## 파일
- `index.html` — 전체 페이지
- `assets/profile.jpg` — 프로필 사진 (720×720)
- `assets/anam_pool.jpg` — 더 아남 깜란 리조트 수영장 (1080×1440)

## 운영 메모
- 게시물 데이터는 `index.html` 안 `POSTS` 배열 하나만 고치면 숙소 탭과 홈 최근 업데이트가 함께 갱신됨
- 아고다 링크와 공정위 고지 문구는 원문 그대로 유지
  - `아고다 파트너스 활동으로 링크를 통한 예약 시 수수료를 제공받습니다.`
- `og:image` · `og:url` 은 배포 주소(`https://blair-archive.vercel.app/`) 기준 절대 URL
