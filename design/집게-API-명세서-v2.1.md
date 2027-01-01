# 집게 API 명세서 v2.1 (최종 초안)

> 📝 **API 명세서 v2.1 최종 초안** · 2026-12-18 · 현식 안(12/15)을 기본으로 요구사항 v2.0(D-08 요청 경로, D-34 SSE 이벤트)·정책정의서 v2.0(예외 문구)에 맞췄다. 테이블은 테이블 정의서 v2.1을 본다. v2.1은 jipge-backend 구현(#8 구글 로그인, #9 JWT 세션)에 맞춰 인증·로그아웃·오류 코드를 고쳤다(맨 아래 변경 이력).

### 현식 안에서 바꾼 것

| 항목 | 현식 안 | v2.0 | 근거 |
| --- | --- | --- | --- |
| 로그인 | Firebase ID 토큰 → 세션 쿠키 | Spring OAuth2로 구글 직접 로그인 → JWT를 HttpOnly 쿠키로 발급 | D-07, D-08 |
| /ai 인증 | Nginx auth_request → Spring 확인 → 신원 토큰 | Nginx는 경로만 나눔. FastAPI가 쿠키의 JWT를 JWKS로 직접 검증 | D-08 |
| 클라이언트 | Flutter | React | 0-3절 |
| SSE 이벤트 | turn.started, status, ui.component, message.delta, turn.completed, turn.failed | status, token, card, done, error | D-34 |
| 비회원 | 브라우저 세션 쿠키, 2시간 무활동 삭제 | 쿠키 24시간, Valkey 보관(DB 밖은 그대로), 세션 10회 + IP 하루 30회, 로그인 시 DB로 대화 이전 | D-16 |
| 회원 사용량 | 하루 턴 수 | 하루 50회(설정값) | NFR-036 |
| 탈퇴 | INACTIVE 전환 | 회원 데이터 즉시 삭제 | D-13 |
| 추가 | - | 프로필 13개 필드·소득·자산 삭제, 동의 철회, 대화 상세, 탭 실행(지역추천·지원정책·위험분석), 등기부 업로드·확인·분석, 위험분석 이력 상세 | REQ-008, 033, 039~046, 060 |

그대로 둔 것: CSRF 이중 제출, Problem Details 오류 형식, X-Request-Id, ULID ID, 턴 접수 202 + SSE, clientMessageId 멱등, Spring 내부 API(서비스 토큰 + 턴 토큰), 완료 3회 재시도·outbox, STATE_VERSION_CONFLICT.

---

## 공통

| 항목 | 규칙 |
| --- | --- |
| 경로 | 단일 도메인. Nginx가 `/api` → Spring, `/ai` → FastAPI로 나눈다. `/internal`은 외부에 열지 않는다(D-08) |
| 회원 인증 | `__Host-session` HttpOnly 쿠키 = Spring이 발급한 JWT(RS256, 30분). 쿠키는 기기 세션이 끝날 때까지 유지하므로 만료된 JWT도 전송될 수 있다. 만료되면 `POST /api/v1/auth/refresh` |
| JWT 검증 | FastAPI는 `/internal/v1/jwks` 공개키로 서명을 검증한다. 헤더 `typ` = `session+jwt`, `iss` = `jipge-backend`, `aud` = `jipge`, 클레임 `sub`(회원 ID)·`sid`(기기 세션 ID)·`role`·`status`·`jti`. 로그아웃 여부는 Valkey `EXISTS auth:session:{sid}`로 확인한다(차단 목록 없음). 만료·서명 오류·세션 없음은 401 `SESSION_EXPIRED`이며 비회원으로 처리하지 않는다 |
| 리프레시 | `__Secure-refresh` HttpOnly 쿠키(Path=/api/v1/auth, 14일, Valkey 기기 세션에 저장, 사용할 때마다 회전) |
| 기기 세션 | 로그인마다 기기 세션 1개(`auth:session:{sid}`). 재발급해도 로그인 후 최대 30일, 회원당 5개(넘으면 가장 오래 쓰지 않은 세션 삭제). 회전 직후 30초 안에 다시 온 직전 리프레시 토큰은 받아 주고, 그 뒤 재사용은 탈취로 보고 세션을 지운다. 세 값은 설정값이다 |
| 비회원 | `__Host-guest` HttpOnly 쿠키(24시간) = 비회원 ID(`g_` + ULID). 비회원의 대화·카드·결과는 Valkey에 24시간 저장하고, 로그인하면 Spring이 DB로 옮긴다 |
| CSRF | POST·PUT·PATCH·DELETE는 `X-CSRF-Token` 헤더 = `XSRF-TOKEN` 쿠키 값. Spring·FastAPI 모두 검사 |
| 로컬 개발 | HTTP에서는 쿠키 접두어(`__Host-`, `__Secure-`) 없이 같은 이름 사용(설정값) |
| 형식 | JSON, 필드 camelCase, 시각 ISO-8601 UTC, 금액 원 단위 정수 |
| 오류 | Problem Details: `type`, `title`, `status`, `code`, `detail`(사용자 메시지, 정책정의서 13절 문구), `retryable`, `requestId`. 입력 검증 실패(422 `VALIDATION_FAILED`)면 `errors: [{ field, message }]`를 더하고, 그 밖에는 `errors`를 생략한다 |
| 추적 | 응답 헤더 `X-Request-Id`, 턴 관련은 `X-Turn-Id` |
| 권한 | 회원 = ACTIVE 회원, 비회원 = 게스트 쿠키, 누구나 = 인증 없음. 서버가 항상 본인 리소스인지 검사(NFR-003) |

---

## Spring 공개 API `/api/v1`

### 인증·회원

| 메서드 | 경로 | 설명 | 권한 | 요청 | 응답 | 관련 |
| --- | --- | --- | --- | --- | --- | --- |
| GET | /api/v1/auth/csrf | CSRF 토큰 쿠키 발급 | 누구나 | - | 204, `Set-Cookie: XSRF-TOKEN` | NFR-002 |
| GET | /api/v1/auth/oauth2/google | 구글 로그인 시작 | 누구나 | `?returnTo=/경로` | 302 → 구글 | REQ-002 |
| GET | /api/v1/auth/oauth2/callback/google | 구글 콜백. 처음이면 PENDING 회원 생성, 쿠키 발급, 게스트 대화 이전 | 누구나 | 구글이 붙이는 code, state | 302 → PENDING이면 `/consent`, 아니면 returnTo(없으면 `/`). 취소 시 `/login?error=OAUTH_CANCELED`, 실패 시 `/login?error=OAUTH_FAILED`. 메인이 아닌 returnTo는 `/consent`·`/login`에 `&returnTo=`로 붙인다 | REQ-001, 002, 016 |
| POST | /api/v1/auth/refresh | 세션 JWT 재발급(리프레시 회전) | 리프레시 쿠키 | - | 204, 새 쿠키 / 401 SESSION_EXPIRED(인증 쿠키 삭제) | D-08 |
| POST | /api/v1/auth/logout | 쿠키 삭제, 기기 세션 삭제(그 세션의 JWT·리프레시 즉시 무효) | 누구나(이미 로그아웃·만료여도 204) | - | 204 | REQ-004 |
| GET | /api/v1/auth/test-login | **개발 전용.** local 프로필에서만 등록되며 운영(prod)에서는 404. 테스트 회원(번호마다 다른 회원)으로 약관 절차 없이 ACTIVE 로그인하고 쿠키 발급 | 누구나(local) | `?account=1~99`(기본 1) | 302 → 프론트엔드 `/` / 422 VALIDATION_FAILED(번호 범위 밖) | #42 M1 점검 |
| POST | /api/v1/guest | 비회원 세션 시작(이미 있으면 그대로 반환) | 누구나 | - | 201 `{ questionLimit, questionsUsed, expiresAt }`, `Set-Cookie: __Host-guest` | REQ-016 |
| GET | /api/v1/guest | 남은 질문 수 | 비회원 | - | 200 `{ questionLimit, questionsUsed, expiresAt }` | NFR-008 |
| GET | /api/v1/terms | 최신 약관 목록 | 누구나 | - | 200 `[{ id, type, version, required, contentUrl }]` | REQ-061 |
| POST | /api/v1/me/consents | 약관 동의. 필수 3개 모두 동의하면 ACTIVE. AGE_14 미동의면 가입 취소(회원 삭제) | 회원(PENDING 포함) | `{ agreements: [{ termsId, agreed }] }` | 200 `{ memberStatus }` / 403 UNDER_14 | REQ-061 |
| DELETE | /api/v1/me/consents/{termsId} | 선택 동의(민감정보) 철회 → 소득·자산 삭제 | 회원 | - | 204 | REQ-008 |
| GET | /api/v1/me | 내 정보 | 회원(PENDING 포함) | - | 200 `{ id, nickname, email, profileImageUrl, role, status, onboardingCompleted, usage: { dailyLimit, usedToday } }` | REQ-005 |
| PATCH | /api/v1/me | 닉네임 수정, 온보딩 완료 표시 | 회원 | `{ nickname?, onboardingCompleted? }` | 200 | REQ-005 |
| DELETE | /api/v1/me | 탈퇴: 회원 데이터 즉시 삭제, 쿠키 삭제 | 회원 | - | 204 | REQ-006 |

### 주거 프로필

| 메서드 | 경로 | 설명 | 권한 | 요청 | 응답 | 관련 |
| --- | --- | --- | --- | --- | --- | --- |
| GET | /api/v1/me/profile | 프로필 조회 | 회원 | - | 200 `{ version, regionCode, regionName, depositMax, monthlyRentMax, maintenanceFeeMax, birthYear, residenceCode, residenceName, householdSize, income, assets, ownsHouse, isHouseholdHead, maritalStatus, carValue, sensitiveConsent }` | REQ-008 |
| PUT | /api/v1/me/profile | 프로필 저장(version +1). 대화 중 "프로필에 저장할까요?"에 동의한 경우도 이 API | 회원 | 위 필드(모두 선택) + `expectedVersion` | 200 `{ version }` / 403 SENSITIVE_CONSENT_REQUIRED / 409 PROFILE_VERSION_CONFLICT | REQ-008, 015 |
| DELETE | /api/v1/me/profile/financial | 소득·자산 삭제 | 회원 | - | 204 | REQ-008 |

### 대화·결과·핀

| 메서드 | 경로 | 설명 | 권한 | 요청 | 응답 | 관련 |
| --- | --- | --- | --- | --- | --- | --- |
| POST | /api/v1/conversations | 새 대화. 회원은 프로필로 초기 조건 채움. 초기 `state`는 `{ conditions: {}, shownResults: [], pendingQuestion: null, summary: null, profileSaveAsked: [] }` | 회원·비회원 | - | 201 `{ conversationId, state, stateVersion: 0 }` | REQ-011, 019 |
| GET | /api/v1/conversations | 대화 목록(최신순, 커서) | 회원 | `?cursor&size=20` | 200 `{ items: [{ id, title, lastMessageAt }], nextCursor }` | REQ-060 |
| GET | /api/v1/conversations/{id} | 대화 상세: 제목, 현재 조건 | 회원·비회원 | - | 200 `{ id, title, state, stateVersion, lastMessageAt }` | REQ-023 |
| DELETE | /api/v1/conversations/{id} | 대화 삭제(핀 함께 삭제) | 회원 | - | 204 | REQ-060 |
| GET | /api/v1/conversations/{id}/messages | 대화 기록(카드 포함). `before`보다 앞선 메시지 중 최신 `size`개를 가져와 **오래된 순**으로 준다. `hasMore`가 true면 첫 메시지의 `seq`를 `before`로 보내 이전 기록을 읽는다 | 회원·비회원 | `?before={seq}&size=50`. `before` ≥ 1(생략하면 최신부터), `size` 1~100(기본 50) | 200 `{ messages: [{ id, seq, role, content, status, components: [{ componentId, type, resultId, schemaVersion, props, fallbackText, status }] }], hasMore }` / 404 NOT_FOUND(없거나 삭제된 대화) / 422 VALIDATION_FAILED(범위 밖) | REQ-012 |
| GET | /api/v1/results/{resultId} | 결과 상세(계산 입력·출력, 기준) | 회원·비회원(본인) | - | 200 `{ id, tool, input, output, isWhatIf, stateVersion, ruleVersion, dataVersion, createdAt }` | REQ-025, NFR-014 |
| GET | /api/v1/me/pins | 핀 목록 | 회원 | - | 200 `[{ pinId, componentId, conversationId, type, props, pinnedAt }]` | REQ-009 |
| POST | /api/v1/me/pins | 카드 핀 | 회원 | `{ componentId }` | 201 `{ pinId }` | REQ-017 |
| DELETE | /api/v1/me/pins/{pinId} | 핀 해제 | 회원 | - | 204 | REQ-017 |

### 위험분석 이력

| 메서드 | 경로 | 설명 | 권한 | 요청 | 응답 | 관련 |
| --- | --- | --- | --- | --- | --- | --- |
| GET | /api/v1/me/risk-analyses | 이력 목록 | 회원 | `?cursor&size=20` | 200 `{ items: [{ id, resultId, addressMasked, deposit, issuedDate, overallLevel, createdAt }], nextCursor }` | REQ-046 |
| GET | /api/v1/me/risk-analyses/{id} | 이력 상세: 확인한 추출값(마스킹), 보고서 | 회원 | - | 200 `{ id, addressMasked, deposit, issuedDate, overallLevel, counts, confirmedData, report, notice: "원본 서류는 보관하지 않습니다" }` | REQ-046 |

---

## FastAPI 공개 API `/ai/v1`

쿠키의 JWT(회원) 또는 게스트 쿠키(비회원)를 FastAPI가 직접 확인한다. SSE는 FastAPI가 브라우저와 직접 연결한다(D-08).

### 대화 턴

| 메서드 | 경로 | 설명 | 권한 | 요청 | 응답 | 관련 |
| --- | --- | --- | --- | --- | --- | --- |
| POST | /ai/v1/conversations/{id}/turns | 턴 만들기. 사용량 검사 후 작업 접수 | 회원·비회원 | `{ clientMessageId, input }` (아래 input 형식) | 202 `{ turnId, eventsUrl }` / 409 TURN_IN_PROGRESS / 409 STATE_VERSION_CONFLICT / 429 QUOTA_EXCEEDED | REQ-012, NFR-029 |
| GET | /ai/v1/turns/{turnId}/events | SSE 스트림 | 회원·비회원(본인) | 헤더 `Last-Event-ID`(재연결) | `text/event-stream` | NFR-028, D-34 |

**input 형식**

| type | 내용 | 용도 |
| --- | --- | --- |
| message | `{ type: "message", text }` | 일반 질문 |
| onboarding | `{ type: "onboarding", conditions, expectedStateVersion }` | 새 대화 시작 화면 조건 입력(REQ-011) |
| action | `{ type: "action", name, payload, expectedStateVersion }` | 입력 카드 제출(`conditions.update`, `policy.whatif` 등). 조건이 바뀌면 state_version +1(REQ-023) |

**SSE 이벤트 (D-34, 5종)**

| event | data | 설명 |
| --- | --- | --- |
| status | `{ phase, message }` | 진행 상태. phase: STARTED, PLANNING, TOOL_RUNNING, WRITING. 장시간 작업은 3초 안에 첫 status(NFR-006) |
| token | `{ text }` | 답변 글자 조각 |
| card | `{ componentId, type, resultId, schemaVersion, props, supersedes, fallbackText }` | 카드. 결과 카드는 Tool 결과 그대로(NFR-014). `fallbackText`는 Card Adapter가 템플릿으로 만든 500자 이내 요약이며 입력 카드도 채운다(`null` 없음) |
| done | `{ assistantMessageId, stateVersion }` | 턴 완료 |
| error | `{ code, detail, retryable, partial }` | 실패. 완료된 카드는 유지(NFR-007). `partial`은 boolean으로, 이 턴의 카드·부분 답변이 저장됐는지 |

이벤트 id는 Valkey Streams 항목 ID다. 보관 기간(10분) 안이면 `Last-Event-ID` 이후 이벤트를 중복 없이 다시 보낸다.

### 탭 실행 (지역추천 S10 · 지원정책 S09 · 위험분석 S08)

| 메서드 | 경로 | 설명 | 권한 | 요청 | 응답 | 관련 |
| --- | --- | --- | --- | --- | --- | --- |
| POST | /ai/v1/tools/{tool}/runs | 탭에서 Tool 실행. tool: recommend_regions, judge_eligibility, compare_housing_cost | 회원·비회원 | `{ clientRunId, input, isWhatIf? }` | 202 `{ runId, eventsUrl }` | REQ-024~038 |
| GET | /ai/v1/runs/{runId}/events | 실행 SSE: status, done(`{ resultId }`), error | 회원·비회원(본인) | `Last-Event-ID` | `text/event-stream` | NFR-028 |

탭 실행은 AI 질문 횟수에 넣지 않는다(LLM 미사용). 결과는 `GET /api/v1/results/{resultId}`로 받는다.

### 등기부등본 (위험분석)

| 메서드 | 경로 | 설명 | 권한 | 요청 | 응답 | 관련 |
| --- | --- | --- | --- | --- | --- | --- |
| GET | /ai/v1/addresses | 위험분석 주소 검색. 고른 후보의 `admCd`·`mtYn`·`bun`·`ji`를 업로드에 그대로 보낸다 | 회원 | `?keyword=&page=1&size=10`. `keyword` 2~80자, `size` 1~100 | 200 `{ items: [{ roadAddress, jibunAddress, buildingName, zipCode, admCd, mtYn, bun, ji }], totalCount, page }` / 422(검색어 오류) | REQ-039 |
| POST | /ai/v1/documents | 업로드 + 추출 시작. 원본은 저장하지 않고 추출값만 임시 저장소(1시간)에 둔다 | 회원 | multipart `file`, `address`, `deposit`, `admCd`, `mtYn`, `bun`, `ji`, `dong?`, `ho?`. 주소 코드 4개는 필수. `deposit`은 원 단위 정수, `dong`·`ho`는 20자 이하 | 202 `{ documentId, runId, expiresAt }` / 413 FILE_TOO_LARGE / 415 UNSUPPORTED_FILE_TYPE | REQ-039, 040 |
| GET | /ai/v1/documents/{documentId} | 추출 결과 | 회원(본인) | - | 200 `{ status, fields[], warnings[], missingRequired[], issuedDateWarning, expiresAt, failureCode? }` / 410 DOCUMENT_EXPIRED | REQ-040, 041 |
| PUT | /ai/v1/documents/{documentId}/fields | 사용자가 확인·수정한 값 저장(임시 저장소) | 회원(본인) | `{ fields: [{ key, value }] }` | 200 `{ missingRequired[], issuedDateWarning }` / 409 DOCUMENT_NOT_EDITABLE / 410 DOCUMENT_EXPIRED | REQ-041 |
| POST | /ai/v1/documents/{documentId}/analyze | "분석 진행" 버튼. 필수 항목(발급일·주소·소유자)이 있어야 실행. 대화에서 누르면 결과 카드를 입력 카드가 있는 메시지에 추가 | 회원(본인) | `{ conversationId?, inputComponentId? }`. 탭에서 누르면 둘 다 없다. 각 30자 이하 | 202 `{ runId }` / 403 TERMS_REQUIRED / 409 DOCUMENT_NOT_EDITABLE / 422 REQUIRED_FIELDS_MISSING | REQ-042, 043 |
| DELETE | /ai/v1/documents/{documentId} | 취소. 추출값 즉시 삭제 | 회원(본인) | - | 204 / 409 DOCUMENT_NOT_EDITABLE(분석 중) | REQ-045 |

`status`는 `EXTRACTING`·`REVIEW`·`ANALYZING`·`ANALYZED`·`FAILED`·`CANCELLED`다. 추출과 분석은 응답(202) 뒤에 돌기 때문에 실패를 HTTP 오류로 주지 않는다. `GET`의 `status = FAILED`와 `failureCode`(`NOT_REGISTRY_DOCUMENT`·`OCR_FAILED`·`RISK_ANALYSIS_FAILED`)로 알린다. `fields[]`의 형식은 OCR·위험분석 설계서 4절을 따른다. `PUT`은 보낸 항목만 바꾼다. 없는 서류와 다른 회원의 서류는 모두 404 NOT_FOUND다.

추출과 분석의 진행은 `GET /ai/v1/runs/{runId}/events`로 받는다. 추출이 끝나면 `done`의 data는 `{}`이고(실패해도 `done`이다. 결과는 `GET /ai/v1/documents/{documentId}`의 `status`로 확인한다), 분석이 끝나면 `{ resultId }`다. 분석이 실패하면 `error`를 보내고 `failureCode`는 `RISK_ANALYSIS_FAILED`가 된다.

Agent(LLM)에는 분석 실행 Tool을 주지 않는다. 분석은 이 버튼 API로만 시작되므로 채팅에서 승인 절차를 건너뛸 수 없다(REQ-042). 분석이 끝나면 risk_analyses·analysis_results를 만들고 임시 저장소의 추출값을 지운다. `analysis_results.output`은 보고서(ToolResult) 그대로이며, 탭 화면은 `output.data`로 결과를 그린다(OCR·위험분석 설계서 8.3절).

---

## Spring 내부 API `/internal/v1` (외부 비공개)

| 메서드 | 경로 | 호출하는 쪽 | 인증 | 시간 제한·재시도 | 요청 | 응답 |
| --- | --- | --- | --- | --- | --- | --- |
| GET | /internal/v1/jwks | FastAPI(API·작업자) | 없음(내부망) | 2초 · 시작 시 3번, 10분 캐시. 모르는 `kid`면 한 번 다시 조회 | - | 200 JWK Set |
| POST | /internal/v1/conversations/{id}/turns | FastAPI 턴 API | 서비스 토큰(ai-api) + 사용자 JWT(`Authorization: Bearer {세션 JWT}`) 또는 게스트 ID | 3초 · 없음(clientMessageId로 멱등) | `{ clientMessageId, input }` | 201 `{ turnId, userMessageId, turnToken, subject, profile, stateVersion, state, recentMessages, replayed }`(같은 `clientMessageId` 재전송이면 처음 접수한 턴이고 `replayed`는 true, 새 턴이면 false) / 401 LOGIN_REQUIRED·SESSION_EXPIRED / 403 TERMS_REQUIRED·FORBIDDEN_RESOURCE / 404 NOT_FOUND / 409 TURN_IN_PROGRESS·STATE_VERSION_CONFLICT / 422 VALIDATION_FAILED / 429 QUOTA_EXCEEDED |
| POST | /internal/v1/turns/{turnId}/complete | FastAPI 작업자 | 서비스 토큰(ai-worker) + 턴 토큰 | 5초 · 3번(1·2·4초), 실패 시 outbox | `{ assistantMessage, components[], results[], supersedes[], baseStateVersion, state, stateSchemaVersion, trace, timings }` | 200 `{ assistantMessageId, stateVersion }`(이미 완료한 턴이면 처음 응답) / 404 NOT_FOUND / 409 STATE_VERSION_CONFLICT·TURN_NOT_RUNNING / 422 VALIDATION_FAILED(`state`·카드 검사 실패) |
| POST | /internal/v1/turns/{turnId}/fail | FastAPI 작업자 | 서비스 토큰(ai-worker) + 턴 토큰 | 3초 · 3번 | `{ code, retryable, partialText?, components[], results[], trace }` | 200 본문 없음(이미 끝난 턴이면 아무것도 하지 않고 200) / 404 NOT_FOUND |
| POST | /internal/v1/runs/complete | FastAPI 작업자 | 서비스 토큰(ai-worker) + 실행 토큰 | 5초 · 3번 | `{ subject, results[], riskAnalysis?, conversationId?, inputComponentId?, components[]? }` | 201 `{ resultIds[] }`(재전송도 같은 응답) / 404 NOT_FOUND(없는 회원) / 422 VALIDATION_FAILED |
| GET | /internal/v1/members/{id}/profile | FastAPI(탭 실행 기본값) | 서비스 토큰(ai-api) | 2초 · 1번 | - | 200 프로필(소득·자산 포함, 판정용) |
| GET | /internal/v1/results/{resultId}?memberId= | FastAPI 작업자(보고서 질문, `contract_get_report`) | 서비스 토큰(ai-worker) | 2초 · 1번 | - | 200 `analysis_results.output`(이름 마스킹 보고서) / 404(없거나 본인 결과가 아님). 위험분석 보고서 조회 전용이며 회원만 대상이다 |

내부 보고의 `components[]`는 SSE `card`와 같은 필드(`fallbackText` 포함)다. 완료 보고의 `state`는 Spring이 형식(JSON 객체), 최상위 키(`conditions`·`shownResults`·`pendingQuestion`·`summary`·`profileSaveAsked`), 크기(32KB 이하), `stateSchemaVersion`(정수)만 검사한다. 안쪽 필드는 FastAPI가 책임지며, 검사에 실패하면 422 `VALIDATION_FAILED`로 응답하고 재시도하지 않는다(FastAPI는 그 턴을 실패 보고로 끝낸다). 실패 보고의 `results[]`는 이미 보낸 결과 카드가 가리키는 결과이며 `components[]`와 한 트랜잭션으로 저장한다. 회원 `state`의 소득·자산(`conditions.income.*`·`conditions.asset.*`)은 Spring이 암호화해 저장하고 FastAPI와는 평문으로 주고받는다(상태 설계서 v1.0 2·3.3·6.3절).

턴 완료·실행 완료를 받으면 Spring이 회원은 DB에, 비회원은 Valkey에 저장한다(저장소 인터페이스 하나, 구현 둘). 조회 API(대화 기록, 결과 상세)도 같은 방식으로 나뉜다.

`profile`의 소득·자산은 규칙 엔진에만 쓰고 LLM에는 구간값만 보낸다(NFR-031). 현식 안의 `/internal/v1/auth/verify`(auth_request)는 D-08에 따라 쓰지 않는다.

### 내부 API 본문 형식

필드 이름 뒤의 `?`는 생략할 수 있다는 뜻이다. 생략한 값의 처리는 '생략 시'에 적었다.

**공통 객체**

| 객체 | 필드 | 설명 |
| --- | --- | --- |
| `subject` | `{ type, id }` | 요청한 사용자. `type`은 `MEMBER`(회원) 또는 `GUEST`(비회원). `id`는 회원이면 회원 ID를 **문자열**로, 비회원이면 비회원 ID(`g_` + ULID) |
| 결과 `results[]` 항목 | `{ resultId, tool, schemaVersion?, input, output, stateVersion?, profileVersion?, isWhatIf?, ruleVersion?, dataVersion? }` | `analysis_results` 한 행. `resultId`(`res_` + ULID, 30자 이하)는 FastAPI가 만든다. 생략 시 `schemaVersion` 1, `isWhatIf` false, `ruleVersion`·`dataVersion` `NOT_APPLICABLE`. 같은 `resultId`가 다시 오면(재시도) 새로 저장하지 않는다 |
| 카드 `components[]` 항목 | `{ componentId, type, resultId?, schemaVersion?, props, supersedes?, fallbackText }` | SSE `card`와 같은 필드. `componentId`(`cmp_` + ULID)는 FastAPI가 만든다. `props`는 64KB 이하, `fallbackText`는 500자 이하. `supersedes`는 이 카드 때문에 "이전 조건 기준"이 되는 카드 ID 목록. 생략 시 `schemaVersion` 1 |

**턴 접수** `POST /internal/v1/conversations/{id}/turns`

| 필드 | 설명 |
| --- | --- |
| 요청 `input` | 'FastAPI 공개 API > input 형식'과 같다. `message`는 공백이 아닌 `text` 필수, `onboarding`·`action`은 정수 `expectedStateVersion` 필수. 아니면 422 |
| 응답 `turnToken` | 완료·실패 보고 때 보낼 턴 토큰 |
| 응답 `profile` | 판정용 주거 프로필. 프로필이 없으면 `null` |
| 응답 `stateVersion`·`state` | 현재 조건 버전과 대화 상태. 완료 보고의 `baseStateVersion`으로 돌려준다 |
| 응답 `recentMessages` | 방금 접수한 턴을 뺀 최근 5턴의 메시지, 오래된 순. `[{ role, content, status, components: [{ componentId, type, status, resultId, fallbackText }] }]`. 카드는 요약 필드만 담는다(상태 설계서 7절) |

같은 대화에 시작 후 150초가 지나지 않은 `RUNNING` 턴이 있으면 409 `TURN_IN_PROGRESS`, 150초가 지났으면 그 턴을 `INTERRUPTED`로 바꾸고 새 턴을 접수한다(상태 설계서 4.2절).

**턴 완료 보고** `POST /internal/v1/turns/{turnId}/complete`

| 필드 | 설명 |
| --- | --- |
| `assistantMessage` | AI 답변 본문(필수) |
| `components[]`·`results[]` | 이번 턴의 카드와 그 카드가 가리키는 결과. 결과를 먼저 저장하고 카드를 저장한다 |
| `supersedes[]` | 이전 조건 카드가 되는 카드 ID. 카드별 `supersedes`에 있는 카드는 `superseded_by`에 새 카드 ID를, 최상위에만 있는 카드는 `superseded_by` 없이 `SUPERSEDED`로 표시한다 |
| `baseStateVersion` | 턴 접수 때 받은 조건 버전(필수). 현재 버전과 다르면 409 `STATE_VERSION_CONFLICT` |
| `state` | 새 대화 상태(필수). 위 검사를 통과해야 저장한다. `conditions`가 바뀌었을 때만 `stateVersion` +1 |
| `stateSchemaVersion?` | 생략하면 기존 값 유지 |
| `trace?` | Tool 호출 기록(`turns.trace`) |
| `timings?` | `{ firstEventMs, totalMs }`(`turns.first_event_ms`·`total_ms`) |

`props`가 64KB를 넘거나 이미 저장된 `componentId`면 422 `VALIDATION_FAILED`다. 이미 실패·중단 처리된 턴에 완료 보고가 늦게 오면 저장하지 않고 409 `TURN_NOT_RUNNING`으로 응답한다(상태 설계서 6절). FastAPI는 이 응답을 재시도하지 않는다.

**턴 실패 보고** `POST /internal/v1/turns/{turnId}/fail`

| 필드 | 설명 |
| --- | --- |
| `code` | 실패 코드(예: `AI_FAILED`, `TIMEOUT`), 40자 이하. `turns.error_code`에 저장 |
| `retryable?` | 저장하지 않는다 |
| `partialText?` | 중단되기 전까지 만든 답변 |
| `components[]`·`results[]` | 실패 전에 이미 보낸 카드와 그 결과 |
| `trace?` | Tool 호출 기록 |

`partialText`나 `components[]`가 있으면 `PARTIAL` AI 메시지를 만들고 카드를 그 메시지에 붙인다. 대화 상태는 바꾸지 않는다.

**실행 완료 보고** `POST /internal/v1/runs/complete`

| 필드 | 설명 |
| --- | --- |
| `subject` | 공통 객체 |
| `results[]` | 하나 이상. `source = TAB`으로 저장한다. 다른 회원의 결과와 `resultId`가 겹치면 422 |
| `riskAnalysis?` | 위험분석일 때만. `{ resultId, addressMasked, deposit, issuedDate, overallLevel, signalCount?, checkCount?, unknownCount?, confirmedData }`(`risk_analyses` 한 행). `confirmedData`는 `{ fields, editedKeys }`(OCR·위험분석 설계서 4.2절). `resultId`는 같은 보고의 `results[]`에 있어야 한다. `addressMasked` 200자 이하, `deposit` 0 이상(원), `issuedDate` `YYYY-MM-DD`, `overallLevel`은 `NO_SIGNAL`·`CHECK_NEEDED`·`SIGNAL`. 생략한 개수는 0 |
| `conversationId?` | 대화에서 시작한 실행이면 그 대화 ID |
| `inputComponentId?` | 분석을 시작한 입력 카드(`RiskReviewCard`) ID. 위험분석 탭에서 시작했으면 없다 |
| `components[]?` | 결과 카드(`RiskReportCard`). `inputComponentId`가 있을 때만 그 카드와 같은 메시지에 저장한다. `resultId`는 같은 보고의 `results[]`에 있어야 한다 |

입력 카드를 찾지 못하거나, 대화가 삭제됐거나, 본인 대화가 아니거나, `conversationId`와 대화가 다르면 카드만 생략하고 결과와 이력은 저장한다(201). 재전송이면 이미 저장한 카드는 건너뛴다. 결과는 대화와 연결하지 않는다(`analysis_results.conversation_id` NULL). 자세한 규칙은 OCR·위험분석 설계서 9.4절을 따른다.

---

## 오류 코드

| 코드 | HTTP | 언제 | detail(정책정의서 13절) |
| --- | --- | --- | --- |
| OAUTH_CANCELED | 302 리다이렉트 | 구글 로그인 취소 | 로그인을 취소했어요. |
| OAUTH_FAILED | 302 리다이렉트 | 구글 인증 실패 | 로그인하지 못했어요. 잠시 후 다시 시도해주세요. |
| BAD_REQUEST | 400 | 서버(컨테이너)가 요청 자체를 거부함(잘못된 URL, 너무 큰 헤더 등). 본문 JSON 오류·필수값 누락은 `VALIDATION_FAILED` | 요청을 처리할 수 없습니다. |
| SESSION_EXPIRED | 401 | 세션 JWT 만료·무효(로그아웃한 세션 포함), 리프레시 만료·폐기·재사용 감지 | 로그인 후 이용할 수 있습니다. |
| LOGIN_REQUIRED | 401 | 비회원이 회원 기능(핀, 목록, 프로필, 위험분석) 호출 | 로그인 후 이용할 수 있습니다. |
| CSRF_INVALID | 403 | CSRF 토큰 없음·불일치 | 요청을 처리할 수 없습니다. 새로고침 후 다시 시도해주세요. |
| TERMS_REQUIRED | 403 | PENDING 회원이 동의 외 기능 호출 | 필수 항목에 동의해야 가입할 수 있어요. |
| UNDER_14 | 403 | 만 14세 이상 확인 미동의 | 만 14세 이상만 가입할 수 있어요. |
| SENSITIVE_CONSENT_REQUIRED | 403 | 동의 없이 소득·자산 저장 | 동의해야 소득·자산 정보를 저장할 수 있어요. |
| FORBIDDEN_RESOURCE | 403 | 다른 사람의 대화·결과·핀·이력 접근 | 접근 권한이 없습니다. |
| NOT_FOUND | 404 | 없는 대화·카드·보고서 | 요청한 정보를 찾을 수 없습니다. |
| METHOD_NOT_ALLOWED | 405 | 지원하지 않는 HTTP 메서드 | 지원하지 않는 요청입니다. |
| TURN_IN_PROGRESS | 409 | 같은 대화에서 턴 실행 중 | 이전 답변이 끝난 뒤 다시 보내주세요. |
| STATE_VERSION_CONFLICT | 409 | 조건 동시 변경(expectedStateVersion 불일치) | 조건이 방금 바뀌었어요. 최신 조건으로 다시 보여드릴게요. |
| TURN_NOT_RUNNING | 409 | (내부 API 전용) 이미 실패·중단 처리된 턴에 완료 보고가 늦게 도착. 재시도하지 않음 | 이미 끝난 요청입니다. |
| PROFILE_VERSION_CONFLICT | 409 | 프로필 동시 수정 | 프로필이 방금 바뀌었어요. 다시 불러올게요. |
| DOCUMENT_NOT_EDITABLE | 409 | 확인 단계가 아닌 서류를 수정하거나 분석, 분석 중인 서류를 취소 | 지금 서류 상태에서는 할 수 없는 요청이에요. |
| GUEST_EXPIRED | 410 | 비회원 세션 24시간 만료 | 대화 기간이 끝났어요. 새 대화를 시작해주세요. |
| DOCUMENT_EXPIRED | 410 | 업로드 후 1시간 경과 | 업로드한 지 1시간이 지나 서류를 삭제했어요. 다시 올려주세요. |
| FILE_TOO_LARGE | 413 | 10MB 초과 | 10MB 이하 파일만 올릴 수 있습니다. |
| UNSUPPORTED_FILE_TYPE | 415 | PDF·JPG·PNG 외 | 지원하지 않는 파일 형식입니다. PDF, JPG, PNG 파일을 올려주세요. |
| VALIDATION_FAILED | 422 | 입력 형식 오류(잘못된 JSON, 필수값 누락, 타입 불일치, 범위 밖 값), JSON 크기 상한 초과. 필드 오류는 `errors`에 담음 | 입력 값을 확인해주세요. |
| NOT_REGISTRY_DOCUMENT | `GET /documents/{id}`의 `failureCode` | 등기부등본이 아님 | 등기부등본(등기사항전부증명서)이 아닌 것 같아요. 다시 올려주세요. |
| OCR_FAILED | `GET /documents/{id}`의 `failureCode` | 전체 판독 실패 | 서류를 읽지 못했어요. 밝은 곳에서 평평하게 찍거나 PDF로 올려주세요. |
| REQUIRED_FIELDS_MISSING | 422 | 발급일·주소·소유자 없이 분석 요청 | 필수 항목을 입력하면 분석할 수 있어요. |
| HOUSING_ADDRESS_OUT_OF_RANGE | 422 | 서울 밖 직장 위치(지역추천 Tool 명세와 같은 이름) | 현재는 서울 지역만 지원해요. |
| QUOTA_EXCEEDED | 429 | 비회원 세션 10회·IP 하루 30회, 회원 하루 50회 초과(`Retry-After`) | 비회원: 비회원은 질문을 10회까지 할 수 있어요. 로그인 후 계속 이용해주세요. / 회원: 오늘 질문 가능 횟수를 모두 사용했어요. 내일 다시 이용해주세요. |
| INTERNAL_ERROR | 500 | 처리하지 못한 서버 오류 | 일시적인 오류가 발생했습니다. 잠시 후 다시 시도해주세요. |
| RISK_ANALYSIS_FAILED | `GET /documents/{id}`의 `failureCode` | 위험분석 실패(추출값 삭제) | 분석을 완료하지 못했습니다. 잠시 후 다시 시도해주세요. |
| UPSTREAM_UNAVAILABLE | 503 | LLM·외부 API·Spring·DB·Valkey 응답 없음, 저장 데이터도 없음 | 지금은 이 정보를 가져올 수 없어요. 잠시 후 다시 시도해주세요. |
| TIMEOUT | 504 (SSE error) | AI 작업 120초 초과 | 처리 시간이 길어져 작업을 멈췄어요. 다시 시도해주세요. |
| AI_FAILED | 502 (SSE error) | AI 응답 실패 | 답변을 가져오지 못했습니다. 잠시 후 다시 시도해주세요. |
| HTTP_ERROR | 위 표에 없는 상태(415 등) | 프레임워크가 위 코드에 대응하지 않는 상태로 응답할 때(Spring·FastAPI 공통) | 요청을 처리할 수 없습니다. |

> [확인] jipge-ai 공통 오류 처리는 지금 입력 형식 오류를 `VALIDATION_ERROR`(422), 외부 API 실패를 `EXTERNAL_API_ERROR`(502)로 보낸다. 주소 검색(`GET /ai/v1/addresses`)도 이 코드를 쓴다. 위 표의 `VALIDATION_FAILED`·`UPSTREAM_UNAVAILABLE`(503)과 어느 쪽으로 맞출지 소민과 정한다.


---

## 예상 흐름

```mermaid
sequenceDiagram
    autonumber
    participant R as React
    participant G as Google
    participant N as Nginx
    participant S as Spring
    participant A as FastAPI 턴 API
    participant V as Valkey Streams
    participant W as FastAPI 작업자

    R->>N: GET /api/v1/auth/oauth2/google
    N->>S: 전달
    S-->>R: 302 구글 로그인
    R->>G: 로그인·동의
    G-->>S: 콜백 (code)
    S->>G: 토큰 교환·사용자 확인
    S-->>R: Set-Cookie __Host-session(JWT) · 302 /consent 또는 원래 화면

    R->>N: POST /ai/v1/conversations/{id}/turns (쿠키 + CSRF)
    N->>A: 전달 (경로 분기만)
    A->>A: JWT 검증 (JWKS 캐시)
    A->>S: POST /internal/v1/conversations/{id}/turns
    S-->>A: 201 맥락 + 턴 토큰 (사용량 검사 포함)
    A->>V: 턴 작업 등록
    A-->>R: 202 turnId
    R->>A: GET /ai/v1/turns/{turnId}/events (SSE)
    W->>V: 작업 수행 · status/token/card 이벤트 기록
    V-->>A: 이벤트
    A-->>R: SSE status · token · card
    W->>S: POST /internal/v1/turns/{turnId}/complete
    S-->>W: 200 stateVersion
    A-->>R: SSE done
```

---

## 화면-API 연결 (요약)

| 화면 | 주요 API |
| --- | --- |
| S06 로그인 | GET /api/v1/auth/oauth2/google |
| S04 첫 로그인 동의 | GET /api/v1/terms, POST /api/v1/me/consents |
| S02 온보딩 | PUT /api/v1/me/profile, PATCH /api/v1/me |
| S03 AI 대화창 | POST·GET·DELETE /api/v1/conversations, GET …/messages, POST /ai/v1/conversations/{id}/turns, GET /ai/v1/turns/{turnId}/events, /api/v1/me/pins |
| S08 위험분석 | /ai/v1/documents…, GET /api/v1/me/risk-analyses |
| S09 지원정책 | POST /ai/v1/tools/judge_eligibility/runs, compare_housing_cost |
| S10 지역추천 | POST /ai/v1/tools/recommend_regions/runs |
| S11 마이페이지 | GET /api/v1/me, /api/v1/me/profile, /api/v1/me/pins, DELETE /api/v1/me, POST /api/v1/auth/logout |

---

## 변경 이력

| 변경일 | 버전 | 변경 내용 | 작성자 / 승인자 |
| --- | --- | --- | --- |
| 2026-12-15 | v2.0 | 최종 초안. 현식 안(12/15)을 요구사항 v2.0·정책정의서 v2.0에 맞춤 | 현식·용현 / 미승인 |
| 2026-12-18 | v2.1 | jipge-backend 구현 반영. 로그아웃 JWT 차단 목록을 기기 세션 삭제로 변경, JWT 검증 기준(`typ`·`iss`·`aud`·`sid`, `EXISTS auth:session:{sid}`)과 기기 세션 정책(최대 30일, 회원당 5개, 재사용 유예 30초) 명시, 로그아웃 권한을 누구나로 변경, 로그인 리다이렉트의 `OAUTH_FAILED`·`returnTo` 명시, JWKS `kid` 재조회, 보고서 조회 내부 API(`GET /internal/v1/results/{resultId}?memberId=`, jipge-ai AI-DOC-04) 추가, 오류 코드 `BAD_REQUEST`·`METHOD_NOT_ALLOWED`·`INTERNAL_ERROR` 추가, `UPSTREAM_UNAVAILABLE`에 DB·Valkey 장애 포함. Agent 인터페이스 명세·상태 설계서 v1.0 합의 반영: SSE `card`·내부 보고 `components[]`에 `fallbackText`, `error.partial` boolean, 완료 보고에 `stateSchemaVersion`과 Spring `state` 검사(422), 실패 보고에 `results[]`, 회원 `state` 소득·자산 암호화 저장 | 현식 / 미승인 |
| 2026-12-21 | v2.1 | jipge-backend #11 약관 동의·#42 M1 얇은 연결 구현 반영. '내부 API 본문 형식' 절 추가(`subject`, `results[]`·`components[]` 항목, 턴 접수 `input` 검사·`recentMessages`, 완료 보고 `supersedes`·`timings`, 실패 보고 처리, 실행 완료 `riskAnalysis`), 내부 API 응답 코드 보강, 사용자 JWT 전달 헤더(`Authorization: Bearer`) 명시. 대화 기록 응답에 `seq`·카드 필드·정렬·`size` 범위, 새 대화 초기 `state` 명시. 개발 전용 `GET /api/v1/auth/test-login` 추가. 오류 응답 `errors` 필드, 오류 코드 `TURN_NOT_RUNNING`(내부 전용)·`HTTP_ERROR` 추가, `BAD_REQUEST`·`VALIDATION_FAILED` 설명 수정 | 현식 / 미승인 |
| 2026-12-27 | v2.1 | 오류 코드 `OUT_OF_SERVICE_AREA`를 지역추천 Tool 명세(jipge-ai `housing_recommend_regions.md`)의 `HOUSING_ADDRESS_OUT_OF_RANGE`로 이름 변경, 설명을 '서울 밖 직장 위치'로 수정(jipge-ai #41) | 혜빈 / 미승인 |
| 2026-12-27 | v2.1 | 위험분석 `analyze` 요청에서 `salePriceOverride?` 삭제. 매매가를 사용자에게 받지 않고 시세가 없으면 해당 항목을 판정에서 뺀다(REQ-043, jipge-ai #122) | 화영 / 미승인 |
| 2026-12-31 | v2.1 | 턴 접수 내부 API(`POST /internal/v1/conversations/{id}/turns`) 201 응답에 `replayed`(boolean) 추가. FastAPI가 재전송을 구분해 AI를 다시 실행하지 않게 한다(NFR-029, jipge-ai #137) | 소민 / 미승인 |
| 2027-01-01 | v2.1 | 등기부등본 API를 jipge-ai 구현에 맞춤. 주소 검색 `GET /ai/v1/addresses` 추가, 업로드에 주소 코드(`admCd`·`mtYn`·`bun`·`ji`)와 `dong?`·`ho?` 추가, 409 `DOCUMENT_NOT_EDITABLE` 추가, 추출·분석 실패는 HTTP 오류 대신 `GET`의 `failureCode`로 알림, 추출·분석 실행 이벤트와 `output` 형식 설명 추가, jipge-ai와 다른 오류 코드 이름 표시, 대화에서 시작한 분석의 결과 카드 저장(`inputComponentId?`, `components[]`) 반영, 보고서 조회 내부 API 시간 제한 2초 기입(#84, jipge-ai #61·#63·#67·#95·#121) | 화영 / 미승인 |
