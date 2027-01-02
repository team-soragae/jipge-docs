# 집게 Agent 인터페이스 명세 v1.0 (초안)

- 작성일: 2026-12-17
- 상태: 초안
- 기준 문서: [요구사항 v2.1](../requirements/집게-요구사항-정의서-v2.1.md), [정책정의서 v2.1](../requirements/집게-정책정의서-v2.1.md), [API 명세 v2.1](집게-API-명세서-v2.1.md), [테이블 정의서 v2.1](집게-테이블-정의서-v2.1.md)
- 관련 요구사항: REQ-011~015·017·021~023·028·033·037·042, NFR-005~009·013~015·028·029·031, D-06·08·33·34·35·37
- 관련 Issue: #3 (핵심 산출물 #2)
- 담당: 소민 (협업: 혜빈·용현·화영·현식)

> 이 문서는 API 명세 v2.1의 FastAPI 공개 API(`/ai/v1`) 중 **채팅 턴, SSE 이벤트, 카드**를 Agent 쪽에서 자세히 적은 것이다. 요청·응답 형식은 API 명세가 우선하며, 이 문서는 새 엔드포인트나 필드를 확정하지 않는다.
>
> 표기: **[기존]** 상위 문서에 이미 있는 내용 / **[제안]** 이 문서가 제안하는 규칙 / **[확인]** 담당자 확인이 필요한 것

## 한눈에 보기

채팅 한 턴에서 React와 FastAPI가 주고받는 것(턴 생성, SSE 이벤트, 카드)을 정한다.

| 주제 | 핵심 규칙 | 절 |
| --- | --- | --- |
| 턴 생성 | `POST …/turns` → 202 `{ turnId, eventsUrl }`. 같은 `clientMessageId`로 다시 보내면 같은 202 | 3.1 |
| 입력 카드 제출 | 턴으로 보낸다. `action`은 `conditions.update`(보낸 필드만 병합)와 `policy.whatif` 2개 | 3.2 |
| SSE 이벤트 | `status`·`token`·`card`·`done`·`error` 5종. 턴은 `done` 또는 `error` 하나로 끝난다 | 4.1·4.2 |
| 카드와 저장 | 카드는 받자마자 표시. 상세 조회·핀은 `done` 뒤. `error.partial = false`면 "저장되지 않음" | 4.3 |
| 재연결 | 10분 안이면 `Last-Event-ID` 이후를 다시 받는다. 연결이 끊겨도 작업은 계속된다 | 4.4 |
| 카드 그리기 | generative UI: Agent가 등록된 카드를 고르고, 결과 카드 데이터는 Card Adapter가 Tool 결과로 채운다. LLM은 설명만 | 6 |
| 카드 목록 | 입력 카드 4종 + 결과 카드 6종(주거비 비교 카드는 탭 전용) | 6.2 |

| 리뷰어 | 먼저 볼 곳 |
| --- | --- |
| 현식 | 6.1 `fallbackText` |
| 용현 | 4.3 `error.partial`, 6.1 `fallbackText`, 6.3 입력 카드 |
| 혜빈 | 6.2·6.3 지역추천 카드와 조건 완화 버튼 |
| 화영 | 6.2·6.3 위험분석 카드 |

