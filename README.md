# AI TFT 12 허브

동국대학교 일산병원 AI TFT 12 허브 — 공지·개발현황·정보공유를 한 곳에서 보는 웹페이지입니다.

- **배포 주소**: https://dive2inf.github.io/AITFT/
- **구성**: 단일 정적 HTML(`index.html`) 웹앱. 별도 서버·빌드 없이 GitHub Pages에서 바로 열립니다.
- **데이터**: Google Sheets + Google Apps Script 웹앱을 API로 연결해 공지, 개발 프로젝트, 정보공유 자료, 위원 목록을 불러옵니다. API에 연결되지 않을 때는 `index.html`에 내장된 최신 스냅샷 데이터를 표시합니다.
- **열람/권한**: 누구나 조회 가능하며, 접속 코드(PIN)로 로그인한 권한자는 추가·수정, 최고 관리자는 삭제와 위원 권한 관리까지 할 수 있습니다. PIN과 내부 비밀값은 이 저장소에 포함하지 않습니다.

## 브랜치와 배포

- `main`: 원본 소스(index.html, README.md)
- `gh-pages`: GitHub Pages가 실제로 게시하는 브랜치(같은 내용 + `.nojekyll`)

GitHub Pages 설정은 **Deploy from a branch → `gh-pages` / (root)** 로 되어 있습니다.

## 업데이트 방법

1. `index.html`을 새 내용으로 교체합니다.
2. `main` 브랜치에 커밋·푸시한 뒤, 같은 내용을 `gh-pages` 브랜치에도 푸시합니다(반영까지 수십 초~1분 정도 소요).
3. GitHub 저장소 Settings → Pages에서 Source를 `main` / (root)로 바꾸면 `gh-pages` 없이 `main` 푸시만으로 게시할 수도 있습니다.
