# TripNote KR — 도시별 여행 가이드 허브

직접 계산하고 비교하는 여행 가이드 허브입니다. 사이트는 3개 페이지로 나뉩니다.

- **`/`** — **TripNote KR** 허브: 후쿠오카 가이드 카드 + 독립 **여행 예산 계산기** 카드
- **`/fukuoka/`** — **후쿠오카 가이드**: 공항 이동 · 교통패스 비교 · 권역별 코스·루트 빌더 · 시내 숙소 6곳 · 유후인 료칸 5곳 (계산기 폼 없음, 예산은 `/budget/`으로 연결)
- **`/budget/`** — **여행 예산 계산기** (`?city=fukuoka` 기본): 출국일·귀국일 총예산 계산기 v3

주소:

- **공개 사이트 (Cloudflare Workers)**: https://tripnote-kr.pages.dev/
- **후쿠오카 가이드**: https://tripnote-kr.pages.dev/fukuoka/
- **여행 예산 계산기**: https://tripnote-kr.pages.dev/budget/?city=fukuoka
- **GitHub Pages 미러**: https://leega-ram.github.io/tripnote-kr/ (`main`과 `gh-pages` 브랜치가 같은 커밋을 가리킴)
- **저장소**: https://github.com/LeeGa-ram/tripnote-kr

## 파일 구성

- `index.html` — **TripNote KR 루트 허브**. 히어로, 독립 **여행 예산 계산기** 카드(`./budget/?city=fukuoka`), 도시 카드 그리드(후쿠오카 `./fukuoka/` + 준비 중 도시), 가이드 원칙, 광고·제휴 안내. `fukuoka-build/hub.html`에서 생성됩니다.
- `og-image.png` — 루트 허브 1200×630 소셜 공유 이미지 (`fukuoka-build/make_hub_og_image.py`로 생성).
- `fukuoka/index.html` — **후쿠오카 가이드** (`fukuoka-build/template.html` + `build.py`로 생성). 상단 `← TripNote 홈`(`../`), 히어로·하단·퀵내비의 `🧮 후쿠오카 예산 계산하기` CTA(`../budget/?city=fukuoka`, GA4 `budget_open`의 `source: hero|bottom|nav`).
- `fukuoka/og-image.png` — 후쿠오카 가이드 1200×630 소셜 공유 이미지 (`fukuoka-build/make_og_image.py`로 생성). `/budget/`의 OG 이미지로도 재사용합니다.
- `budget/index.html` — **여행 예산 계산기** (`fukuoka-build/budget.html` + `build.py`로 생성). `?city=` 프리셋(현재 `fukuoka`), `← 후쿠오카 가이드로`(`../fukuoka/`), `← TripNote 홈`(`../`). 공유 문구 링크는 `https://tripnote-kr.pages.dev/budget/`.
- `robots.txt` / `sitemap.xml` — 검색엔진 색인용. `/`, `/fukuoka/`, `/budget/` 세 주소를 `https://tripnote-kr.pages.dev/` 기준으로 안내합니다.
- `.nojekyll` — GitHub Pages Jekyll 비활성화.

## 여행 예산 계산기 (`/budget/`)에 담긴 것

- **기간**: 출국일·귀국일 date picker, `N박 M일` 배지 + 요일 표시, 최소 1박·최대 30박 자동 보정 안내, 미쓰이 가든 호텔 후쿠오카 기온 휴관일(2027-01-10~15) 겹침 경고.
- **인원**: 성인(1~6명)·어린이(`만 2세~`, 0~4명) 스텝퍼. 항공권은 만 2세~, 지하철·JR 패스 어린이 반값은 만 6~11세 구분 안내.
- **숙소 일정**: `+ 숙소 추가`로 여러 숙소를 이름·박수·1박 요금(₩)으로 나눠 입력. 후쿠오카·유후인 숙소 11곳 `<datalist>` 자동완성, `지도` Google Maps 링크, `총 N박 중 M박 배정` 배지.
- **금액 입력(상한 없음)**: 왕복 항공권(₩, 천원 단위), 식비·간식·카페(¥, 1인 1일), 쇼핑·기념품(¥, 1인 총액), 환율(기본 100엔 = 900원, 편집 가능).
- **공항 이동·교통패스**: 지하철 / 버스 · 하카타 / 버스 · 텐진 / 택시(추정), 산큐패스 2·3일 / JR 북큐슈 3·5일 선택과 적합도 안내.
- **천원 단위 반올림**: 표시되는 항목별 원화 금액의 합 = 표시 총액.
- **공유**: 「내 예산 결과 공유하기」 → 모바일 공유 시트 또는 클립보드 복사.
- **도시 확장**: `budget.html`의 `CITY_PRESETS`에 도시 하나를 추가하면 `?city=osaka` 등으로 프리셋(숙소 목록·기본 숙소·공항 이동·교통패스·휴관 공지·지도 검색어·공유 문구)이 통째로 바뀝니다.
- **GA4 이벤트**: `budget_share`, `stay_add`, `map_click`, `guide_back` (허브·가이드의 `budget_open` 포함).

## 후쿠오카 가이드 (`/fukuoka/`)에 담긴 것

