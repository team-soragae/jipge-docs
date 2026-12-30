# 집게 공통 에이전트 규칙

이 파일은 team-soragae의 5개 레포에서 일하는 AI 코딩 에이전트(Claude Code, Codex, Cursor 등)가 공통으로 따르는 규칙이다. 레포별 규칙은 각 레포의 `AGENTS.md`에 있다.

- 각 레포의 `CLAUDE.md`는 이 파일을 `@../jipge-docs/agents/common.md`로 불러온다.
- 이 파일을 고치면 5개 레포에 모두 적용된다. 고칠 때는 PR에 영향 범위를 적는다.

## 0. 폴더 배치 (전제)

5개 레포를 **같은 상위 폴더에 나란히** 클론한다. 그래야 각 레포가 이 파일을 `../jipge-docs/`로 찾을 수 있다.

```
<작업 폴더>/
├── jipge-ai/
├── jipge-backend/
├── jipge-docs/       ← 이 파일이 있는 레포
├── jipge-frontend/
└── jipge-infra/
```

`jipge-docs`가 없으면 이 파일을 읽을 수 없다. 이때는 https://github.com/team-soragae/jipge-docs 를 같은 위치에 클론하라고 사람에게 알린다. 공통 규칙이 바뀌었을 수 있으니 작업 전에 jipge-docs도 `git pull`해 두는 것을 권한다.

## 1. 프로젝트 개요

**집게(Jipge)**: 청년 1인 가구를 위한 개인 맞춤형 주거 AI Agent 서비스. AI 대화로 지역추천, 지원정책 자격 판정, 계약 서류(등기부등본) 위험분석을 제공한다.

| 레포 | 내용 | 기본 브랜치 | 머지 담당 |
| --- | --- | --- | --- |
| jipge-frontend | React 화면 | `dev` | 용현 |
| jipge-backend | Spring Boot API (구글 로그인·JWT, 회원·대화·핀, 위험분석 이력) | `dev` | 현식 |
| jipge-ai | FastAPI AI 서버 (Agent, 도메인 Tool, SSE, OCR, RAG) | `dev` | 소민 |
| jipge-infra | Docker Compose, Nginx, 환경 변수 목록, 공통 CI/CD | `main` | 혜빈 |
| jipge-docs | 설계 문서, 이 공통 규칙 | `main` | 용현 |

| 담당자 | GitHub | 주요 담당 |
| --- | --- | --- |
| 소민 | `sominshim` | AI Agent, 공통 인프라(FastAPI·SSE·Valkey 작업 큐), GitHub 관리 |
| 현식 | `main328` | Spring Boot, 구글 OAuth·JWT, 회원·대화·DB, E2E 총괄 |
| 용현 | `staytraveler` | React 개발, 지원정책 Tool, 화면설계서 |
| 혜빈 | `nahyebin` | 지역추천, 데이터 배치, 배포·infra |
| 화영 | `dotoritoring` | 등기부 OCR·위험분석 |

### 시스템 구조 (요약)

- Nginx가 한 도메인에서 `/api` → Spring(8080), `/ai` → FastAPI(8000), `/` → React 정적 파일로 나눈다(D-08).
- Spring이 JWT를 HttpOnly 쿠키로 발급하고, FastAPI는 Spring의 JWKS로 직접 검증한다.
- AI 답변은 FastAPI가 SSE로 브라우저와 직접 연결한다. 이벤트는 `status`, `token`, `card`, `done`, `error` 5종(D-34).
- FastAPI는 회원·대화 데이터를 DB에서 직접 읽지 않고 Spring 내부 API(`/internal/v1`)로 읽고 쓴다.
- 결과 카드는 저장된 Tool 원본에서 결정적으로 생성한 Card DTO를 렌더링한다. Card DTO의 수치·판정은 원본과 일치하고 개인정보·내부 전용 필드는 제외할 수 있으며, LLM은 설명만 쓴다(D-34, NFR-014·031).

## 2. 기준 문서와 ID

설계 문서는 jipge-docs에 있다. 문서끼리 다르면 위의 것을 따르고, 어긋난 곳을 사람에게 알린다.

1. `requirements/집게-요구사항-정의서-v2.1.md` — 최상위 기준, 결정 로그 D-01~D-45
2. `requirements/집게-정책정의서-v2.1.md` — 기능 동작 규칙, 권한, 예외 처리 문구
   - `design/집게-API-명세서-v2.1.md`, `design/집게-테이블-정의서-v2.1.md` — 요청·응답 형식과 테이블은 이 두 문서를 따른다
