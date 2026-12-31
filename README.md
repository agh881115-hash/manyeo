# 마녀눈썹 토탈 뷰티샵 · 공식 브랜드 홈페이지 — 외부 단독 배포본

청라 마녀눈썹 공식 브랜드 홈페이지를 **피클 앱 밖(일반 브라우저)** 에서도 그대로 열리도록 정리한 정적(static) 웹사이트 폴더입니다.
빌드 과정이 없습니다. 이 폴더를 통째로 무료 정적 호스팅에 올리면 바로 인터넷 주소(`https://…`)의 홈페이지가 됩니다.

원본(피클 미니앱): `mini-apps/manyeo-brand-home/index.html` — 미니앱 ID `45cd11c9-f8d4-4ee1-9c0e-21447f299b2f`
보기 전용 링크: `https://pickle.com/m/GT1CFQ2zbXJJh8IGGJkHfQ`

## 1. 폴더 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 홈페이지 전체 (CSS·JS·구조화 데이터 내장, 단일 파일, 약 119KB) |
| `images/` | 로고·책 이미지 3장 + 시술 사진 48장 (속눈썹 18 · 네일 15 · 패디 15, 전부 상대경로 `images/…` 로 연결) |
| `404.html` | 없는 주소로 들어왔을 때 첫 화면으로 돌려보내는 안내 페이지 |
| `robots.txt` | 검색 로봇 허용 |
| `.nojekyll` | GitHub Pages 에서 파일을 그대로 올리기 위한 빈 표시 파일 |

- 링크는 `https://`, `tel:`, `#앵커` 만 사용합니다. `pickle://`·미니앱 전용 요소는 들어 있지 않습니다.
- 외부에서 불러오는 것은 글꼴 2종뿐입니다: Google Fonts(`Hahmlet`, `Bodoni Moda`) — 제목·라틴 서체.
  피클 앱은 글꼴을 앱이 직접 공급하지만 일반 브라우저에는 없어서, 디자인 원본 서체를 공개 CDN에서 불러옵니다.
  본문 Pretendard 는 문서 전체가 부르면 400KB·30통이 넘게 받아야 해서 뺐고, 기기 기본 한글 고딕
  (Apple SD Gothic Neo · Noto Sans KR 등)으로 대체됩니다. Pretendard 도 쓰고 싶으면 `index.html` 의
  설정 블록에 주석으로 남겨 둔 한 줄을 되살리면 됩니다.
  네트워크가 막혀도 Georgia·시스템 고딕으로 자동 대체되어 읽는 데는 문제가 없습니다.
  (측정: 첫 방문에 Hahmlet 17조각·Bodoni 2조각, 합 780KB 정도를 `display=swap` 로 받고 브라우저에 캐시됩니다.
  더 가벼운 페이지가 필요하면 이 두 `link` 줄을 지우면 됩니다. 제목은 기기 기본 명조체로 예쁘게 대체됩니다.)

## 2. 배포 방법 — 아래 셋 중 하나만 (모두 무료)

### A. Netlify Drop (가장 빠름 — 끌어다 놓으면 끝)
1. https://app.netlify.com/drop 열기 (사이트를 계속 관리하려면 무료 계정으로 로그인)
2. 이 폴더(`manyeo-standalone-site`)를 통째로 끌어다 놓기
3. `https://<무작위이름>.netlify.app` 주소가 바로 생김 → Site configuration → Change site name 으로 이름 정리
4. 나중에 고칠 때: 같은 사이트의 **Deploys → Drag and drop** 에 폴더를 다시 올리면 새 버전으로 교체됨

### B. Cloudflare Pages (CDN 빠름 · 한국 응답 좋음)
1. https://dash.cloudflare.com → 왼쪽 **Workers & Pages** → **Create** → **Pages** → **Upload assets** (Direct Upload)
2. 프로젝트 이름 입력(예: `manyeo-home`) → 이 폴더를 끌어다 놓기 → **Deploy site**
3. `https://manyeo-home.pages.dev` 주소가 생김
4. 다시 올릴 때: 프로젝트 → **Create new deployment** → 같은 폴더 업로드

### C. GitHub Pages
1. GitHub에 새 저장소(repository) 만들기 — Public(무료 계정 기준)
2. **Add file → Upload files** 로 이 폴더 안의 파일·`images` 폴더를 모두 올리고 Commit
   (또는 `git clone` 후 이 폴더 내용을 복사 → `git push`)
3. 저장소 **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main` / `/ (root)` → Save
4. 1~2분 뒤 `https://<계정>.github.io/<저장소이름>/` 주소로 열림

## 3. 배포 후 꼭 해 둘 것

- **og:image / og:url 을 절대 주소로**: `index.html` 위쪽 `외부 정적 호스팅 단독 배포본 전용 설정` 블록에서
  `<meta property="og:image" content="images/logo.jpg">` 를
  `<meta property="og:image" content="https://<배포주소>/images/logo.jpg">` 처럼 바꿔 주세요.
  (카카오톡·인스타그램 등에 링크를 붙였을 때 미리보기 그림이 뜨는 데 필요합니다.)
  같은 블록에 `<meta property="og:url" content="https://<배포주소>/">` 도 한 줄 추가하면 좋습니다.
- **주소 확인**: 휴대폰 브라우저에서 `https://<배포주소>/` 를 열어
  상단 8개 탭이 잘리지 않는지, 하단 `전화 예약`·`네이버 예약` 이 동작하는지 봅니다.
- **커스텀 도메인**(나중에 `.com` 을 살 때): 각 호스팅의 Custom domain 메뉴에서 도메인을 연결하고,
  도메인 업체 DNS에 호스팅이 안내하는 레코드를 넣습니다.

## 4. 원본을 고칠 때 (피클 미니앱과 같이 유지하기)

원본은 `mini-apps/manyeo-brand-home/index.html` 하나이고, 이 폴더는 그 복사본 + 아래 3가지 차이만 있습니다.

1. `<html lang="ko" data-wide>` → `<html lang="ko">` (피클 전용 표시 제거)
2. `<style>` 앞에 **외부 정적 호스팅 단독 배포본 전용 설정** 블록 추가 (아이콘·robots·og:image·웹글꼴)
3. 이 README·`robots.txt`·`.nojekyll`·`404.html` 추가

그래서 원본을 수정해 `mini-app update` 한 뒤에는, 원본 `index.html` 을 이 폴더에 다시 복사하고
위 1·2번을 다시 넣어 주면 됩니다. 이미 배포한 곳에는 그 폴더를 다시 업로드(재배포)합니다.

### 로컬 미리보기
```bash
cd work/manyeo-standalone-site
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000/  (휴대폰 폭 360~390px 로 보기)
```
