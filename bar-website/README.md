# Homie032 웹사이트

Claude 캔버스 시안에서 옮긴 정적 사이트. 빌드 없음 — `index.html`을 브라우저로 열면 바로 보임.

## 구조
- `index.html` — 전체 페이지 (인라인 스타일 + `<head>`의 CSS 애니메이션)
- `images/` — 매장 사진, 로고

## 애니메이션 (CSS scroll-driven, JS 없음)
- 인트로: 흰 화면 위 로고가 스크롤하면 서서히 사라짐 (`#intro`, `.intro-stage`)
- 맥주잔: 스크롤에 따라 차오름 (`.beer-liquid`, `.beer-foam`)
- 섹션 등장, 히어로 패럴랙스
- `prefers-reduced-motion` 존중, 미지원 브라우저는 정적으로 표시

## TODO
- [x] 실제 정보 반영 (메뉴, 가격, 주소, 영업시간, 전화 — 네이버 플레이스 기준)
- [ ] 소개 문구 사장님 확인/교체
- [ ] 원본 로고 파일(SVG/고해상도 PNG)로 교체
- [ ] 사진 WebP 변환
- [x] 버튼 링크 연결 (인스타, 네이버 지도, 카카오맵, 전화)
- [ ] 네이버 예약 개설되면 예약 버튼 연결
- [x] 지도 영역 채우기 (OpenStreetMap)
- [ ] og:image 절대 URL로 변경 (도메인 연결 후)
- [ ] 인라인 스타일을 CSS 파일로 정리 (선택)

## 배포
Cloudflare Pages (무료, 상업 용도 OK) — GitHub 레포 연결, 빌드 명령 없음, 출력 디렉터리 `/`.
