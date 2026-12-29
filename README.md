# 초이블러 여행 노트 (choiveler-travel-site)

네이버 블로그 **초이블러(choiveler)** 의 공개 여행 글을 구글 검색에 맞게 다시 정리해 올리는 정적 여행 블로그입니다.
서버비 0원을 위해 **GitHub Pages**(`main` 브랜치 루트)로 배포합니다.

- 라이브 주소: https://oeoeoe3576-byte.github.io/choiveler-travel/
- 저장소: https://github.com/oeoeoe3576-byte/choiveler-travel
- 기준 URL(코드에 하드코딩된 주소): `https://oeoeoe3576-byte.github.io/choiveler-travel/`

## 1. 폴더 구조

```
choiveler-travel-site/
├── index.html                 # 홈 (카테고리 필터, Featured, 카드 그리드)
├── about.html                 # 사이트 소개
├── privacy.html               # 개인정보처리방침
├── style.css                  # 공통 스타일 (모바일 퍼스트)
├── posts/                     # 재가공 글 (현재 5편)
│   ├── barcelona-gaudi-tour.html
│   ├── barcelona-hotel-dante.html
│   ├── porto-vincci-ponte-de-ferro.html
│   ├── fukuoka-december-weather.html
│   └── europe-travel-checklist.html
├── assets/
│   ├── favicon.svg            # 사이트 아이콘 (브랜드 마크)
│   └── img/                   # 글·카드용 사진 (원본 블로그 사진을 리사이즈해 저장)
├── robots.txt
├── sitemap.xml
├── ads.txt                    # 주석만 있음 (AdSense 승인 후 실제 pub ID 기입)
├── .nojekyll                  # GitHub Pages에서 Jekyll 처리 생략
└── README.md
```

## 2. 로컬에서 미리보기

```bash
cd deliverables/choiveler-travel-site
python3 -m http.server 8099
# 브라우저에서 http://localhost:8099/ 열기
```

## 3. 현재 글 목록과 원본 매핑

| 사이트 글 (slug) | 카테고리 | 사이트 제목 | 원본 네이버 글 | 원본 발행 |
|---|---|---|---|---|
| `posts/barcelona-gaudi-tour.html` | 해외여행 (`abroad`) | 바르셀로나 가우디투어 팔로우미 반일투어 후기｜코스·포함 사항·입장료 | https://blog.naver.com/choiveler/224470953676 | 2026-11-20 |
| `posts/barcelona-hotel-dante.html` | 숙소·호텔 (`stay`) | 바르셀로나 호텔 단테 3박 후기｜에이샴플라 위치·객실·편의시설 | https://blog.naver.com/choiveler/224470534764 | 2026-11-10 |
| `posts/porto-vincci-ponte-de-ferro.html` | 숙소·호텔 (`stay`) | 포르투 빈치 폰테 데 페로 후기｜동루이스 다리뷰 객실·조식·위치 | https://blog.naver.com/choiveler/224396657955 (보조: 224344215663의 ‘4성급’ 표기) | 2026-09-03 |
| `posts/fukuoka-december-weather.html` | 여행 팁 (`tip`) | 후쿠오카 12월 날씨와 옷차림｜1월·2월 기온 비교·겨울 준비물 | https://blog.naver.com/choiveler/224458405716 | 2026-10-30 |
| `posts/europe-travel-checklist.html` | 여행 팁 (`tip`) | 유럽 여행 준비물 체크리스트｜서류·전자기기·상비약·꿀템 정리 | https://blog.naver.com/choiveler/224338001408 | 2026-07-07 |

카테고리 키(필터·배지에 사용): `abroad` = 해외여행 / `stay` = 숙소·호텔 / `tip` = 여행 팁

## 4. 새 글 추가 방법 (수동 / 추후 자동화용)

1. `posts/` 에 있는 글 하나를 복사해 `posts/<영문-슬러그>.html` 로 저장합니다.
2. 아래 5가지를 새 내용으로 바꿉니다.
   - `<title>`, `<meta name="description">`, `<link rel="canonical">`
   - `og:title`, `og:description`, `og:url`, `og:image` (절대 URL)
   - JSON-LD `Article` 의 `headline`, `description`, `image`, `datePublished`, `dateModified`, `mainEntityOfPage.@id`
   - `.post-header` 안의 배지(`badge cat-abroad|cat-stay|cat-tip`), `<h1>`, 리드 문단, `.post-meta` 날짜
   - 본문(요약 카드 → 목차 → 본문 → 장단점 → 체크리스트 → 제휴 CTA → 작성자 박스 → 이전/다음 글)
