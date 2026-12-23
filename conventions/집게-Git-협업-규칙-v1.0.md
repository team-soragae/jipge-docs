# 집게(Jipge) Git 협업 규칙 v1.0

- 작성일: 2026-12-14
- 상태: 팀 검토용 제안
- 관리 담당: 소민 (GitHub 관리 확정, CI 주도는 제안)
- 적용 범위: `jipge-frontend`, `jipge-backend`, `jipge-ai`, `jipge-infra`, `jipge-docs`
- 관련 요구사항: NFR-023, NFR-021, NFR-033, 요구사항 정의서 v1.6 제5장

## 1. 기본 원칙

- 모든 작업은 Issue를 기준으로 관리한다. 작은 수정도 기존 관련 Issue에 연결하거나 새 Issue를 만든다.
- `main`에 직접 push하지 않는다. 작업 브랜치에서 개발하고 PR을 통해 병합한다.
- 하나의 PR은 하나의 목적을 가진다. 불필요한 리팩터링과 기능 변경을 섞지 않는다.
- 다른 담당자의 코드나 공통 인터페이스를 변경할 때는 해당 담당자와 협의한다.
- 실제 개인정보, 등기부 원본, 인증 토큰, API Key, 운영 DB 덤프는 커밋하지 않는다. 모든 Repo가 Public인 현재 상태에서는 평가 데이터도 합성·비식별 데이터만 사용한다.

## 2. 브랜치 전략

### 2.1 브랜치 구성

| 브랜치 | 목적 | 수명 |
| --- | --- | --- |
| `main` | 검수된 통합 코드, 배포 가능한 기준 브랜치 | 영구 |
| `feat/*` | 기능 개발 | PR 병합까지 |
| `fix/*` | 버그 수정 | PR 병합까지 |
| `refactor/*` | 동작 변경 없는 구조 개선 | PR 병합까지 |
| `docs/*` | 문서 수정 | PR 병합까지 |
| `test/*` | 테스트·평가 추가 | PR 병합까지 |
| `chore/*` | 설정·의존성·CI 등 관리 작업 | PR 병합까지 |
| `hotfix/*` | 긴급 운영 장애 수정 | PR 병합까지 |

### 2.2 브랜치 이름

형식: `<type>/<issue-number>-<short-description>`

영문 소문자와 하이픈을 사용한다. Issue 번호는 해당 Repository의 번호다.

```
feat/12-agent-intent-routing
feat/15-policy-judge
fix/23-card-state-sync
docs/8-tool-contract
chore/3-ci-setup
```

### 2.3 선택 근거

GitHub Flow 기반의 짧은 작업 브랜치 전략을 제안한다. Git Flow(main/develop/release/hotfix)는 장기 릴리스 관리에 유리하지만 5인 단기 프로젝트에서는 병합 경로와 통합 부담이 증가한다. `main` 직접 개발은 간단하지만 검수·추적이 어렵다. 별도 `develop`은 기본적으로 만들지 않으며, 통합 환경과 운영 환경 분리가 필요해지면 배포 전략과 함께 재검토한다. 미완성 기능은 작은 단위로 분리하거나 기능 플래그로 비활성화한다.

## 3. Issue 관리

### 3.1 제목 및 본문

제목: `[기능/영역] 작업 내용` (예: `[Agent] 정책 자격 판정 Tool 연동`)

```markdown
## 작업 목적

## 관련 요구사항
-REQ-021
-NFR-012

## 작업 내용
-[ ] 구현
-[ ] 테스트
-[ ] 관련 명세 업데이트

## 완료 기준
-정상 요청 및 잘못된 입력에 대한 테스트 통과

## 의존 작업 / 관련 링크
```

라벨 권장: `feature`, `bug`, `refactor`, `docs`, `test`, `infra`, `P0`, `P1`, `P2`, `blocked`. 담당자와 우선순위를 지정하고 공통 GitHub Projects에서 진행 상태를 관리한다. 상태는 Todo → In Progress → In Review → Done을 기본으로 한다. Blocked는 별도 라벨로 표시한다.

## 4. 커밋 규칙

### 4.1 형식

`<type>(<scope>): <subject>`

- scope는 선택 사항이나 AI Repo에서는 도메인 식별을 위해 권장한다.
- 제목은 한글 또는 영어로 작성하되 작업 내용을 구체적으로 나타낸다. 72자 이내 권장, 마침표 생략.
- 변경 이유가 복잡하면 본문에 작성한다. 관련 Issue는 `Refs #12`로 연결한다.
- 하나의 커밋은 논리적으로 독립적인 변경 단위를 담는다.