3. `planning/집게-WBS-v2.1.md` — 일정, 담당
4. `architecture/집게-개발환경-v2.0.md` — 기술 스택, 실행 방법
5. `conventions/집게-Git-협업-규칙-v1.0.md`, `conventions/집게-코드-컨벤션-v1.0.md` — 팀 검토용 제안. 각 레포 CONTRIBUTING.md가 있으면 그쪽이 우선

| ID | 의미 |
| --- | --- |
| `REQ-###` / `NFR-###` | 기능 / 비기능 요구사항 |
| `D-##` | 결정 로그 |
| `SCN-###` / `S##` | 사용자 시나리오 / 화면 ID |
| `#1`~`#12` | 핵심 산출물 |

커밋 본문, PR, 이슈, 테스트 이름에 관련 REQ·NFR 번호를 적어 추적할 수 있게 한다.

## 3. 실제 환경 값

문서보다 실제 레포가 우선이다. 추측하지 말고 아래 근거 파일을 직접 읽어서 확인한다.

| 항목 | 값 | 근거 |
| --- | --- | --- |
| 버전 | Node.js 24 / React 19.2 / Vite 8, Java 21 / Spring Boot 4.1.x / Gradle 9, Python 3.12 / FastAPI 0.165.x, PostgreSQL 17 + PostGIS 3.6 + pgvector, Valkey 9.1 | `jipge-infra/VERSIONS.md` |
| 로컬 포트 | DB `localhost:15432`, Valkey `localhost:16379` (컨테이너 내부 5432, 6379) | `jipge-infra/docker-compose.yml` |
| DB | DB `jipge` 하나, 스키마 2개: `jipge_back`(Spring 전용, 계정 `jipge_back`), `jipge_ai`(FastAPI·배치 전용, 계정 `jipge_ai`). **다른 스키마의 테이블을 직접 읽거나 쓰지 않는다** | `jipge-infra/docker/postgres/init/01-init.sh` |
| 확장 | PostGIS·pgvector는 infra 초기화 스크립트가 설치한다. 앱 계정은 확장 설치 권한이 없다. 새 확장이 필요하면 혜빈과 협의 | 같은 파일 |
| 마이그레이션 | backend: Flyway(`jipge_back`), ai: Alembic(`jipge_ai`) | 각 레포 |
| 버전 변경 | 위 버전을 바꾸려면 배포 담당(혜빈)과 먼저 협의한다 | `VERSIONS.md` |

## 4. 작업 시작 절차 (Project 이슈 기준)

