# TripNote KR — 도시별 여행 가이드 허브

직접 계산하고 비교하는 여행 가이드 허브입니다. 루트(`/`)는 도시별 가이드를 모아 보여 주는 **TripNote KR** 허브이고, 지금은 **후쿠오카 가이드**(`/fukuoka/`)가 열려 있습니다. 오사카·교토, 도쿄, 다낭·호이안 가이드는 준비 중으로 표시됩니다.

- **공개 사이트 (Cloudflare Workers)**: https://tripnote-kr.sd156.workers.dev/
- **후쿠오카 가이드**: https://tripnote-kr.sd156.workers.dev/fukuoka/
- **GitHub Pages 미러**: https://leega-ram.github.io/tripnote-kr/ (`main`과 `gh-pages` 브랜치가 같은 커밋을 가리킴)
- **저장소**: https://github.com/LeeGa-ram/tripnote-kr (구 `fukuoka-guide`, 이름 변경됨)

## 파일 구성

- `index.html` — **TripNote KR 루트 허브**. 히어로(트립/노트 한글 낙관 + TripNote KR 브랜드), 도시 카드 그리드(후쿠오카 `./fukuoka/`로 연결되는 운영 중 카드 + 오사카·교토·도쿄·다낭·호이안 준비 중 카드), 가이드 원칙, 광고·제휴 안내. `fukuoka-build/hub.html`에서 생성됩니다.
- `og-image.png` — 루트 허브 1200×630 소셜 공유 이미지 (`fukuoka-build/make_hub_og_image.py`로 생성).
- `fukuoka/index.html` — **후쿠오카 가이드** (`fukuoka-build/template.html` + `build.py`로 생성). 상단에 `← TripNote 홈` 링크(`../`)가 있고, 예산 공유 문구의 링크는 `https://tripnote-kr.sd156.workers.dev/fukuoka/`입니다.
- `fukuoka/og-image.png` — 후쿠오카 가이드 1200×630 소셜 공유 이미지 (`fukuoka-build/make_og_image.py`로 생성).
- `robots.txt` / `sitemap.xml` — 검색엔진 색인용. 루트(`/`)와 `/fukuoka/` 두 주소를 `https://tripnote-kr.sd156.workers.dev/` 기준으로 안내합니다.
- `.nojekyll` — GitHub Pages Jekyll 비활성화.

## 후쿠오카 가이드에 담긴 것

- **총예산 계산기**: 2박3일·3박4일, 인원(성인·어린이), 숙소 등급(실속/스탠더드/프리미엄), 왕복 항공권, 식비·쇼핑, 공항 이동 수단, 교통패스 포함 여부, 환율(기본 100엔 = 900원 · 편집 가능한 추정치)을 조합해 원화·엔화 총예산과 항목별 비중을 바로 보여 줍니다. 결과 카드의 **「내 예산 결과 공유하기」** 버튼으로 모바일 공유 시트(지원 기기) 또는 클립보드 복사로 결과 요약과 사이트 링크를 바로 공유할 수 있습니다.
- **공항 이동법 비교**: 후쿠오카 공항 국제선 터미널에서 하카타·텐진으로 가는 지하철 공항선, 하카타역 직행버스, 텐진 특급 Airport Express, 택시 요금·소요 시간·막차·승강장 정보 (하카타행 / 텐진행 / 심야·가족 필터).
- **교통패스 계산기**: 여행 동선(유후인 왕복 / 버스 다도시 / JR 다도시)과 인원 구성(성인만 / 어린이 동반)을 고르면 가장 저렴한 패스 조합과 함께 마이리얼트립 예약 링크를 바로 보여 줍니다.
- **패스 비교표**: 산큐패스 북부큐슈 vs JR 북큐슈 레일패스 요금·할인·사용 방식 비교 + 산큐패스·JR 북큐슈 레일패스·유후인 1일 버스투어 마이리얼트립 링크.
- **숙소 비교**: 하카타역권·기온역권·텐진역권 대표 호텔 6곳의 위치·체크인/아웃·대욕장·조식·객실 크기·휴관 공지와 마이리얼트립 최저가 링크.
- **유후인 료칸·온천 가이드**: 대욕장 / 전세탕·가족탕 / 객실 노천탕 구분 가이드와 유후인 대표 료칸 5곳(산스이칸·바이엔·호테이야·카이 유후인·카메노이 벳소)의 참고가·송영·온천·식사 정보. 마이리얼트립에서 판매 중인 4곳에는 예약 링크가 붙어 있고, 카메노이 벳소는 2026년 12월 기준 마이리얼트립에서 상품을 찾지 못해 링크 없이 안내만 표시합니다.
- **광고·제휴 안내 (공정위 대가성 문구)**: 허브와 후쿠오카 페이지 상단에 확정 문구로 표기합니다 — "이 페이지의 일부 링크는 마이리얼트립 마케팅 파트너 활동의 일환으로, 예약·구매 시 일정액의 수수료를 제공받습니다." 모든 제휴 링크는 `target="_blank" rel="sponsored noopener noreferrer"` 속성을 사용합니다. 후쿠오카 페이지에는 검증된 마이리얼트립 제휴 링크 13개가 들어 있습니다.
- **SEO·소셜 공유**: 루트·후쿠오카 각각 `canonical`, `meta description`, Open Graph(`og:title`·`og:description`·`og:url`·`og:image` 1200×630), `twitter:card=summary_large_image`, `robots.txt`, `sitemap.xml`, `og-image.png` 포함.

순수 HTML/CSS/JS 정적 파일로, 별도 서버 빌드 없이 Cloudflare Workers(정적 자산)와 GitHub Pages에서 서빙됩니다. 타이포그래피는 Pretendard(본문·제목·숫자·가격, tabular-nums), Hahmlet(스탬프·섹션 번호·강조) 웹폰트를 불러오며, 라이트/다크 모드를 지원합니다. 페이지에는 한자·가나가 전혀 쓰이지 않습니다(섹션 표식은 01~02 숫자, 낙관은 '트립/노트'·'후쿠오카').

## 빌드·검증

```bash
python3 fukuoka-build/build.py               # 허브 + 후쿠오카 공개본 + 미니앱본 생성
python3 fukuoka-build/make_hub_og_image.py   # 루트 허브 og-image.png
python3 fukuoka-build/make_og_image.py       # 후쿠오카 og-image.png
python3 fukuoka-build/smoke_test.py          # 한자·가나 0건, 링크·계산기 스모크 테스트
```

수정한 뒤에는 `main`과 `gh-pages` 두 브랜치에 함께 푸시해야 GitHub Pages 미러와 Cloudflare Workers가 같이 갱신됩니다.
