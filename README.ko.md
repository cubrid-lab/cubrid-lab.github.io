# CUBRID Lab — 조직 랜딩 사이트

[![Docs](https://img.shields.io/badge/site-cubrid--lab.github.io-FF6600)](https://cubrid-lab.github.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

이 저장소는 [cubrid-lab](https://github.com/cubrid-lab) 조직의 랜딩 사이트를 호스팅한다:
<https://cubrid-lab.github.io/>

## 구성

| 경로 | 용도 |
|---|---|
| `docs/` | MkDocs Material 소스 (홈, 패키지, 문서 허브, 시작하기, 로드맵, 커뮤니티, 소개) |
| `mkdocs.yml` | 사이트 설정 및 내비게이션 |
| `.github/workflows/docs.yml` | GitHub Pages 빌드/배포 (다른 cubrid-lab 저장소와 동일한 패턴) |

## 로컬 개발

```bash
pip install mkdocs-material pymdown-extensions
mkdocs serve
# http://localhost:8000 접속
```

빌드 검사 (배포 워크플로가 `main`에서 실행하며, PR에서는 실행하지 않는다):

```bash
mkdocs build --strict
```

## 사이트 변경 이력

이 사이트에는 버전, 태그, GitHub Release가 없다. 배포는 이 웹사이트만 게시하며
CUBRID Lab 패키지를 릴리스하지 않는다. 패키지 릴리스는 각 저장소에서 확인한다.

- **`main`의 내용:** [`docs/` 커밋 이력](https://github.com/cubrid-lab/cubrid-lab.github.io/commits/main/docs)과
  [`mkdocs.yml` 커밋 이력](https://github.com/cubrid-lab/cubrid-lab.github.io/commits/main/mkdocs.yml).
  각 커밋에서 PR, 작성자, 논의로 이동할 수 있다.
- **실제 게시된 내용:** [docs 워크플로](https://github.com/cubrid-lab/cubrid-lab.github.io/actions/workflows/docs.yml?query=branch%3Amain+is%3Asuccess)의
  가장 최근 성공 실행. 배포한 커밋이 표시된다. 머지된 변경은 이 실행이 끝나야 게시된다.

독자가 보는 내용에 영향을 준 주요 변경:

| 머지 | 변경 | 작성자 |
|---|---|---|
| 2026-12-28 | **정정:** Python 프로젝트 네 개를 모두 안정 버전으로 소개하고, Python 3.10을 지원 버전으로 적고, 날짜 없는 수치와 공개된 실행 기록이 없는 +588% 수치를 보여 주던 내용을 고침. 이제 각 프로젝트가 스스로 밝힌 상태를 근거 링크와 함께 표시 ([#40](https://github.com/cubrid-lab/cubrid-lab.github.io/pull/40)) | @yeongseon |
| 2026-12-19 | 홈 화면에 공모전 수상 내역 추가 ([#33](https://github.com/cubrid-lab/cubrid-lab.github.io/pull/33)) | @yeongseon |
| 2026-12-10 | 시작하기와 커뮤니티 페이지의 검색 설명, `robots.txt` 추가 ([#37](https://github.com/cubrid-lab/cubrid-lab.github.io/pull/37)) | @yeongseon |
| 2026-10-25 | CUBRID Lab 엠블럼을 사이트 로고와 파비콘으로 적용 ([#14](https://github.com/cubrid-lab/cubrid-lab.github.io/pull/14)) | @yeongseon |
| 2026-09-13 | **정정:** 시작하기의 SQLAlchemy 예제 URL을 `cubrid+cubrid://`에서 `cubrid+pycubrid://`로 수정 ([#7](https://github.com/cubrid-lab/cubrid-lab.github.io/pull/7)) | @yeongseon |
| 2026-09-13 | 홈 화면 개편: 소개 문구 수정, 패키지 카드, 테스트·커버리지·릴리스 수치 표시. 문서 페이지에도 패키지 카드 적용 ([#3](https://github.com/cubrid-lab/cubrid-lab.github.io/pull/3)) | @yeongseon |
| 2026-09-13 | 사이트 첫 버전 ([#2](https://github.com/cubrid-lab/cubrid-lab.github.io/pull/2)) | @yeongseon |

주장을 정정하거나, 페이지를 옮기거나 없애거나, 섹션을 추가한 변경만 표에 넣는다.
나머지는 커밋 이력으로 확인한다.

## 콘텐츠 정책

- **영어 우선**: 원문은 영어이며, 한국어 번역은 조직 공통
  `README.ko.md` 동기화 패턴을 따른다.
- **AI 저작 서술 금지**: 공개 콘텐츠는 검증 시스템(테스트, CI 게이트)을
  설명하며, 코드를 누가/무엇이 작성했는지에 대한 서술은 포함하지 않는다.
- **수치 위생**: 숫자는 검증된 메트릭 스냅샷에서 가져오고 릴리스 시점에
  재측정한다. 오래된 스타/다운로드 배지는 붙이지 않는다.
- 주장은 방어 가능하게 표현한다 (예: "세계 최초"가 아니라
  "공개적으로 사용 가능한 최초의 CUBRID MCP 서버").

## 기여

이슈-퍼스트 워크플로우, 커밋 컨벤션, 번역 거버넌스는
[커뮤니티 페이지](https://cubrid-lab.github.io/community/)를 참고한다.

## 라이선스

[MIT](LICENSE) — 안정화된 cubrid-lab 패키지들과 동일하다.
