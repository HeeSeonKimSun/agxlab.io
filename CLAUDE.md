# CLAUDE.md — AGX Lab website

이 리포는 al-folio v1.x 스타터로 만든 **연구실 사이트**(https://agxlab.cau.ac.kr)입니다. 런타임(레이아웃·SCSS·플러그인)은 gem(`al_folio_core` 등)에 있고, 이 리포에는 내용과 설정, 그리고 몇 개의 로컬 오버라이드만 있습니다.

## 어디를 고치나

- 내용: `_pages/` (about=홈, people, research=Key Research Outputs, projects, news(메뉴 밖)). 메뉴 순서는 사람 우선: about · people · projects · research, `_data/members.yml`, `_data/projects.yml`, `_bibliography/papers.bib`, `_news/`
- 설정: `_config.yml` (url/baseurl, 기능 플래그, 폰트 URL, scholar 저자 강조)
- 로컬 오버라이드(gem 파일을 같은 경로로 덮음): `_sass/_variables.scss`, `_sass/_themes.scss`, `_sass/_typography.scss`, `_includes/footer.liquid`, `_includes/header.liquid`(내비게이션 왼쪽 픽셀 마크), `_includes/news.liquid`(메인 소식은 월까지만, /news/는 일까지)
  - 다른 gem 파일을 덮어야 하면 같은 경로에 파일을 두면 된다(`_layouts/`, `_includes/`). 원본은 https://github.com/al-org-dev/al-folio-core
- 배포: `.github/workflows/deploy.yml` 하나만 남김. `main` 푸시 → `gh-pages` 브랜치로 배포.

## 규칙

- 팔레트: 흰 배경 / 검정(#111111) 본문 / 파랑(#004de5) 하나. 보조 텍스트만 회색. 다크 모드 끔(`enable_darkmode: false`). 새 색을 추가하지 말 것.
- **영문 전용.** 사이트 본문·데이터·bib에 한국어를 넣지 않는다(교수님 지시, 2026-08-30).
  단 하나의 예외: 홈 부제 맨 앞의 "정서 게임 경험 연구실"(교수님 요청, 같은 날). 이 한 줄은 지우지 말 것.
- PI의 이전 작업(2015~2025 전시·상영·협업)은 교수님 결정(8/30)으로 `_data/projects.yml` 하단 블록에 함께 둔다(페이지 설명에 "Entries before 2023 are earlier works by the PI" 명시). `/pi/` 페이지는 삭제.
- 진행 중인 건(넥센·서울대 협업 등)은 한 문장 수준으로만 쓰고 예산·상대 이름·저널명을 적지 않는다. 과장 금지. **넥센은 내용 비공개**: 교수님이 준 한 문장("NEXEN, Future Concept Mobility Collaboration, next-generation mobility systems encompassing autonomous robotics, user-inclusive vehicles, and a cross-domain mobility ecosystem") 외에 산출물·주관 부서·일정·예산을 적지 않는다. (2026-12-18 교수님 지시로 완화: 12/16 중앙대 뉴스 기사로 공개된 LINK 2035와 콘셉트 3종·PI 역할까지는 Projects에 씀. 예산은 여전히 쓰지 않는다.)
- research 페이지는 `papers.bib` 하나로 생성한다: 진행 중 항목(@misc, `abbr = {Ongoing}`/`{Submitted}`)과 논문을 섞어 `year` 내림차순 + `sortkey` 오름차순.
- 뉴스 날짜는 공지일 기준(Jekyll은 미래 날짜 글을 빌드에서 뺀다). 예정 항목은 본문을 "Upcoming:"으로 시작한다.
- 소식은 글자만 쓴다. 썸네일과 긴 설명은 메인의 Recent Projects & Publications에 둔다(교수님 지시, 2026-11-01). 메인에는 소식 7건이 나온다.
- 메인 Recent Projects에만 내고 Research 페이지에서는 뺄 항목은 bib에 `home_only = {true}`를 붙인다(`_pages/research.md`의 쿼리가 거른다). 활동·방문 기록용.
- **도메인 연결 완료(2026-08-31)**: `url: https://agxlab.cau.ac.kr`, `baseurl:` 빈 값. 루트 `CNAME` 파일(`agxlab.cau.ac.kr`)을 지우면 연결이 끊긴다.
  교내 DNS는 `agxlab.cau.ac.kr` → CNAME `heeseonkimsun.github.io`(정보통신처 정보인프라팀 등록). 링크는 항상 `relative_url` 필터를 거친다.
- **Projects 페이지는 한 목록**이다(2026-08-31 통합). `group: research`/`media` 구분은 데이터에 남아 있으나 화면에서는 최신순 한 흐름으로 함께 나온다. `compact` 플래그는 폐지.
- 논문은 검증된 서지만 넣는다(DOI 확인). 추정 항목을 만들지 않는다.
- 이 PC에는 Ruby/Jekyll/Docker가 없다. 로컬 빌드 대신 푸시 후 Actions 결과와 배포 페이지 스크린샷으로 확인한다.

## 참고

- al-folio 문서: `docs/CUSTOMIZE.md`, `docs/INSTALL.md`, `AGENTS.md`(스타터 리포 규칙. "stop sign"의 경로 제한은 스타터 리포 자체에만 적용되고 사용자 사이트에는 적용되지 않는다)
