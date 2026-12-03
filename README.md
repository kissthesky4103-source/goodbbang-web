# 굿빵 공식 웹사이트

전북 동네 빵집 케이크 예약 플랫폼 **굿빵**의 원페이지 소개 사이트입니다.
회원가입·로그인·개인정보 입력 폼이 없고, 예약과 주문은 기존 굿빵 앱으로 연결됩니다.

- 만든 날짜: 2026-12-02 (기업형 실사 리뉴얼)
- 기준 화면: 데스크톱 1920px / 모바일 390px, 768px (320~1920px 전 구간 확인)
- 전체 화면 캡처: `../downloads/goodbbang_github_live.png`

## 구성

| 순서 | 섹션 | 내용 |
| --- | --- | --- |
| 1 | 히어로 | 슬로건, '굿빵 앱 바로 열기' 주 버튼, 케이크 실사 사진 3장, 지역·메뉴·수령 정보 |
| 2 | 추천 베이커리 | 굿빵 앱에 등록된 전주·군산·정읍 빵집 14곳 롤링 카드 (3.5초 자동 전환, 좌우 버튼, 1 / N 카운터) |
| 3 | 왜 굿빵인가 | 매장 탐색 / 실제 메뉴와 가격 / 픽업 예약 3가지 |
| 4 | 소개 영상 | 홍보영상 v2 (30초, 자막본) + 포스터 이미지 |
| 5 | 이용 방법 | 홍윤 베이커리 앱 캡처 4장 + 01~04 숫자 스텝 |
| 6 | 입점 · 제휴 | 사장님 입점 문의(전화·문자·이메일) + 입점 절차 3단계, 매장 빵 실사 사진 |
| 7 | 푸터 | 브랜드 정보, 개인정보 수집 없음 안내 |

### 꼭 지켜야 하는 안내 문구

- **픽업 최소 2일 전 예약** — 히어로 안내줄, 특징 3번째 카드, 이용 방법 4단계, 하단 안내, 푸터에 표기
- **결제는 매장에서 픽업할 때** (온라인 결제 아님) — 같은 위치에 표기

## 폴더 구조

```
goodbbang-website/
├─ index.html                  ← 페이지 본문 (문구 수정은 여기서 / 맨 아래 <script>는 모바일 메뉴·영상 버튼)
├─ README.md
└─ assets/
   ├─ css/style.css            ← 색·여백·글자 크기 (맨 위 :root 값)
   ├─ fonts/PretendardVariable.woff2   ← 한글 폰트(자체 포함)
   ├─ video/goodbbang-promo-30s.mp4    ← 홍보영상 v2
   └─ img/
      ├─ cake-hero-main.jpg/.webp  ← 히어로 메인 (복숭아 생크림 케이크, 1200×1500)
      ├─ cake-hero-01.jpg/.webp    ← 히어로 우측 위 (망고 케이크, 1000×1000)
      ├─ cake-hero-02.jpg/.webp    ← 히어로 우측 아래 (귤 케이크, 1000×1000)
      ├─ store-bread.jpg/.webp     ← 입점 섹션 (매장 소금빵 바구니, 1000×750)
      ├─ rolling/              ← 추천 베이커리 카드 사진 14곳 (1200×900, webp+jpg)
      │   ├─ myeongjindang·cheonsa·hanibi·tiffany·songhyeonok·itsbread
      │   ├─ mozart·jeongcheol·wonbaekdang·jungwoohyun·kimjingon
      │   └─ hongyun·baguette·amiance
      ├─ app-01~04.jpg         ← 홍윤 베이커리 앱 캡처 4장
      ├─ video-poster.jpg      ← 영상 대표 이미지
      ├─ og-image.jpg          ← 카톡·SNS 공유 미리보기 (1200×630, 귤 케이크 사진)
      ├─ goodbbang-logo.png    ← 헤더·푸터 굿빵 마스코트 로고 (투명 배경, 원본 93×93)
      └─ favicon.png(64) · favicon-32.png · favicon-180.png   ← 탭 아이콘(마스코트, 크림 배경 둥근 사각)
```

## 사진 출처

모두 대표님 구글 드라이브(`kissthesky4103@gmail.com`)의 `케이크 폴더`, `빵 폴더`에 있던 실제 매장 케이크·빵 사진입니다.
전주·군산 매장(홍윤 베이커리, 잇츠 브레드, 리 베이커리) 제품이며, 상호가 드러나는 사진(브랜드 라벨·가격표·진열장 명판)은 사용하지 않았습니다.
웹용으로 4:5·1:1·4:3 비율로 잘라 1000~1200px로 줄이고, JPEG(quality 88)와 WebP(quality 82) 두 가지로 저장했습니다.