WBS v2.0의 작업 144개가 이미 Issue로 만들어져 GitHub Project [「[집게] 주거 AI 에이전트」](https://github.com/orgs/team-soragae/projects/1)에 등록되어 있다. **새 Issue를 만들지 않고 이미 있는 Issue를 가져와서 작업한다.**

- WBS 대분류(기획·설계, 공통·인프라, 회원·인증 등 11개)는 jipge-docs의 상위 Issue이고, 실제 작업은 각 레포의 하위 Issue(Sub-issue)다.
- 각 Issue에는 담당자, Priority, Part, Start date·Target date, Iteration(스프린트)이 이미 들어 있다.

1. **Issue 찾기**: 작업할 레포에서 해당 작업의 Issue를 찾는다.
   ```bash
   gh issue list -R team-soragae/<레포> --search "<작업명 키워드>" --state open
   gh issue view <번호> -R team-soragae/<레포>
   ```
   사람이 작업 내용만 말하고 Issue 번호를 주지 않았으면, 찾은 Issue 번호와 제목을 먼저 보여 주고 맞는지 확인받는다.
2. **없을 때만 새로 만든다**: 정말 해당 Issue가 없으면 사람에게 확인받은 뒤, 레포의 Issue 템플릿(`[FEAT]`/`[BUG]`/`[TASK]`)으로 만들고 Project에 추가한다. 관련 WBS 상위 Issue가 있으면 Sub-issue로 연결한다.
3. **상태 변경**: 작업을 시작하면 Project Status를 `In progress`로 바꾼다. 담당자가 비어 있으면 작업자를 지정한다. (에이전트는 사람이 요청할 때만 바꾼다.)
4. **브랜치**: 그 Issue가 있는 레포에서, 그 Issue 번호로 브랜치를 만든다. 레포의 기본 브랜치(`dev` 또는 `main`) 최신 상태에서 분기한다.
   ```bash
   git switch dev && git pull --ff-only origin dev
   git switch -c feat/<Issue번호>-<짧은-설명>
   ```
5. **PR**: 본문에 `Closes #<Issue번호>`를 적는다. 한 Issue를 여러 PR로 나누면 마지막 PR에만 `Closes`, 나머지는 `Refs #<번호>`. PR을 올리면 Status를 `In review`로 바꾼다.
6. **완료**: 머지되면 Issue가 닫힌다. Status가 자동으로 `Done`이 되지 않으면 직접 바꾼다.

- Issue의 날짜·Iteration·Priority를 바꿔야 하면(일정 지연 등) 사람에게 먼저 알리고, WBS 문서(`planning/집게-WBS-v2.1.md`)도 같이 고친다.
- 진행 상태는 Project 필드로 관리한다. Issue·PR 본문에 상태를 중복해서 적지 않는다.

## 5. Git 공통 규칙

- 공용 브랜치(`main`, `dev`)에 직접 push하지 않는다. 룰셋으로 막혀 있다. 작업 브랜치 → PR로 병합한다.
- 브랜치 이름: `<type>/<이슈번호>-<짧은-설명>` (영문 소문자·하이픈). 이슈 번호는 4절에서 찾은 그 레포의 Issue 번호. 예: `feat/12-agent-intent-routing`
- 커밋·PR 제목: `<type>(<scope>): <subject>` (Conventional Commits). 한국어 가능, 72자 이내, 마침표 없음.
  - type: `feat` `fix` `refactor` `docs` `test` `style` `perf` `build` `ci` `chore` `revert`
  - 호환성이 깨지는 변경은 `feat(api)!:`처럼 `!`를 붙이고 PR에 영향을 적는다.
- PR 본문에 관련 이슈를 연결한다. 같은 레포 `Closes #12`, 다른 레포 `Refs team-soragae/<레포>#12`.
- PR은 작성자 외 1명 승인, 리뷰 대화 모두 해결 후 머지 담당이 머지한다. 기능 브랜치 → `dev`는 Squash merge, `dev` → `main`은 Merge commit.
- PR 리뷰 진행 방식(리뷰어 지정, Draft, Review 버튼, Resolve, Re-request)은 `conventions/집게-Git-협업-규칙-v1.0.md` 6.3절을 따른다. 에이전트가 쓸 때는 아래를 지킨다.
  - PR 하나에 주제 하나. 질문이 남은 설계 PR은 Draft로 만들고, 본문에 사람별 질문을 적는다.
  - 리뷰어는 변경 내용 담당자 1~2명만 제안하고, 질문만 할 사람은 `@멘션`으로 둔다.
  - 리뷰 초안을 쓸 때는 Approve·Request changes·Comment 중 무엇인지 함께 적고, 수정 요청은 줄·파일 단위로 쓴다.
- 공용 브랜치에는 강제 push하지 않는다. 개인 작업 브랜치도 협의 후 `--force-with-lease`만 쓴다.
- 커밋 메시지·PR·이슈에 AI 작성 표시를 넣지 않는다. `Co-Authored-By: Claude ...` 줄, `🤖 Generated with Claude Code` 같은 문구를 모두 빼고, 도구가 기본으로 넣으려 해도 지운다.
- 레포 간 인터페이스(API, SSE 이벤트, 카드, 에러 응답)를 바꿀 때는 jipge-docs 명세를 먼저 고치고 사용하는 쪽 담당자와 협의한다.

## 6. 보안·개인정보

- **모든 레포가 Public이다.** 실제 개인정보, 등기부 원본, 실명·주소, API Key, 토큰, 비밀번호, 운영 DB 덤프를 코드·테스트·문서·이슈·PR·로그에 넣지 않는다.
- 비밀값은 `.env`에만 둔다. `.env`는 커밋하지 않고, `.env.example`에는 변수 이름과 가상 값만 적는다.
- 테스트·평가 데이터는 합성·비식별 데이터만 쓴다.
- 로그에 사용자 입력 원문, 소득·자산, OCR 원문, 토큰을 남기지 않는다.
- 비밀값이 커밋되면 즉시 사람에게 알린다. 커밋 삭제만으로는 해결되지 않고 키를 폐기·재발급해야 한다.

## 7. AI 에이전트 작업 방식

- 답변과 문서는 한국어로 쓴다. 코드 식별자는 영문.
- **커밋, push, PR 생성, 이슈·Project·룰셋 변경은 사람이 요청할 때만 한다.**
- 지금 작업 중인 레포 밖의 파일은 사람 요청 없이 고치지 않는다. 다른 레포는 읽기만 한다.
- 다른 담당자의 영역(위 담당 표, 각 레포 AGENTS.md의 폴더별 담당)을 고쳐야 하면 먼저 사람에게 알린다.
- 의존성 추가, DB 스키마 변경, 공용 파일 변경은 작게 나누고 이유를 남긴다.
- 문서에 없는 결정을 만들어 넣지 않는다. 필요한 결정이 있으면 사람에게 묻는다.
- 작업을 마치면 실행한 검사(테스트, 린트, 빌드)와 결과를 그대로 보고한다. 실행하지 않은 검사는 실행하지 않았다고 말한다.
