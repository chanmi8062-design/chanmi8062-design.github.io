# 셀라윤뷰티 네이버 검색 노출용 반응형 홈페이지

외부 월 관리비 없이 무료 호스팅(Netlify Drop / Cloudflare Pages / GitHub Pages)에 올리고 **네이버 서치어드바이저**에 등록할 수 있게 만든 실제 웹사이트 패키지입니다.

## 포함된 파일
- `index.html` : 반응형 원페이지 공식 홈페이지 (SEO 메타태그 + 네이버 검색·AI 브리핑용 `BeautySalon` / `FAQPage` JSON-LD 구조화 데이터 포함)
- `images/` : 승인된 매장·포트폴리오 사진 9장
- `robots.txt` : 네이버 검색로봇(`Yeti`) 포함 전체 수집 허용
- `sitemap.xml` : 네이버 서치어드바이저 제출용 사이트맵

## 무료로 인터넷에 올리기 (가장 쉬운 방법: Netlify Drop)
1. https://app.netlify.com/drop 접속 (무료 회원가입)
2. `sellayun-seo-site` 폴더 전체를 화면에 드래그 앤 드롭
3. 몇 초 뒤 발급되는 `https://xxxx.netlify.app` 주소가 실제 홈페이지 주소가 됩니다. (원하면 무료 이름 변경 가능)

## 네이버 서치어드바이저 등록 (검색 노출 시작)
1. https://searchadvisor.naver.com 접속 → 네이버 로그인 → **웹마스터 도구**
2. 발급받은 홈페이지 주소(`https://...`) 등록
3. **HTML 태그** 소유확인 코드를 복사해서 `index.html` 상단 `naver-site-verification` 주석을 풀고 붙여넣기 (피클에 코드만 보내 주시면 바로 반영해 드릴게요!)
4. `robots.txt`·`sitemap.xml`의 `YOUR-DOMAIN-HERE`를 실제 주소로 바꾼 뒤 다시 올리고, 서치어드바이저에서 **사이트맵 제출(`sitemap.xml`)** + **웹 페이지 수집 요청** 클릭