| Type | 의미 |
| --- | --- |
| feat | 기능 추가·변경 |
| fix | 버그 수정 |
| refactor | 동작 변경 없는 구조 개선 |
| docs | 문서 변경 |
| test | 테스트 추가·수정 |
| style | 포맷 등 동작과 무관한 변경 |
| perf | 성능 개선 |
| build | 빌드·의존성 변경 |
| ci | CI/CD 설정 변경 |
| chore | 기타 관리 작업 |
| revert | 기존 변경 되돌리기 |

```
feat(agent): 복합 요청 의존성 분석 추가
fix(policy): 누락 자산 입력을 null로 전달
test(risk): 타 사용자 보고서 접근 차단 테스트 추가
ci(ai): Ruff 및 pytest 자동 검사 추가
feat(api)!: 카드 응답 스키마 변경
```

호환성이 깨지는 변경은 `!`와 PR의 변경 영향 설명을 사용한다. 필요하면 커밋 본문에 `BREAKING CHANGE: ...`를 기록한다.

**선택 이유:** Conventional Commits 형식을 활용하면 이력 검색과 변경 유형 파악이 쉬워진다. 자유 형식보다 일관성이 높고, 영어만 강제하는 방식보다 팀의 의사소통 비용이 낮다.

## 5. 작업 흐름

```bash
git switch main
git pull --ff-only origin main
git switch -c feat/12-agent-intent-routing
# 구현 및 로컬 테스트
git status
git add app/agent/ tests/
git commit -m "feat(agent): 사용자 의도 분석 추가"
git fetch origin
git merge origin/main
# 충돌 해결 및 테스트 후
git push -u origin feat/12-agent-intent-routing
```

이후 GitHub에서 PR 생성 → CI 통과 → 리뷰 승인 → Squash merge → 작업 브랜치 삭제.

- 공용 작업 브랜치에는 강제 push 금지. 개인 브랜치 rebase가 필요한 경우에만 협의 후 `--force-with-lease` 사용.
- 충돌은 작업자가 해결하며, 다른 사람의 변경을 삭제하는 방식으로 해결하지 않는다.
- 병합 후 로컬 `main`을 갱신한다. 작업 브랜치는 필요 없으면 삭제한다.
- `git add .`를 사용하기 전 변경 목록과 민감정보 포함 여부를 확인한다.

## 6. Pull Request 규칙

### 6.1 제목 및 템플릿

제목은 커밋 형식을 따른다. Draft PR은 진행 중 공유에 사용한다.

```markdown
## 관련 Issue
Closes #12

## 관련 요구사항
-REQ-020

## 변경 사항
-

## 설계 결정 / 변경 이유
-

## 테스트 결과
-실행 명령:
-기대 결과 / 실제 결과:

## 영향 범위
-[ ] API / Tool / 카드 / SSE 스키마 변경
-[ ] DB / 환경 변수 / 의존성 변경
-[ ] 다른 Repo 수정 필요

## 체크리스트
-[ ] 로컬 검사 및 테스트 완료
-[ ] 개인정보 및 비밀정보 미포함
-[ ] 관련 문서 업데이트 또는 링크 첨부
-[ ] 오류 및 예외 상황 검증
```

같은 Repo의 Issue는 `Closes #번호`, 다른 Repo는 `Refs 조직명/레포명#번호` 등으로 정확히 연결한다. 여러 PR이 필요한 Issue는 마지막 완료 PR에서만 닫는다.

### 6.2 리뷰 및 병합 기준

- 최소 1명의 작성자 외 리뷰 승인과 필수 CI 통과를 병합 기준으로 제안한다.
- API·Tool·SSE·DB 스키마 변경은 영향을 받는 담당자 리뷰를 추가로 받는다.
- 리뷰 이후 중요한 코드 변경이 발생하면 다시 검수한다.
- 미해결 리뷰 의견, 테스트 실패, 보안 문제가 있으면 병합하지 않는다.
- PR은 가능한 작게 유지한다. 생성 파일 제외 400줄 이하를 권장하되 절대 제한은 아니다.
- 병합은 Squash merge를 기본으로 한다. 작업 중 커밋은 자유롭게 유지하고 main에는 PR 단위 변경 이력을 남긴다.
- 운영 장애 수정도 가능한 한 동일한 리뷰·검사 절차를 따른다. 불가피한 예외는 사유와 사후 검증을 기록한다.