추천 베이커리 카드 사진(`assets/img/rolling/`)은 굿빵 앱에 등록된 각 매장의 케이크 사진 원본을 4:3(1200×900)으로 잘라 JPEG(quality 86)·WebP(quality 82)로 저장한 것입니다. 정철브레드 카드만 앱 원본이 작아(600px) 확대해 쓰고 있습니다.

## 올리는 방법 (가비아 호스팅 · goodbread.ai.kr)

1. `goodbbang-website` 폴더 **안의 내용물**(index.html, assets 폴더)을 호스팅의 웹 루트(보통 `www` 또는 `public_html`)에 그대로 업로드합니다.
2. `index.html`이 `https://내도메인/index.html` 또는 `https://내도메인/` 으로 열리면 완료입니다.
3. 상대경로로만 연결되어 있어 폴더를 통째로 옮겨도 그대로 동작합니다.

### 도메인 연결 후 바꿀 곳 (index.html 위쪽 `<head>`)

- `link rel="canonical"` → 실제 주소 (예: `https://goodbread.ai.kr/`)
- `og:image`, `og:url` → 실제 주소 (공유 미리보기는 절대 주소만 인식합니다)

## 자주 고칠 곳

- **연락처**: index.html에서 `연락처: 실제 사용할 번호·메일로` 주석 아래 `tel:`, `sms:`, `mailto:` 세 곳
  (현재는 `010-2653-4103`, `kissthesky4103@gmail.com`으로 넣어 두었습니다. 게시 전 꼭 확인해 주세요.)
- **굿빵 앱 주소**: `https://goodbbang.glide.page/dl/97848f` — 검색해서 나오는 4곳 모두 바꾸면 됩니다.
- **영상 교체**: `assets/video/goodbbang-promo-30s.mp4` 파일을 같은 이름으로 바꾸고, `assets/img/video-poster.jpg`도 새 대표 이미지로 바꿔 주세요.
- **사진 교체**: `cake-hero-main`, `cake-hero-01`, `cake-hero-02`, `store-bread` 네 이름으로 jpg와 webp를 함께 바꿔 주세요. (`<picture>`가 webp를 먼저 읽습니다.)
- **색 바꾸기**: `assets/css/style.css` 맨 위 `:root`의 `--brown`, `--copper`, `--cream` 값만 바꿔도 전체 톤이 바뀝니다.

## 지금 공개된 주소 (GitHub Pages)

- **https://kissthesky4103-source.github.io/goodbbang-web/**
- 저장소: `kissthesky4103-source/goodbbang-web` (Public) / 게시 위치: **`gh-pages` 브랜치** (`/` 루트, HTTPS 적용)
- 이유: Pickle의 GitHub 연동 권한으로는 저장소 Settings의 Pages 설정을 바꿀 수 없어, `gh-pages` 브랜치를 올렸을 때 자동으로 게시가 켜졌습니다.
- **수정할 때**: `main` 브랜치에 커밋한 뒤 `git push origin main` 과 `git push origin main:gh-pages` 를 **둘 다** 실행합니다.
- 저장소 Settings → Pages에서 Source를 `main` / `/ (root)` 로 바꾸면, 그때부터는 `main`만 올리면 되고 `gh-pages` 브랜치는 지워도 됩니다.

## 확인한 것 (2026-12-02 리뉴얼)

- 1920px·768px·390px에서 가로 스크롤 없음, 레이아웃 깨짐 없음
- 이미지 8장 모두 로드(깨진 이미지 0), 영상 재생 확인
- 외부 링크(굿빵 앱)는 모두 새 창(`target="_blank" rel="noopener noreferrer"`)으로 열림
- 모바일 메뉴 열림/닫힘, 영상 재생 버튼 동작 확인
- 폼·회원가입·개인정보 수집 요소 없음
- 캐릭터·이모지 이미지(`char-*.jpg`, `brand-card.jpg`)는 모두 삭제하고 사진으로 교체

> 참고: `index.html`을 더블클릭해 열면(파일 직접 열기) 브라우저 보안 규칙 때문에 Pretendard 폰트만 적용되지 않고 기본 한글 폰트로 보입니다. 이미지·영상은 정상입니다. 웹서버에 올리면 폰트까지 그대로 나옵니다.
