# iwillit-search-data

I-wiLL-IT 블로그(https://iwillit.tistory.com) 통합 검색이 읽는 **공개 검색 메타데이터**만 있는 저장소입니다.
GitHub Pages로 공개되며, 티스토리 스킨의 검색 화면이 `current.json` → `indexes/iwl-index-<sha16>.json` 순서로 읽고
sha256과 모든 항목을 검사한 뒤에만 사용합니다.

- 들어 있는 것: 공개 글의 id·제목·주소·카테고리·콘텐츠 분류·태그·멤버·콘텐츠 날짜·게시일, 서명 없는 `/dn/` 대표 이미지 주소
- 들어 있지 않은 것: 원본 HTML, RSS 원본, 상태 DB, 로그인 정보·쿠키·키, `/dna/` 서명 주소, 수집 기록, 이미지 파일
- `indexes/` 파일은 바꾸지 않습니다(이름 = 내용의 sha256 앞 16자리). 최소 5개 이전 버전을 남깁니다.
- 이 저장소는 배포 도구(`tools/pages_deploy.py`)가 관리합니다. 직접 고치지 마세요.
