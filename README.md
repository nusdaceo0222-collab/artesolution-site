# 아르테솔루션 홈페이지 (artesolution.kr) — GitHub Pages 1단계 초안

정적 HTML/CSS 사이트입니다. 빌드 과정이 없고, 이 폴더의 내용을 그대로 GitHub 저장소에 올리면 됩니다.
호스팅 비용은 0원(GitHub Pages 무료)입니다.

## 1. 이원화 구조

| 경로 | 대상 | 내용 |
| --- | --- | --- |
| `/` (`index.html`) | 외부 · 비즈니스 | 회사 소개, 저자, 출간 도서, 실습 전자책 3종(공개 예정), 시뮬레이터 쇼케이스, 유튜브 〈천년의 생각〉, 문의 |
| `/lab/` (`lab/index.html`) | 학생 · 수업 전용 | 수업 QR 직결 실습 허브. **상업 요소 0** (유료 상품·가격·판매처·출강·사업자 정보·연락처 없음), `noindex, nofollow` |
| `/lab/simulators/wiper-4bar.html` | 학생 · 외부 모두 | 자동차 와이퍼 4절 링크 시뮬레이터 (설치 없이 브라우저 실행) |

- `robots.txt`에 `Disallow: /lab/`이 들어 있고, `lab/index.html`의 `<head>`에도 `<meta name="robots" content="noindex, nofollow">`가 있습니다.
- 메인 페이지의 시뮬레이터 버튼·미리보기 이미지는 `/lab/simulators/wiper-4bar.html`로 연결됩니다.
- **`lab/` 폴더 안에는 앞으로도 상업 문구(가격, 판매 링크, 유료 상품, 출강 문의, 사업자 정보, 개인 연락처)를 넣지 마세요.**

## 2. 폴더 구성

```
CNAME                     artesolution.kr (GitHub Pages 사용자 도메인)
.nojekyll                 GitHub의 Jekyll 처리를 끄는 빈 파일
robots.txt                /lab/ 검색 노출 차단
sitemap.xml               메인 페이지만 등록
index.html                메인 페이지
styles.css                공통 스타일 (메인 + lab 반응형)
lab/index.html            학생 전용 실습실 허브
lab/simulators/wiper-4bar.html   와이퍼 시뮬레이터 사본
assets/                   공식 로고 SVG, 파비콘·앱 아이콘 PNG, 도서 표지, OG 이미지, 시뮬레이터 미리보기
preview/                  렌더링 검증 스크린샷 (배포에는 올려도 되고 빼도 됩니다)
README.md                 이 문서
```

## 3. GitHub Pages 업로드 순서

1. GitHub에서 새 저장소를 만듭니다. 이름 예: `artesolution-site`, 공개(Public) 설정.
2. 이 폴더 **안의 파일 전체**를 저장소 최상위에 올립니다. (웹 화면이면 `Add file → Upload files`에 폴더째 끌어다 놓기, 또는 아래 git 명령)
   ```bash
   cd artesolution_site_v1
   git init -b main
   git add .
   git commit -m "아르테솔루션 홈페이지 1단계"
   git remote add origin https://github.com/<깃허브아이디>/artesolution-site.git
   git push -u origin main
   ```
3. 저장소 `Settings → Pages`에서 **Source: Deploy from a branch**, **Branch: main / (root)** 를 고르고 저장합니다.
4. 1~2분 뒤 `https://<깃허브아이디>.github.io/artesolution-site/` 로 미리 확인합니다. (이 주소에서는 `/lab/`도 함께 열립니다.)
5. 같은 `Settings → Pages` 화면의 **Custom domain**에 `artesolution.kr`을 입력하고 저장합니다. (`CNAME` 파일이 이미 있으면 자동으로 채워집니다.)
6. DNS 연결이 끝나면 **Enforce HTTPS**를 체크합니다. 인증서 발급까지 몇 분~몇 시간 걸릴 수 있습니다.

## 4. 비아웹 DNS 연결 3줄 요약

1. **A 레코드 4개**: 호스트 `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
2. **CNAME 1개**: 호스트 `www` → `<깃허브아이디>.github.io`
3. 저장소 `Settings → Pages → Custom domain`에 `artesolution.kr` 입력·저장 → 반영 후 **Enforce HTTPS** 체크

> DNS 반영에는 보통 10분~하루가 걸립니다. 기존에 `artesolution.kr`에 다른 A/AAAA/CNAME 레코드가 있으면 지웁니다.

## 5. 1/4 · 2/1 이후에 바꿀 위치 (index.html)

| 바꿀 것 | 위치 | 방법 |
| --- | --- | --- |
| 사업자 전화번호 | 맨 아래 푸터, `footer-tel` 검색 | `TEL: 개통 후 업데이트 예정` → `TEL: 051-000-0000` 처럼 실제 번호로 교체 (`<!-- [수정 위치]` 주석 바로 아래) |
| 도서 1 구매 링크 | `<!-- [링크 교체] 도서 1` 주석 아래 | `<span class="book-action">…구매 링크 업데이트 예정</span>` 전체를 `<a class="btn btn--outline btn--sm" href="구매링크" target="_blank" rel="noopener">구매하기</a>` 로 교체 |
| 도서 2 출간 상태·링크 | `<!-- [링크 교체] 도서 2` 주석 아래 | `<span class="chip">단행본 · 출간 준비 중</span>` → `단행본 · POD 출간`, `meta`의 `193쪽 · 2027년 출간 준비`에 출간일·ISBN 추가, 구매 링크 교체 |
| 전자책 3종 판매 링크 | `<!-- [링크 교체] 전자책 3종` 주석 아래, 각 `.ebook .foot` | `<span>판매 링크 준비 중</span>` → `<a href="크몽·스마트스토어·래티스 주소" target="_blank" rel="noopener">구매하기</a>` (3곳). 공개 시점에 맞춰 `2027년 2월 순차 공개 예정` 문구도 수정 |
| 유튜브 주소 | `@chunyeon_thought` 검색 (2곳) | 채널 주소가 바뀌면 `href`와 표시 문구 교체 |
| 사업자 정보·주소·이메일 | 푸터 `footer-info` | 바뀐 값만 수정 |
| 새 시뮬레이터 추가 | `lab/simulators/`에 HTML 복사 → `lab/index.html` | `.sim-card` 카드를 복사해 제목·설명·링크만 바꿈. `lab/`에는 상업 문구를 넣지 않음 |

## 6. 디자인 기준

- 공식 컬러: 남색 `#13233F`, 초록 `#1BB15A`, 밝은 초록 `#2BD272`
- 로고: `assets/`의 공식 SVG만 사용 (가로조합 최소 너비 140px 유지, 비율·색 변경 금지)
- 본문 글꼴: Pretendard(CDN) → 없으면 Noto Sans KR / 시스템 한글 글꼴로 자동 대체
- 브레이크포인트: 1020px / 900px / 640px, 모바일 가로 스크롤 없음

## 7. 검증 메모 (2027-01-01)

- `lab/index.html`: 상업·사업자·연락처 금지어 검사 0건 (유료 상품·가격·판매처·출강·라이선스·강사·사업자 정보·전화·이메일과 ‘원’ 글자 포함), `noindex, nofollow` 확인
- 배포 파일 전체에서 개인 휴대폰 번호 0건
- 내부 링크(`href`, `src`) 전부 존재 확인, 390px·1440px에서 가로 스크롤 0건
- 미리보기: `preview/main_desktop.png`, `preview/main_mobile.png`, `preview/lab_desktop.png`, `preview/lab_mobile.png`
