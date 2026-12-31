# Blair Archive

7년차 여성복 디자이너 블레어(@by.blair_)의 착장 · 숙소 아카이브.

- 배포 주소: https://byblair.vercel.app/
- 빌드 없는 정적 페이지 — `index.html` 하나에 CSS·JS 인라인

## 구성
- **홈** (기본 랜딩) — 프로필 + 인스타그램 · 협업 문의 + 최근 업데이트(`착장 보기 →`)
- **착장 정보** — `2026.12 —` 코트의 기준(플로움 Mocha Coat - Half) 카드
- **숙소** — `2026.11 —` 아남 깜란 리조트 카드

## 파일
- `index.html` — 전체 페이지
- `assets/profile.jpg` — 프로필 사진 (720×720)
- `assets/anam_pool.jpg` — 더 아남 깜란 리조트 수영장 (1080×1440)
- `assets/coat_criteria_cover.jpg` — 12.23 코트의 기준 커버 사진 (1080×1440, 3:4 크롭)
- `assets/flowoom_mocha.jpg` — 플로움 Mocha Coat - Half 상품 썸네일 (600×600)
- `assets/bg_ribbon.jpg` — 페이지 배경 (블러쉬 실크 리본, 1080×1920)

## 디자인 메모
- 전체 배경: 고정 레이어(`.bg`)에 `bg_ribbon.jpg` cover + 은은한 아이보리 베일(rgba(255,250,248,.28~.30))
- 상단 헤더 · 탭바: 반투명 화이트 + `backdrop-filter: blur(12~14px)`
- 착장 카드 · 숙소 카드: 기울기 0° 흰색 폴라로이드 프레임 — 사진 → 날짜 · 메모 → 얇은 구분선 → 링크 행, 제휴·수수료 고지(.disclosure.disclosure-shop)는 카드 바깥 아래쪽 한 곳에 통일
- 착장 상품 행: 썸네일 · 브랜드 · 상품명 · 정가 취소선 · 할인율 · 판매가 · 검정 원 `29` 배지, 고지는 카드 바로 아래 차콜 한 줄

## 운영 메모
- 게시물 데이터는 `index.html` 안 `OUTFITS`(착장 정보) · `STAYS`(숙소) 배열을 고치면 각 탭과 홈 최근 업데이트가 함께 갱신됨
- 아고다 링크와 공정위 고지 문구는 원문 그대로 유지
  - `아고다 파트너스 활동으로 링크를 통한 예약 시 수수료를 제공받습니다.`
- 29CM 큐레이터 링크와 고지 문구도 원문 그대로 유지
  - `https://curator.29cm.co.kr/short-link/goods/cp1eo9eu`
  - `이 링크는 29CM 큐레이터 활동의 일환으로, 구매 시 일정 수수료를 제공받습니다.`
- `og:url` · `og:image` · `canonical` 은 배포 주소(`https://byblair.vercel.app/`) 기준 절대 URL
