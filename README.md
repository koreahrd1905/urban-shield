# URBAN SHIELD — GitHub Pages 설치형 앱(PWA) 배포 안내

## 폴더 구성
```
urban-shield/
├─ index.html             게임 본체 (3D 엔진 내장)
├─ manifest.webmanifest   앱 이름·아이콘·전체화면·가로모드 설정
├─ sw.js                  오프라인 실행용 캐시 (서비스 워커)
├─ icons/                 앱 아이콘 (192, 512, 마스커블, 애플용)
└─ README.md              이 문서
```

## 1. GitHub에 올리기 (PC 브라우저 권장)
1. https://github.com 에 로그인하거나 가입한다.
2. 오른쪽 위 **＋ → New repository**를 누른다.
   - Repository name: `urban-shield`
   - **Public** 선택 (무료 계정은 공개 저장소에서만 Pages를 쓸 수 있음)
   - **Create repository**
3. 생성된 화면의 **uploading an existing file** 링크를 누른다.
4. ZIP을 푼 `urban-shield` 폴더 **안의 내용물 전체**(index.html, manifest.webmanifest, sw.js, icons 폴더, README.md)를 업로드 영역에 끌어다 놓는다.
   - 폴더 자체가 아니라 **폴더 안의 파일들**을 올려야 한다. 그래야 index.html이 저장소 맨 위에 놓인다.
5. 아래 **Commit changes**를 누른다.

## 2. GitHub Pages 켜기
1. 저장소 상단 **Settings → 왼쪽 메뉴 Pages**로 들어간다.
2. Build and deployment
   - Source: **Deploy from a branch**
   - Branch: **main** / 폴더 **/(root)** → **Save**
3. 1~3분 뒤 같은 화면 위쪽에 주소가 표시된다.
   - `https://<깃허브아이디>.github.io/urban-shield/`

## 3. 갤럭시 Z 폴드8에 앱으로 설치
- **Chrome**: 위 주소 접속 → 게임 메뉴의 **앱 설치** 버튼 또는 ⋮ → **앱 설치** → 설치
- **삼성 인터넷**: 주소창 옆 **설치(↓) 아이콘** 또는 ≡ → **현재 페이지 추가 → 앱**
- 설치 후에는 앱 서랍과 홈 화면에 아이콘이 생기고, 주소창 없는 전체화면과 가로 모드로 실행된다.
- 한 번 실행한 뒤에는 인터넷 없이도 실행된다.

## 4. 게임을 수정했을 때 (업데이트)
1. 바뀐 `index.html`을 같은 방식으로 다시 업로드한다 (같은 이름이면 덮어쓰기).
2. `sw.js` 첫 부분의 `const CACHE = 'us-v1.0.0';` 버전을 `us-v1.0.1`처럼 올려서 함께 업로드한다.
3. 폰에서 앱을 인터넷이 연결된 상태로 한 번 열었다가 다시 열면 새 버전이 적용된다.

## 문제 해결
| 증상 | 확인할 것 |
|---|---|
| 주소 접속 시 404 | Pages 설정의 branch가 main / (root)인지, index.html이 저장소 맨 위에 있는지 |
| '앱 설치'가 안 보임 | 주소가 https인지, 페이지를 한 번 새로고침했는지, 시크릿 탭이 아닌지 |
| 아이콘이 깨짐 | icons 폴더가 통째로 올라갔는지 (icons/icon-192.png 경로) |
| 업데이트가 반영 안 됨 | sw.js의 CACHE 버전을 올렸는지, 앱을 완전히 종료 후 재실행했는지 |

## 보안·운영 메모
- Content-Security-Policy로 외부 스크립트와 통신을 차단하고 같은 주소의 파일만 허용한다.
- 서비스 워커는 같은 사이트의 GET 요청만 캐시하며, 버전이 바뀌면 이전 캐시를 자동으로 지운다.
- 개인정보나 서버 통신이 없다. 설정과 최고 기록은 폰 브라우저 안에만 저장된다.
