# AI 비서 초대코드·초대링크

피클·버드·키링·부이·큐·모모·뮤즈 등 AI 비서의 지금 사용 가능한 초대코드와 초대링크를 모아 둔 정적 페이지입니다.

- 배포 주소: https://cshkenser.github.io/ai-invite-board/
- 배포 방식: GitHub Pages (`gh-pages` 브랜치 루트, Deploy from a branch). `main`은 소스 미러입니다.
- 일반 방문자는 목록 보기·코드 복사·링크 열기만 사용합니다. localStorage를 읽지 않아, 이 파일을 고쳐 올리면 방문자에게 바로 반영됩니다.
- 관리자 편집 UI는 `?admin=1`을 붙였을 때만 나타나며, 변경 내용은 그 브라우저(localStorage)에만 저장됩니다(미리보기용). 상단 "로컬 편집 초기화" 버튼으로 되돌릴 수 있습니다.
- 실제 목록 반영(수정·소진 처리): `index.html`의 `makeDefaults()` 기본 목록을 고치고 `DEFAULTS_UPDATED` 값도 갱신한 뒤 `main`과 `gh-pages` 두 브랜치에 함께 커밋·푸시합니다. (또는 GitHub 저장소 Settings → Pages에서 배포 브랜치를 `main`으로 바꿔 두면 `main` 푸시만으로 배포됩니다.)