3. `index.html` 의 `#cardGrid` 에 카드 한 장을 추가하고 `<article class="post-card" data-category="...">` 에 카테고리 키를 넣습니다. 필터 탭의 개수(`전체/해외여행/숙소·호텔/여행 팁` 옆 숫자)도 함께 고칩니다.
4. `sitemap.xml` 에 `<url>` 한 개를 추가합니다.
5. 이전 글의 `.post-nav`, 다음 글의 `.post-nav` 링크를 이어 줍니다.
6. 이미지는 `assets/img/<슬러그>-cover.jpg`(카드·히어로용, 가로 16:10 권장)와 본문용 `<슬러그>-1.jpg`… 로 저장하고, `<img>` 에 `width`/`height` 를 적습니다.
7. 로컬 서버로 열어 데스크톱(1280px)·모바일(390px)에서 깨짐이 없는지 확인한 뒤 커밋·푸시합니다.

### 글쓰기·저작권 규칙 (꼭 지킬 것)

- 원본 네이버 글을 **문장 그대로 복붙하지 않습니다.** 사실은 유지하되 요약 카드·표·체크리스트 구조로 새로 씁니다.
- **개인정보 금지**: 실명, 전화번호, 나이, 이메일, 주소, 계정 이메일 등을 사이트에 쓰지 않습니다. 공개 채널명 `초이블러 (choiveler)` 와 공개 SNS 링크만 사용합니다.
- 없는 경험·가격·평점을 지어내지 않습니다. 확인하지 못한 자리는 `[링크 연결 예정]` 같은 안내로 둡니다.
- 제휴 링크가 들어간 글은 **본문 상단 `.disclosure`** 와 **하단 `.cta-box`** 에 제휴 문구를 반드시 표시합니다(공정위 표시 기준).
- 제휴 링크 `<a>` 에는 `rel="sponsored nofollow noopener"` 와 `target="_blank"` 를 붙입니다.
- 사진은 운영자 본인 공개 글에서 내려받은 것만 사용합니다. 저작권 불명 외부 이미지·핫링크 금지.

## 5. 제휴 링크 현황

### 5-1. 실제로 연결된 링크 (모두 운영자 공개 글·공개 링크페이지에서 확인한 것)

| 위치 | 버튼/문구 | 연결 URL | 도착지 (확인) |
|---|---|---|---|
| 가우디투어 글 | 팔로우미 가우디투어 반일투어 날짜 확인하기 | `https://3ha.in/r/883909?event_type=link` | Klook 어필리에이트(affiliate.klook.com) → 가우디투어 상품 |
| 호텔 단테 글 | 여기어때에서 호텔 단테 가격 확인하기 | `https://3ha.in/r/882259` | 여기어때 앱 링크(yeogi.onelink.me) |
| 빈치 폰테 데 페로 글 | 마이리얼트립에서 빈치 폰테 데 페로 보기 | `https://myrealt.rip/kk5Af6` | 마이리얼트립 상품 6183892 |
| 유럽 준비물 글 | 브랜든 여행 압축 파우치 세트 보기 | `https://naver.me/FyAUqjVx` | 네이버 브랜드커넥트 상품 10088686269 |
| 유럽 준비물 글 | 유럽 여행 eSIM 로밍도깨비 보기 | `https://naver.me/5FDhtYMD` | 네이버 브랜드커넥트 상품 7473146098 (인포크링크 공개 링크에서 확인) |
| 후쿠오카 글 | [유후인·벳부·다자이후] 후쿠오카 일일 버스투어 보기 | `https://brandconnect.naver.com/affiliates/1011654670212512?channelProductNo=2428674755&ac=b_ed` | 네이버 브랜드커넥트 버스투어 |
| 후쿠오카 글 | 유후인 료칸 유후모미지 1박 2일 보기 | `https://brandconnect.naver.com/affiliates/1011654933056960?channelProductNo=13636195664&ac=b_ed` | 네이버 브랜드커넥트 료칸 |

