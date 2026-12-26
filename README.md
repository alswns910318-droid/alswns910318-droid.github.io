# 대한바스&타일 홈페이지

대구·경북 욕실·타일·수도배관·집수리 시공 업체 **대한바스&타일**(대한 집수리 연구소)의 공식 홈페이지입니다.
GitHub Pages로 무료 배포되며, 주소는 **https://alswns910318-droid.github.io/** 입니다.

## 구성

| 경로 | 내용 |
| --- | --- |
| `index.html` | 메인 페이지 (시공 분야, 시공 사례, 누수 탐지 가이드, 진행 방식, 출장 지역, FAQ, 상담) |
| `posts/*.html` | 시공 사례 6편 + 누수 탐지·일배책 가이드 3편 |
| `assets/css/style.css` | 전체 스타일 (모바일·PC 반응형) |
| `assets/img/` | 시공 사진과 OG 이미지 |
| `sitemap.xml`, `rss.xml`, `robots.txt` | 검색엔진 제출용 |
| `404.html` | 없는 페이지 안내 |

## 수정 방법

`index.html`과 `posts/` 파일을 직접 고쳐도 되고, 같은 내용을 `work/sitebuild/build.py`(생성기)에서 고쳐 다시 만들 수도 있습니다.
문의 전화번호·사업자 정보는 모든 페이지 하단에 들어가 있으니 바꿀 때는 전체 페이지에서 함께 바꿔 주세요.

수정 후 배포:

```bash
cd site-daehanbath
git add -A
git commit -m "내용 수정"
git push origin main
```

푸시하면 1~2분 안에 https://alswns910318-droid.github.io/ 에 반영됩니다.

## 사업자 정보

- 상호: 대한바스&타일
- 사업자등록번호: 446-07-01975
- 사업장 주소: 대구광역시 북구 관음중앙로11길 16, 101호(관음동)
- 연락처: 010-4052-3331
- 업태·종목: 건설업(인테리어) · 서비스업(배관청소, 필터 설치)
- 개업일: 2021년 5월 31일
- 네이버 블로그: https://blog.naver.com/fghj910318