리뷰는 [8.1 합의가 필요한 것](#81-합의가-필요한-것)만 보면 된다. 나머지는 P0 기본값([8.2](#82-p0-기본값))이고 구현하면서 조정한다.

## 1. 범위와 관련 문서

| 다루는 것 | 문서 |
| --- | --- |
| 턴 생성, SSE 이벤트 5종, 재연결, 오류 이벤트, 카드 JSON | 이 문서 |
| 대화 조건(`state`), `state_version`, 카드 이전 조건 처리, 완료 보고 저장 순서 | [상태 설계서 v1.0](집게-상태-설계서-v1.0.md) |
| Tool 입력·출력(ToolResult), Card DTO 변환, LLM Summary | jipge-ai `docs/tools/common-contract.md`와 Tool별 명세 |
| 전체 구성과 별도 실행 경로(수집, 위험분석, 탭 실행) | [시스템 구성도 v2.2](../architecture/집게-시스템-구성도-v2.2.md) |

## 2. 채팅 턴 흐름

번호는 [시스템 구성도 v2.2](../architecture/집게-시스템-구성도-v2.2.md) 2절의 번호별 실행 설명과 같다.

```mermaid
sequenceDiagram
    participant R as React
    participant N as Nginx
    participant F as FastAPI API/SSE
    participant S as Spring
    participant V as Valkey
    participant W as FastAPI Worker
    participant L as LLM
    participant T as Domain Tool
    participant D as PostgreSQL
    Note over R,S: ①~③ 접속·인증 사전 완료 (회원 또는 비회원)
    R->>N: ④ POST turns (clientMessageId, input)
    N->>F: /ai/v1 요청 전달
    opt 회원 JWKS 캐시 미스
        F->>S: ⑤ GET /internal/v1/jwks
        S-->>F: JWK Set
    end
    F->>F: ⑤ JWT 또는 게스트 확인 / CSRF
    F->>V: ⑤ 세션 확인 (auth:session:{sid})
    F->>S: ⑥ POST internal turns
    S-->>F: 201 turnToken, profile, state, stateVersion, recentMessages (사용량 검사 포함)
    F->>V: ⑦ 작업 큐 등록
    F-->>N: 202 turnId, eventsUrl
    N-->>R: 202
    par SSE 구독
        R->>N: ⑧ GET events (재연결 Last-Event-ID)
        N->>F: SSE 연결
        F->>V: XREAD BLOCK (이벤트 대기)
    and 작업 실행
        W->>V: ⑨ 큐 작업 인수
        W->>V: status
        W->>L: Context / Intent / Task 계획
        L-->>W: 구조화된 Task
        W->>W: ⑩ Runtime 검증
        W->>T: Tool 실행
        T->>D: ⑪ jipge_ai 조회
        D-->>T: 데이터
        T-->>W: ToolResult
        W->>V: ⑫ XADD card
        W->>L: 설명 생성 요청
        L-->>W: 텍스트 조각
        W->>V: XADD token
    end
    V-->>F: status / card / token
    F-->>N: SSE 이벤트
    N-->>R: 카드 및 텍스트 표시
    W->>S: ⑬ POST complete
    alt 회원
        S->>D: ⑭ jipge_back 저장
    else 비회원
        S->>V: ⑭ 비회원 대화·결과 저장
    end
    S-->>W: 200 assistantMessageId, stateVersion
    W->>V: ⑮ XADD done
    V-->>F: done
    F-->>N: SSE done
    N-->>R: 턴 완료
```

정상 경로 예시다. 실제 이벤트는 생성되는 즉시 전달되며 위 그림의 par 종료까지 기다리지 않는다. XADD / XREAD BLOCK은 Streams 명령의 예시이며 작업 큐 소비·ACK·복구 전략을 확정하지 않는다.

## 3. 턴 생성

### 3.1 요청과 응답 [기존]

`POST /ai/v1/conversations/{id}/turns` (회원·비회원, 쿠키 + `X-CSRF-Token`)

```json
{
  "clientMessageId": "cm_01JEXAMPLE",
  "input": { "type": "message", "text": "강남 근처 월세 60만 원 이하로 살 만한 동네 추천해줘" }
}
```

| 응답 | 내용 |
| --- | --- |
| 202 | `{ turnId, eventsUrl }` |
| 401 `SESSION_EXPIRED` | 회원 세션이 없음(로그아웃·만료) |
| 409 `TURN_IN_PROGRESS` | 같은 대화에서 턴 실행 중 |
| 409 `STATE_VERSION_CONFLICT` | `expectedStateVersion`이 현재 버전과 다름 |
| 429 `QUOTA_EXCEEDED` | 비회원 세션 10회·IP 하루 30회, 회원 하루 50회 초과(`Retry-After`) |

- 회원은 JWT의 `sid`로 Valkey `auth:session:{sid}`가 있는지 확인하고, 없으면 401 `SESSION_EXPIRED`로 응답한다. 로그아웃 JWT 차단 목록은 쓰지 않는다(현식 리뷰).
- 사용량 검사, 멱등성, 동시 실행 제한은 Spring 턴 접수(`POST /internal/v1/conversations/{id}/turns`)에서 한다. FastAPI는 Spring의 409·429를 그대로 Problem Details로 돌려준다.
- [기존] `onboarding`·`action` 입력(카드 제출, 조건 완화 버튼)도 일반 질문과 같이 AI 질문 횟수에 넣는다. API 명세대로 모든 턴이 사용량 검사를 받으며, P0에서는 사용량을 종류별로 나누지 않는다(용현 리뷰).
- [기존] 같은 `clientMessageId`로 다시 보내면 새 턴을 만들지 않는다(NFR-029).
- [제안] 이미 접수된 턴이면 처음과 같은 `turnId`·`eventsUrl`로 202를 다시 준다. 사용량도 다시 세지 않는다. React는 재시도와 첫 요청을 구분하지 않고 구독만 다시 하면 된다. 턴이 이미 끝났으면 SSE 재생(10분) 또는 메시지 조회로 결과를 본다.
- [제안] 재전송인지는 Spring 턴 접수 응답의 `replayed`로 구분한다. `replayed`가 true면 FastAPI는 AI를 다시 실행하지 않고 Stream에 이벤트도 추가하지 않는다. 다시 보낸 `input`이 처음과 달라도 처음 접수한 턴을 기준으로 한다.
- [제안] 재전송인데 이벤트가 없으면(첫 요청이 이벤트를 만들기 전에 끊김, 보관 10분 지남) 202 대신 503 `UPSTREAM_UNAVAILABLE`로 응답한다. FastAPI는 최대 1초 기다려 다시 확인한 뒤 Spring에 턴 실패를 보고한다. 이미 끝난 턴이면 Spring이 보고를 무시한다. 다시 질문할 때는 새 `clientMessageId`를 쓴다.

### 3.2 input 형식

| type | 내용 | 용도 |
| --- | --- | --- |
| message | `{ type: "message", text }` | 일반 질문 |
| onboarding | `{ type: "onboarding", conditions, expectedStateVersion }` | 새 대화 시작 화면 조건 입력(REQ-011) |
| action | `{ type: "action", name, payload, expectedStateVersion }` | 입력 카드 제출. 조건이 바뀌면 `state_version` +1(REQ-023) |

`action.name` [제안]: API 명세 예시의 2개만 쓴다. 새 이름은 이 문서를 고쳐서만 추가한다.

| name | payload | 처리 |
| --- | --- | --- |
| `conditions.update` | 바꿀 `conditions` 필드만. 예: `{ "budget": { "monthlyRentMaxKrw": 500000 } }` | 보낸 필드만 현재 `conditions`에 병합한다. 값이 `null`이면 그 조건을 지운다. 바뀌면 `state_version` +1 |
| `policy.whatif` | `{ "baseResultId": "res_…", "whatIf": { … } }` | `whatIf` 값으로 재판정한다. `conditions`와 프로필은 바꾸지 않으므로 버전도 그대로다(D-06, REQ-037) |

- `onboarding.conditions`와 `conditions.update`의 필드는 [상태 설계서](집게-상태-설계서-v1.0.md) 3절의 `conditions` 구조(camelCase)를 따른다. `whatIf` 필드는 jipge-ai `policy_judge_eligibility` 명세의 What-if 입력을 따른다.

## 4. SSE 이벤트

`GET /ai/v1/turns/{turnId}/events` (본인 턴만, 헤더 `Last-Event-ID`로 재연결)

### 4.1 이벤트 5종

| event | data | 설명 |
| --- | --- | --- |
| status | `{ phase, message }` | 진행 상태. phase: `STARTED`, `PLANNING`, `TOOL_RUNNING`, `WRITING` |
| token | `{ text }` | 답변 글자 조각 |
| card | `{ componentId, type, resultId, schemaVersion, props, supersedes }` | 카드. 결과 카드는 Tool 결과에서 만든 Card DTO(NFR-014) |
| done | `{ assistantMessageId, stateVersion }` | 턴 완료 |
| error | `{ code, detail, retryable, partial }` | 실패. 이미 보낸 카드는 유지(NFR-007) |

[제안] card data에 `fallbackText`를 추가한다(6.1절). `error.partial`은 boolean이다(4.3절).

```text
id: 1734400000000-0
event: status
data: {"phase":"PLANNING","message":"질문을 이해하고 있어요"}

id: 1734400000800-0
event: token
data: {"text":"월세 60만 원 이하로 "}

id: 1734400002500-0
event: card
data: {"componentId":"cmp_01JEXAMPLE","type":"RegionRecommendationCard","resultId":"res_01JEXAMPLE","schemaVersion":1,"props":{},"supersedes":[],"fallbackText":"강남구 추천 지역 3곳, 월세 60만 원 이하"}

id: 1734400003000-0
event: done
data: {"assistantMessageId":"msg_01JEXAMPLE","stateVersion":1}
```

### 4.2 순서 규칙

- [기존] 이벤트 `id`는 Valkey Streams 항목 ID다.
- [기존] 장시간 작업은 3초 안에 첫 `status`를 보낸다(NFR-006).
- [제안] 한 턴은 `done` 또는 `error` 중 **하나로만** 끝난다. 종료 이벤트 뒤에는 이벤트를 보내지 않고 연결을 닫는다.
- [제안] 카드는 답변 `token`을 모두 보낸 뒤, `done` 전에 보낸다. 화면도 답변 글 아래에 카드를 그린다. 카드가 여러 개면 만든 순서대로 보낸다.
- [제안] 카드를 보내기 전에 턴이 실패하면, 이미 만든 카드를 보낸 뒤 `error`를 보낸다. 같은 카드가 다시 올 수 있으므로 화면은 같은 `componentId`를 한 번만 그린다.
- [제안] `done`은 Spring 완료 보고(⑬)가 성공한 뒤에만 보낸다. 그래서 `done.stateVersion`은 저장된 값이다.

### 4.3 card 표시와 결과 조회 시점

- [기존] card는 SSE로 받은 `props`만으로 표시한다.
- [제안] card의 `resultId`는 `done` 전까지 저장이 보장되지 않는다. `GET /api/v1/results/{resultId}` 같은 상세 조회와 핀(`POST /api/v1/me/pins`)은 `done` 이후에만 활성화한다.
- [제안] `error.partial`은 boolean이다. 한 턴의 카드는 Spring이 한 트랜잭션으로 저장하므로 모두 저장되거나 모두 저장되지 않는다([상태 설계서](집게-상태-설계서-v1.0.md) 6절).
  - `true`: 이 턴에서 보낸 카드와 부분 답변이 저장됐다. 상세 조회·핀을 활성화한다.
  - `false`: 저장되지 않았다(실패 보고 실패, 완료 보고가 outbox로 넘어감). 이미 표시한 카드에 "저장되지 않음"을 표시한다.
  - 기준은 "이 턴의 카드·부분 답변이 저장됐는지"다. 카드가 없어도 부분 답변이 저장됐으면 `true`다.
- [제안] 작업자는 실패 보고(또는 완료 보고) 결과를 확인한 뒤 `error`를 보낸다. 그래야 `partial` 값이 실제 저장 결과와 같다.

### 4.4 재연결 [기존]

- 이벤트는 10분 보관한다. `Last-Event-ID` 이후 이벤트를 중복 없이 다시 보낸다(NFR-028).
- 보관 기간이 지나면 `GET /api/v1/conversations/{id}/messages`(메시지·카드 조회)로 대체한다.
- 연결 종료는 작업 취소가 아니다. 브라우저가 끊겨도 작업자는 턴을 끝까지 실행한다.
- FastAPI 서버가 재시작되면 진행 중이던 턴은 실패 처리하고(`turns.status = INTERRUPTED`), 사용자는 다시 시도할 수 있다.

## 5. 오류

### 5.1 SSE error 이벤트

`error.detail`은 정책정의서 13절 문구를 그대로 쓴다. 내부 정보(스택 트레이스, 외부 API 응답 원문, 키)는 넣지 않는다(NFR-009·013).

| code | 언제 | retryable | detail |
| --- | --- | --- | --- |
| TIMEOUT | AI 작업 120초 초과(D-37) | true | 처리 시간이 길어져 작업을 멈췄어요. 다시 시도해주세요. |
| AI_FAILED | LLM 응답 실패 | true | 답변을 가져오지 못했습니다. 잠시 후 다시 시도해주세요. |
| UPSTREAM_UNAVAILABLE | 외부 API·Spring 응답 없음, 저장 데이터도 없음 | true | 지금은 이 정보를 가져올 수 없어요. 잠시 후 다시 시도해주세요. |

- [기존] 위 코드와 문구는 API 명세 v2.1 오류 코드 표의 값이다. 새 코드는 만들지 않는다.
- [제안] 완료 보고가 3번 재시도 후에도 실패하면 outbox에 넣고, SSE는 바로 `UPSTREAM_UNAVAILABLE`로 끝낸다. outbox 재처리가 나중에 성공해도 `done`을 다시 보내지 않는다(상태 설계서 6.3절).
- [제안] 서버 재시작으로 끊긴 턴은 종료 이벤트가 없다. 재연결 때 Streams에 종료 이벤트가 없고 턴 시작 후 150초(상태 설계서 4.2절의 실행 제한 판정 시간)가 지났으면, FastAPI는 `error(AI_FAILED, retryable=true)`를 보내고 닫는다.

### 5.2 일부 실패 [기존]

복합 요청에서 일부 작업만 실패하면 턴 전체를 실패로 만들지 않는다(REQ-022, NFR-007). 완료된 카드는 유지하고, 실패한 작업은 답변 텍스트로 안내한 뒤 `done`으로 끝낸다.

> 예시: "지역추천은 완료했지만 지원정책 판정은 하지 못했어요. 다시 시도할까요?" (정책정의서 13절)

## 6. 카드

카드는 **generative UI** 방식으로 그린다. Agent가 등록된 컴포넌트 중 하나를 고르고 데이터를 채워 보내면, React가 컴포넌트 registry에서 찾아 그린다. LLM이 화면 구성이나 컴포넌트 코드를 직접 만들지는 않는다(D-34, REQ-014).

| 단계 | 결과 카드 | 입력 카드 |
| --- | --- | --- |
| 고르기 | 실행한 Tool과 결과 종류로 정해진다(예: `judge_eligibility`는 실제 조건이면 PolicyResultCard, What-if면 WhatIfResultCard, 6.2절) | Agent가 정보 부족·확인이 필요할 때 텍스트 질문 대신 입력 카드를 고른다(REQ-013·015) |
| 채우기 | Card Adapter가 저장된 ToolResult에서 결정적으로 만든다. LLM은 `props`를 쓰지 않는다(D-34, NFR-014) | Runtime이 `state`의 현재 조건, ToolResult의 부족 정보(`missing_fields`), 저장할 값 후보로 채운다 |
| 그리기 | React registry: `type + schemaVersion` → 컴포넌트 | 같음 |
| 설명 | LLM은 `token`으로 카드를 설명만 한다. 수치·판정은 카드 값과 같아야 한다 | - |

- [제안] 별도 generative UI 라이브러리나 프로토콜을 두지 않고, SSE `card` 이벤트와 React 카드 registry로 구현한다.

### 6.1 card 이벤트 필드

| 필드 | 타입 | 설명 | 저장 컬럼 |
| --- | --- | --- | --- |
| componentId | string | `cmp_` + ULID. FastAPI가 생성 | `ui_components.id` |
| type | string | 카드 유형. 6.2절 목록만 사용 | `ui_components.type` |
| resultId | string \| null | `res_` + ULID. 결과 카드만. 입력 카드는 `null` | `ui_components.result_id` |
| schemaVersion | int | `props` 형식 버전. 최초 1 | `ui_components.schema_version` |
| props | object | 카드 데이터. 64KB 상한 | `ui_components.props` |
| supersedes | string[] | 이 카드 때문에 이전 조건 카드가 되는 `componentId` 목록 | `ui_components.status`, `superseded_by` |
| fallbackText | string | [제안] 한두 문장 카드 요약. 500자 이내. Card Adapter가 템플릿으로 만든다(LLM 미사용). 입력 카드도 채운다(`null` 없음) | `ui_components.fallback_text` |

- [기존] 결과 카드는 저장된 Tool 원본(`result_id`)에서 결정적으로 생성한 Card DTO다. 수치·판정은 원본과 100% 같고, 개인정보와 내부 전용 필드는 뺄 수 있다(D-34, REQ-014).
- [기존] LLM은 카드를 만들거나 고치지 않는다. 답변의 수치·판정은 카드 값과 같아야 한다(NFR-014).
- [제안] card 이벤트에 `fallbackText`를 추가한다. React는 접근성 라벨과 알 수 없는 카드의 기본 표시에 쓰고, Spring은 `ui_components.fallback_text`에 저장하며 `recentMessages`의 카드 요약으로 쓴다. 기존 필드를 바꾸지 않는 추가라 호환된다. **API 명세 v2.0의 card 형식 변경이 필요하다(현식·용현 협의).**
- [제안] `ui_components.fallback_text`가 NOT NULL이므로 입력 카드도 `fallbackText`를 채운다. 입력 카드는 type별 고정 문구를 쓴다(예: ConditionInputCard "희망 조건 입력 요청")(현식 리뷰).

### 6.2 카드 유형

테이블 정의서 v2.0이 이 문서에서 최종 목록을 정하도록 했다. 아래는 테이블 정의서의 10개를 그대로 쓰고, 연결 Tool과 `props` 담당을 붙인 것이다.

| 구분 | type | 내용 | Tool (`analysis_results.tool`) | props 담당 | 관련 |
| --- | --- | --- | --- | --- | --- |
| 입력 | ConditionInputCard | 희망 지역, 보증금, 월세, 관리비, 거래 유형(전세·월세, 둘 다 가능), 주택 유형, 면적 입력. 필드 경로는 상태 설계서 3절 | - | 소민·용현 | REQ-011·013·023 |
| 입력 | PolicyInputCard | 정책 판정에 부족한 정보 입력 | - | 용현 | REQ-013·033 |
| 입력 | ProfileSaveConfirmCard | "프로필에 저장할까요?" 저장할 값 목록 + 예/아니요 | - | 소민·현식 | REQ-015, D-11 |
| 입력 | RiskReviewCard | 위험분석 입력·확인 카드. 등기부 업로드, 추출값 확인·수정, "분석 진행" 버튼. `props`는 `documentId`(처음 보낼 때 `null`)·`status`·`expiresAt`만 | - | 화영 | REQ-041·042·045 |
| 결과 | RegionRecommendationCard | 추천 지역, 관리비 미포함 시세(D-12), 전환율 비교(D-27), 통근, 추천 근거, 결과 없음이면 완화 제안 | recommend_regions | 혜빈 | REQ-024~027·029 |
| 결과 | PolicyResultCard | 정책별 판정, 조건별 사유, 근거, 지원 전후 주거비 | judge_eligibility | 용현 | REQ-034·035·038 |
| 결과 | NoticeListCard | 공공임대 공고 목록 | search_notices | 용현 | REQ-028·036 |
| 결과 | WhatIfResultCard | 가정 조건 재판정 결과 | judge_eligibility (`is_what_if=true`) | 용현 | REQ-037 |
| 결과 | HousingCostCompareCard | 지원 전후 월 주거비 비교(탭 전용, 채팅에서는 보내지 않음) | compare_housing_cost | 용현 | REQ-038 |
| 결과 | RiskReportCard | 위험분석 보고서 요약 | analyze_risk | 화영 | REQ-043·044·046 |

- [기존] 등록된 카드 유형만 표시한다(REQ-014).
- [제안] React 카드 registry 키는 `type + schemaVersion`이다. 알 수 없는 조합은 `props`를 임의로 그리지 않고 `fallbackText`를 기본 카드로 보여 준다.
- [제안] `schemaVersion`은 필드 삭제, 타입·의미 변경처럼 호환되지 않을 때만 올린다. 필드 추가는 같은 버전에서 하고, 기존 화면은 모르는 필드를 무시한다.
- [제안] 근거(공고, 법령)와 책임 고지 문구는 해당 결과 카드의 `props`에 넣어 카드와 함께 표시한다(NFR-005). 카드를 만들지 않는 보고서 질문(`ASK_RISK_REPORT`)은 법령 근거와 고지를 답변 본문에 인용으로 넣는다(OCR·위험분석 설계서 9.4).
- 각 카드의 `props` 필드는 jipge-ai `docs/tools/<tool>.md`의 "Card DTO" 절에서 도메인 담당이 정한다.
- jipge-ai 문서의 카드 type은 이 표 이름으로 맞췄다(team-soragae/jipge-ai#81).
- HousingCostCompareCard는 탭 실행(`compare_housing_cost`)에서만 쓰고 채팅에서는 보내지 않는다. 채팅의 주거비 비교는 `judge_eligibility` 결과(PolicyResultCard)에 포함한다(D-33, 용현 리뷰: P0 범위 축소).

### 6.3 입력 카드 제출 [제안]

입력 카드는 결과가 아니므로 `resultId`가 `null`이다. 제출 경로는 카드마다 다르다.

| type | 제출 방법 | 결과 |
| --- | --- | --- |
| ConditionInputCard | 새 대화 시작 화면: `input.type = onboarding` / 대화 중: `input.type = action`, `name = conditions.update` | 조건이 바뀌면 `state_version` +1 |
| PolicyInputCard | `input.type = action`, `name = conditions.update` (What-if면 `policy.whatif`) | What-if는 조건을 바꾸지 않음(D-06) |
| RegionRecommendationCard의 조건 완화 제안 | 제안을 누르면 `input.type = action`, `name = conditions.update` (예: 통근 시간 상한 변경). 버튼이 보낼 값은 Card Adapter가 ToolResult로 만들어 `props`에 넣는다(LLM 미사용, D-34) | 결과 카드 안의 버튼. 조건이 바뀌므로 재추천 |
| ProfileSaveConfirmCard | 예: React가 `PUT /api/v1/me/profile` 호출(API 명세). 턴을 만들지 않음. 소득·자산이 들어 있고 민감정보 동의가 없으면 동의를 먼저 받는다(없으면 403 `SENSITIVE_CONSENT_REQUIRED`) | 프로필 `version` +1. 대화 조건과 별개 |
| RiskReviewCard | `PUT /ai/v1/documents/{documentId}/fields` → `POST …/analyze` | 위험분석 실행 경로(구성도 6절 B). 채팅에서 분석 승인을 우회하지 않음(REQ-042) |

- [제안] ProfileSaveConfirmCard의 응답(예/아니요)은 대화에 저장하지 않는다. 저장 결과는 프로필(`housing_profiles.version`)에, 민감정보(소득·자산) 동의는 `member_consents`에 남는다.
- [제안] 입력 카드는 가장 최근 AI 답변에 딸린 것만 활성화하고, 그 전 답변의 입력 카드는 읽기 전용으로 보여 준다. 입력 카드에는 "처리됨" 상태를 저장하지 않으므로, 대화를 다시 열어도 이 규칙으로 버튼을 정한다. 결과 카드 안의 조건 완화 버튼도 같은 규칙을 따른다(혜빈 리뷰).
- RiskReviewCard는 위 규칙의 예외다. 그 뒤에 채팅으로 질문해도 서류 상태가 아니라 같은 AI 메시지에 결과 카드(RiskReportCard)가 붙어 있는지로 정한다. 입력 카드는 `documentId = null`로 저장되고 이후 `props`가 바뀌지 않아 서류 상태를 조회할 수 없기 때문이다(OCR·위험분석 설계서 2.4절, 용현 리뷰).
  - 결과 카드가 붙어 있으면 읽기 전용
  - 없으면 새로 업로드할 수 있는 입력 상태. 분석 전에 나갔거나 실패한 경우도 여기에 해당한다
- RiskReviewCard의 `props`에는 등기부 값을 넣지 않고 `documentId`·`status`·`expiresAt`만 넣는다. 카드는 `ui_components`에 영구 저장되지만, 확인 전 추출값은 1시간 안에 지워야 하기 때문이다(D-19, REQ-045). 추출값은 React가 `GET /ai/v1/documents/{documentId}`로 가져온다. `fallbackText`도 고정 문구로 쓰고 등기부 값을 넣지 않는다(화영 리뷰).
- [제안] ProfileSaveConfirmCard는 회원에게만 보낸다. 비회원은 프로필이 없다(정책정의서 3절).
- [제안] Agent는 같은 대화에서 같은 항목에 대해 프로필 저장 확인을 한 번만 묻는다. 이미 물은 항목은 `state.profileSaveAsked`에 기록하고, 여기 있으면 다시 묻지 않는다([상태 설계서](집게-상태-설계서-v1.0.md) 3절).

## 7. Tool 입출력

Tool 입출력은 jipge-ai 레포에서 관리한다(AI 내부 구현과 함께 바뀌므로).

| 문서 (jipge-ai) | 내용 |
| --- | --- |
| `docs/tools/common-contract.md` | ToolResult 공통 형식, 상태·오류 enum, Card DTO·LLM Summary 규칙, `analysis_results` 저장 범위와 컬럼 매핑 |
| `docs/tools/<tool>.md` | Tool별 입력, 출력, Card DTO, LLM Summary, 부족 정보 reason code |
| `docs/architecture/result-flow.md` | ToolResult → Card DTO / LLM Summary / Trace 변환 흐름 |

이 문서와 관계된 규칙만 옮긴다.

- [기존] LLM은 Agent에만 둔다. 채팅 정책 Tool은 `judge_eligibility`, `search_notices` 2개다(D-33).
- [기존] Agent(LLM)에는 위험분석 실행 Tool을 주지 않는다. 분석은 버튼 API로만 시작한다(REQ-042).
- [제안] 카드로 남기는 결과만 `analysis_results`(비회원은 Valkey)에 저장하고 `resultId`를 붙인다. 조회·근거용 실행(보고서 조회, 법령 검색, 공고 원문 검색)은 새 `resultId`를 만들지 않는다.

## 8. 결정 정리

### 8.1 합의가 필요한 것

React·Spring 코드가 이 모양에 맞춰 만들어지므로, 나중에 바꾸면 상대 쪽 코드도 바뀐다. 리뷰는 이 표만 보면 된다.

| 항목 | 내용 | 상태 | 담당 | 절 |
| --- | --- | --- | --- | --- |
| card 이벤트 필드 | `componentId`·`type`·`resultId`·`schemaVersion`·`props`·`supersedes` + `fallbackText` 추가 (API 명세 변경). 입력 카드도 `fallbackText`를 채움(NOT NULL) | 확인 중 | 현식·용현 | 6.1 |
| 카드 그리는 방식과 목록 | generative UI(등록 카드 registry), 입력 4종 + 결과 6종. 주거비 비교 카드는 탭 전용 | 정함 (용현 리뷰) | 용현 | 6·6.2 |
| 입력 카드 `action` | `conditions.update`(보낸 필드만 병합, `null`이면 삭제), `policy.whatif` 2개 | 정함 | 용현·혜빈 | 3.2 |
| 지난 입력 카드 | 가장 최근 AI 답변의 입력 카드와 조건 완화 버튼만 활성, 나머지는 읽기 전용. RiskReviewCard는 같은 AI 메시지에 결과 카드가 있으면 읽기 전용, 없으면 입력 상태(OCR·위험분석 설계서 2.4절) | 정함 (화영·혜빈 리뷰) | 용현·화영·혜빈 | 6.3 |
| 조건 완화 버튼 값 | Card Adapter가 ToolResult로 만들어 `props`에 넣음. LLM이 만들지 않음 | 정함 (혜빈 리뷰) | 혜빈 | 6.3 |
| RiskReviewCard `props` | `documentId`(처음 보낼 때 `null`)·`status`·`expiresAt`만. 추출값은 `GET /ai/v1/documents/{documentId}`로 조회 | 정함 (화영 리뷰) | 화영·용현 | 6.2·6.3 |
| `error.partial` | boolean. 이 턴의 카드·부분 답변이 저장됐는지 | 정함 | 용현 | 4.3 |
| 카드 제출과 질문 횟수 | 카드 제출·조건 완화 버튼도 질문 횟수에 넣는다(API 명세 그대로) | 정함 (용현 리뷰) | 현식·용현 | 3.1 |

### 8.2 P0 기본값

> 소민·현식이 구현하면서 조정한다. 바뀌면 이 문서만 고치고 따로 리뷰를 받지 않는다.

| 항목 | 기본값 | 절 |
| --- | --- | --- |
| 같은 `clientMessageId` 재요청 | 처음과 같은 202. 사용량을 다시 세지 않고 AI도 다시 실행하지 않음. 이벤트가 없으면 503 | 3.1 |
| 완료 보고가 outbox로 넘어갈 때 | SSE는 바로 `error`. 재처리가 성공해도 `done`은 보내지 않음 | 5.1 |
| 프로필 저장 확인 | 응답은 대화에 저장하지 않음. 회원만, 같은 항목은 한 번만 물음 | 6.3 |

## 9. 변경 이력

| 변경일 | 버전 | 변경 내용 | 작성자 / 승인자 |
| --- | --- | --- | --- |
| 2026-12-17 | v1.0 | 초안. 시스템 구성도 v2.2의 3절(채팅 턴 시퀀스)·5절(SSE·실패 처리)을 옮기고, 에이전트 답변 형식 초안(12/15)을 API 명세 v2.0 기준으로 고쳐 합침. generative UI 방식(6절) 명시, 확인 항목 중 중복 요청·`error.partial`·outbox 종료·`action`·입력 카드 규칙 방향을 정함(API 변경이 필요한 `fallbackText`는 현식·용현 협의로 남김) | 소민 / 미승인 |
| 2026-12-17 | v1.0 | 리뷰 반영: 8절을 '합의가 필요한 것'과 'P0 기본값'으로 나눔. 카드 제출도 질문 횟수에 넣고, HousingCostCompareCard는 탭 전용으로 정함(용현). jipge-ai 카드 type 표기 통일 완료. RiskReviewCard는 `props`에 등기부 값을 넣지 않고, 서류가 만료 전·분석 전이면 계속 활성으로 정함(화영) | 소민 / 미승인 |
| 2026-12-18 | v1.0 | 리뷰 반영: 인증을 세션 확인(`auth:session:{sid}`, 401 `SESSION_EXPIRED`)으로 바꾸고 입력 카드도 `fallbackText`를 채움(현식). 지역추천 카드 내용에 관리비 미포함 시세·전환율 비교 추가, 조건 완화 버튼 값은 Card Adapter가 만들고 지난 카드의 버튼은 잠금(혜빈). 보고서 질문의 법령 근거는 답변 본문 인용으로 명시 | 소민 / 미승인 |
| 2026-12-18 | v1.0 | 기준 문서인 API 명세서·테이블 정의서가 v2.1로 바뀌어 링크와 표기를 v2.1로 변경(내용 변경 없음) | 현식 / 미승인 |
| 2026-12-22 | v1.0 | ConditionInputCard 내용에 거래 유형(전세·월세, `conditions.housing.rentTypes`) 추가. 상태 설계서 3.2절과 맞춤 | 소민 / 미승인 |
| 2026-12-24 | v1.0 | RiskReviewCard 활성 규칙을 서류 상태 조회에서 결과 카드 유무로 바꾸고(6.3절, 8절), `props.documentId`가 처음에는 `null`임을 적음(6.2절). OCR·위험분석 설계서 2.4·2.5절(docs#57) 반영 | 소민 / 미승인 |
| 2026-12-31 | v1.0 | 같은 `clientMessageId` 재전송이면 AI를 다시 실행하지 않고, 이벤트가 없으면 503으로 응답하는 규칙 추가. Spring 턴 접수 응답의 `replayed`로 구분(3.1절, 8.2절, jipge-ai #137) | 소민 / 미승인 |
| 2027-01-02 | v1.0 | 4.1절 예시와 4.2절: 카드를 답변 `token`보다 먼저 보내던 순서를 `token` 뒤, `done` 앞으로 변경. 실패한 턴의 카드 전송 규칙 추가. 사용자가 답변 글을 먼저 읽고 카드를 보게 하기 위함 | 소민 / 미승인 |