- **공항 이동법 비교**: 후쿠오카 공항 국제선 터미널에서 하카타·텐진으로 가는 지하철 공항선, 하카타역 직행버스, 텐진 특급 Airport Express, 택시 요금·소요 시간·막차·승강장 정보 (하카타행 / 텐진행 / 심야·가족 필터).
- **교통패스 계산기**: 여행 동선(유후인 왕복 / 버스 다도시 / JR 다도시)과 인원 구성(성인만 / 어린이 동반)을 고르면 가장 저렴한 패스 조합과 함께 마이리얼트립 예약 링크를 바로 보여 줍니다.
- **패스 비교표**: 산큐패스 북부큐슈 vs JR 북큐슈 레일패스 요금·할인·사용 방식 비교 + 산큐패스·JR 북큐슈 레일패스·유후인 1일 버스투어 마이리얼트립 링크.
- **코스·루트 빌더 (03)**: 4개 권역(시내 핵심 5곳 · 근교 반나절 2곳 · 온천 소도시 2곳 · 기타 근교 2곳) 인기 스팟 11곳을 체크박스로 고르면 추천 동선 순서(1 → 2 → 3…)와 스팟 사이 참고 소요시간·이동 수단을 자동으로 정리합니다. 원클릭 추천 코스 프리셋 3개(시내 핵심 반나절 · 다자이후 반나절 · 유후인·벳푸 당일치기). 구글지도는 대중교통 길찾기를 2곳(경유지 없음)만 지원하기 때문에 모든 링크가 구간별 `https://www.google.com/maps/dir/?api=1&origin=…&destination=…&travelmode=transit` 형식이고, 각 구간에 `대중교통 →` 버튼이 붙습니다. 2곳 선택 시 아래 대표 버튼 `구글지도 대중교통으로 열기 →`가 그 구간을 열고, 3곳 이상이면 `1→2 구간 대중교통 열기 →`가 첫 구간을 열며 나머지 구간은 구간 버튼으로 하나씩 엽니다(안내 문구 노출). `루트 텍스트 복사`(카톡용, 구간별 대중교통 링크 포함), `선택 초기화`. 온천 소도시 카드에서 유후인 1일 버스투어 제휴 링크와 교통패스 비교로 이어집니다. GA4 `route_preset`·`route_open_maps`(`spot_count`, `city`, `scope: single|leg`) 이벤트 포함.
- **섹션 구성**: 01 공항 이동 · 02 교통패스 · 03 코스·루트 · 04 시내 숙소 · 05 유후인.
- **숙소 비교**: 하카타역권·기온역권·텐진역권 대표 호텔 6곳의 위치·체크인/아웃·대욕장·조식·객실 크기·휴관 공지와 마이리얼트립 최저가 링크.
- **유후인 료칸·온천 가이드**: 대욕장 / 전세탕·가족탕 / 객실 노천탕 구분 가이드와 유후인 대표 료칸 5곳(산스이칸·바이엔·호테이야·카이 유후인·카메노이 벳소)의 참고가·송영·온천·식사 정보. 마이리얼트립에서 판매 중인 4곳에는 예약 링크가 붙어 있고, 카메노이 벳소는 2026년 12월 기준 마이리얼트립에서 상품을 찾지 못해 링크 없이 안내만 표시합니다.
- **예산 계산기 CTA**: 히어로·하단·퀵내비에서 `/budget/?city=fukuoka`로 연결합니다.
- **광고·제휴 안내 (공정위 대가성 문구)**: 허브와 후쿠오카 페이지 상단에 확정 문구로 표기합니다 — "이 페이지의 일부 링크는 마이리얼트립 마케팅 파트너 활동의 일환으로, 예약·구매 시 일정액의 수수료를 제공받습니다." 모든 제휴 링크는 `target="_blank" rel="sponsored noopener noreferrer"` 속성을 사용합니다. 후쿠오카 페이지에는 검증된 마이리얼트립 제휴 링크 13개가 들어 있습니다. `/budget/`에는 제휴 링크가 없어 고지를 붙이지 않습니다.
- **SEO·소셜 공유**: 3개 페이지 모두 `canonical`, `meta description`, Open Graph, `twitter:card=summary_large_image`, Naver·Google 사이트 인증 메타, GA4 `G-65NJ4RTDE1` 포함.

순수 HTML/CSS/JS 정적 파일로, 별도 서버 빌드 없이 Cloudflare Workers(정적 자산)와 GitHub Pages에서 서빙됩니다. 타이포그래피는 Pretendard(본문·제목·숫자·가격, tabular-nums), Hahmlet(스탬프·섹션 번호·강조) 웹폰트를 불러오며, 라이트/다크 모드를 지원합니다. 페이지에는 한자·가나가 전혀 쓰이지 않습니다(섹션 표식은 숫자, 낙관은 '트립/노트'·'후쿠오카'·'여행/예산').

## 오프라인 미니앱 (`fukuoka-guide/index.html`)

- `build.py`가 `template.html`(가이드)과 `budget.html`(계산기)의 본문·스크립트를 합쳐 **한 파일**로 만듭니다. 외부 폰트·스크립트·GA4 없음(자체 완결).
- 상단 2탭 전환: **가이드** / **🧮 예산 계산기**. 가이드의 `🧮 후쿠오카 예산 계산하기` 버튼과 계산기의 `← 후쿠오카 가이드로` 버튼은 탭을 전환합니다.
- 앱 안 전용 오픈·수익화 체크리스트(05)는 가이드 탭에 남아 있습니다.

## 빌드·검증

```bash
python3 fukuoka-build/build.py               # 허브 + /fukuoka/ + /budget/ 공개본 + 미니앱본 생성
python3 fukuoka-build/make_hub_og_image.py   # 루트 허브 og-image.png
python3 fukuoka-build/make_og_image.py       # 후쿠오카 og-image.png
python3 fukuoka-build/smoke_test.py          # 한자·가나 0건, 링크·계산기·탭 스모크 테스트
```

수정한 뒤에는 `main`과 `gh-pages` 두 브랜치에 함께 푸시해야 GitHub Pages 미러와 Cloudflare Workers가 같이 갱신됩니다.