**대안 비교:** Merge commit은 작업 브랜치의 전체 이력을 보존하지만 이력이 복잡해질 수 있다. Rebase merge는 선형 이력을 유지하지만 중간 작업 커밋까지 남는다. Squash는 Issue/PR 단위 추적에 적합하지만 개별 커밋 이력이 main에 보존되지 않으므로 PR에 결정 근거를 남긴다.

### 6.3 리뷰 진행 방식

| 구분 | 규칙 |
| --- | --- |
| 범위 | PR 하나에 주제 하나. 리뷰 중 새 설계 주제가 나오면 Issue나 새 PR로 분리한다 |
| 리뷰어 | 변경 내용에 책임이 있는 담당자 1~2명. 질문만 할 사람은 본문에 `@멘션`하고 리뷰어로 넣지 않는다. 머지 담당은 리뷰어로 넣지 않아도 된다 |
| Draft | 결정할 질문이 남았거나 반영 중이면 Draft. 결정이 끝나면 Ready for review로 바꾼다. Draft에서는 승인하지 않는다 |
| 리뷰 | Review 버튼으로 남긴다. Approve는 요청한 수정이 반영된 것을 확인한 뒤, 머지를 막을 문제는 Request changes, 질문·의견은 Comment |
| 수정 요청 | 해당 줄(여러 줄 선택 가능)이나 파일 코멘트로 남긴다. 반영을 확인하면 리뷰어가 Resolve conversation을 누른다 |
| 작성자 | 본문에 사람별 질문을 적는다. 피드백은 다른 리뷰를 기다리지 않고 바로 반영하고, 반영 커밋을 답글로 남긴 뒤 그 리뷰어에게 Re-request review를 누른다 |
| 응답 시간 | 리뷰 요청은 업무 시간 4시간 안에 리뷰하거나 언제 볼지 답글로 남긴다. 머지 담당은 승인된 PR을 오전·오후 한 번씩 확인한다 |

## 7. GitHub 보호 규칙 및 CI

5개 Repo 공통 권장 설정:

- `main` 직접 변경 제한, PR 필수, 승인 1명 이상, 필수 상태 검사, 리뷰 대화 해결 필수.
- `main` 강제 push 및 삭제 금지. 관리자 우회도 원칙적으로 제한.
- CODEOWNERS는 실제 GitHub 계정 또는 Team을 확인한 후 지정한다.
- CI는 PR 생성·갱신 시 실행하고 main 병합 후에도 검사한다.
- 필수 상태 검사 이름은 실제 워크플로 실행이 확인된 후 보호 규칙에 등록한다.

| Repo | 최소 CI (제안) |
| --- | --- |
| jipge-ai | Ruff lint/format check, pytest |
| jipge-backend | 빌드, 테스트, 팀 합의 Java 포맷 검사 |
| jipge-frontend | ESLint, Prettier check, 타입 검사(TypeScript 사용 시), 빌드 및 구성된 테스트 |
| jipge-infra | ShellCheck, Compose 설정 검증(채택 시) |
| jipge-docs | Markdown lint 및 링크 검사(외부 링크 오류는 정책 별도 결정) |

LLM 실호출 평가와 운영 배포는 일반 PR 검사와 분리한다. CI는 가능한 Mock 기반으로 외부 API Key 없이 재현 가능해야 한다. CD 자동화는 NFR-025(P1)로 별도 합의한다.

## 8. Repo 간 변경 및 보안

- 인터페이스 변경 전 `jipge-docs`의 관련 명세를 수정하고 소비 모듈 담당자와 협의한다.
- 호환 가능한 변경을 먼저 배포하고 소비자 전환 후 구 필드를 제거하는 방식을 우선한다.
- 여러 Repo PR은 서로 링크하고 병합·배포 순서와 호환성을 명시한다.
- 각 서비스 Dockerfile은 서비스 Repo, 공통 배포 설정은 infra, 공통 설계 문서는 docs에 둔다(제안).
- `.env`는 무시하고 `.env.example`에는 변수 이름과 가상 값만 작성한다.
- 비밀정보가 커밋되면 즉시 폐기·재발급하고 노출 범위를 확인한다. 커밋 삭제만으로 해결되지 않는다.

## 9. 팀 합의 사항

본 문서는 실제 GitHub 설정을 변경하지 않은 규칙 제안서다. 브랜치 전략, 승인 인원, Squash merge, CI 필수 검사, CODEOWNERS 계정, 배포 브랜치 및 릴리스 절차는 팀 합의 후 확정한다. GitHub 관리 담당은 소민으로 확정되어 있으나 CI 책임과 배포 방식은 요구사항 v1.6의 제안·미결 상태를 유지한다.