### 5-2. 추후 연결이 필요한 자리 (현재 글에는 없음 / 새 글에서 활용)

- **그라나다 숙소** — 인포크링크(https://link.inpock.co.kr/choiveler)에 공개된 링크 2개
  - 쿠팡: `https://link.coupang.com/a/g0Du7YrtPo` (쿠팡트래블 그라나다 숙소 상품, lptag=AF6127038)
  - 마이리얼트립: `https://myrealt.rip/q63W75` (마이리얼트립 상품 1131502)
  - → 그라나다 숙소 글을 새로 올릴 때 연결 예정.
- **마요르카 캡베르멜 그랜드 호텔** — `https://myrealt.rip/oEoN00` (원본 글 224406468873에 있던 마이리얼트립 링크, 아직 사이트 글 없음)
- **포르투 숙소 3곳 비교(트립닷컴)** — `https://www.linkaffly.com/r/NYnnJiSkO_s.6b3361228339` (원본 글 224344215663)
- **브랜든 월렛백** — `https://naver.me/xsZ8kjgQ` (인포크링크 공개 링크, 어울리는 글 생기면 연결)
- **포르투 교통카드 안단테 글** — 제휴 링크 없음. 호텔/투어 링크는 문맥이 달라 넣지 않았고, 필요하면 `[링크 연결 예정]` 슬롯으로 둠.
- 그밖에 운영자가 보유한 어필리에이트(아고다 파트너스, 쿠팡 파트너스, 마이리얼트립, 여기어때 세시간전 등)는 발급되는 대로 각 글 CTA 에 추가.

### 5-3. 링크를 새로 넣을 때

`<a class="btn" href="실제URL" target="_blank" rel="sponsored nofollow noopener">버튼 문구 →</a>` 형태로 `.cta-list` 안에 추가하고, 바로 위 `.cta-note` 의 제휴 문구는 그대로 둡니다. 확인하지 않은 URL 은 절대 만들지 말고 `[링크 연결 예정]` 안내로 둡니다.

## 6. GitHub Pages 배포

```bash
cd deliverables/choiveler-travel-site
git init -b main               # (이미 저장소가 있으면 생략)
git remote add origin https://github.com/oeoeoe3576-byte/choiveler-travel.git
git add -A
git commit -m "초이블러 여행 노트 v1: 여행 글 5편, 소개·개인정보처리방침, sitemap"
git push -u origin main
```

Pages 활성화(이미 활성화되어 있으면 생략):

```bash
gh api -X POST repos/oeoeoe3576-byte/choiveler-travel/pages \
  -f "source[branch]=main" -f "source[path]=/"
# 확인
gh api repos/oeoeoe3576-byte/choiveler-travel/pages --jq '.html_url, .status'
```

배포 후 `https://oeoeoe3576-byte.github.io/choiveler-travel/` 이 HTTP 200 으로 열리는지 확인합니다.

## 7. 도메인 연결 순서 (나중에)

1. 도메인 구입(예: `choiveler.travel`, `choiveler-trip.com` 등) 후 DNS 관리 페이지로 이동.
2. GitHub Pages 설정(`Settings → Pages → Custom domain`)에 도메인 입력 → GitHub가 안내하는 A 레코드(185.199.108.153 ~ 111.153)와 `www` CNAME(`oeoeoe3576-byte.github.io`) 등록, `Enforce HTTPS` 체크.
3. 저장소 루트에 `CNAME` 파일이 자동 생성되면, 사이트 HTML·sitemap·canonical·og:image 의 `oeoeoe3576-byte.github.io/choiveler-travel` 주소를 새 도메인으로 일괄 치환합니다(`grep -rl` 후 수정).
4. 도메인이 붙기 전까지는 GitHub Pages 기본 주소를 canonical 로 유지합니다.

## 8. Google AdSense 신청 순서

1. **글 15~20편 누적** (현재 5편). 검색 의도가 뚜렷한 글부터 순서대로 채웁니다. (후보: 아래 9번)
2. Google Search Console 에 사이트 등록 → `sitemap.xml` 제출 → 색인 요청.
3. 도메인을 연결했다면 커스텀 도메인으로 신청하는 편이 이후 관리에 편합니다.
4. AdSense 계정에서 사이트 추가 → 소유 확인 코드를 `<head>` 에 넣거나 `ads.txt` 로 확인.
5. 승인 받은 뒤 `ads.txt` 의 주석을 지우고 `google.com, pub-실제ID, DIRECT, f08c47fec0942fa0` 한 줄을 추가합니다.
6. 광고 단위는 본문 상단 1개 + 본문 중간 1개 + 하단 1개 정도로 시작해 체류 시간·정책 위반 여부를 보며 조정합니다.

> 현재 `ads.txt` 는 주석만 있습니다. 가짜 게시자 ID 를 넣지 마세요.

## 9. 다음에 올릴 만한 원본 글 후보 (RSS `choiveler.xml` 실측 기준)

| 원본 제목 | 원본 URL | 카테고리 | 메모 |
|---|---|---|---|
| 포르투 숙소 후회없는 신혼여행 호텔 3곳 추천 | https://blog.naver.com/choiveler/224344215663 | 숙소·호텔 | 트립닷컴 제휴 링크 있음. 빈치 글과 중복되지 않게 ‘3곳 비교’로 |
| 마요르카 숙소 추천 캡베르멜 그랜드 호텔 신혼여행 후기 | https://blog.naver.com/choiveler/224406468873 | 숙소·호텔 | 마이리얼트립 링크 있음 |
| 포르투갈 포르투 교통편 총정리, 교통카드 안단테 | https://blog.naver.com/choiveler/224352183916 | 여행 팁 | 요금 표는 원문 기준 시점 명시 필요 |
| 마요르카 렌트카 레코드고 후기, 공항 픽업부터 반납까지 | https://blog.naver.com/choiveler/224467247432 | 해외여행 | |
| 마요르카 렌트카 주의사항, 벌금 고지서 받았을 때 납부 방법 | https://blog.naver.com/choiveler/224407787904 | 여행 팁 | |
| 마요르카 벌금주의!! 팔마 렌트카 ACIRE 진입금지 구역 총정리 | https://blog.naver.com/choiveler/224396627591 | 여행 팁 | |
| 유럽여행 할인 앱 더포크(The Fork) 바르셀로나 식당 50% 예약 방법 | https://blog.naver.com/choiveler/224470835036 | 여행 팁 | |
| 타베로그 사용법 일본 맛집 찾는 법 | https://blog.naver.com/choiveler/224470886659 | 여행 팁 | |
| 바르셀로나 코인세탁 SPLASH 빨래방 이용 방법 | https://blog.naver.com/choiveler/224470904841 | 여행 팁 | |
| 포르투 사진 스팟 7곳, 포르투 스냅사진 추천 | https://blog.naver.com/choiveler/224386842420 | 해외여행 | |
| 포르투 나타 맛집 4곳 추천 | https://blog.naver.com/choiveler/224383447117 | 해외여행 | |
| 스페인 마요르카 마트 추천 (뮐러·마르카도나·SUMA) | https://blog.naver.com/choiveler/224396596683 | 여행 팁 | |
| 바르셀로나 99치즈케이크 포장 후기 | https://blog.naver.com/choiveler/224470921814 | 해외여행 | |
| 바르셀로나 브런치 맛집 빌리 브런치 | https://blog.naver.com/choiveler/224470871249 | 해외여행 | |
| 아고다 파트너스 어필리에이트 가입 방법 | https://blog.naver.com/choiveler/224406446919 | 여행 팁 | |

## 10. 자동화 가능성 메모

- 원본 소스는 공개 RSS `https://rss.blog.naver.com/choiveler.xml`(+ 각 글의 모바일 페이지 `https://m.blog.naver.com/choiveler/<logNo>`)라 로그인 없이 수집할 수 있습니다.
- 다만 RSS 는 요약만 주고 본문·사진은 모바일 페이지 HTML에서 뽑아야 하며, 재가공(문장 새로 쓰기·표 만들기·제휴 링크 매칭·제목 짓기)은 사람/AI 검수가 필요합니다. **완전 무인 발행은 위험**(중복 콘텐츠·사실 오류·제휴 문구 누락)하므로, “초안 생성 → 검수 → 커밋·푸시” 반자동 루틴을 권합니다.
- 주 1편 페이스로 15~20편까지 채운 뒤 AdSense 를 신청하는 일정을 추천합니다.
