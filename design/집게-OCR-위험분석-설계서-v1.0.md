# 집게 OCR·위험분석 설계서 v1.0 (초안)

- 작성일: 2026-12-17
- 상태: 초안
- 기준 문서: [요구사항 v2.1](../requirements/집게-요구사항-정의서-v2.1.md), [정책정의서 v2.1](../requirements/집게-정책정의서-v2.1.md), [API 명세 v2.1](집게-API-명세서-v2.1.md), [테이블 정의서 v2.1](집게-테이블-정의서-v2.1.md)
- 관련 요구사항: REQ-039~046, NFR-004·005·017·018·031, D-03·19~24·34·42
- 관련 Issue: #18 (핵심 산출물 #8)
- 담당: 화영 (협업: 혜빈 - 매매 시세, 소민 - Agent·카드, 현식 - API·이력)

> 이 문서는 등기부등본 업로드부터 OCR 추출, 사용자 확인, 위험 판정, 보고서·결과 카드까지 위험분석 기능의 처리 규칙을 정한다. API 경로와 테이블은 API 명세·테이블 정의서가 우선하며, 이 문서는 새 엔드포인트나 테이블을 만들지 않는다.
>
> 표기: **[기존]** 상위 문서에 이미 있는 내용 / **[제안]** 이 문서가 제안하는 규칙 / **[확인]** 담당자 확인이 필요한 것

## 한눈에 보기

| 주제 | 핵심 규칙 | 절 |
| --- | --- | --- |
| 흐름 | 업로드 → 추출 → 사용자 확인·수정 → "분석 진행" 버튼 → 판정 → 보고서·이력 저장 → 원본 삭제 | 2 |
| 추출 | PDF 텍스트(pdfplumber) 먼저, 없거나 부족하면 외부 OCR로 보완 | 3 |
| 추출 항목 | D-21의 14개 항목. 필수는 발급일·주소·소유자. "해당 없음"도 값 | 4 |
| 말소 사항 | 말소 기재 문구 매칭(기본) + 취소선 검출(보조). 제외한 항목은 사용자에게 보여 줌 | 4.3 |
| 판정 | 항목 9개를 3단계로 판정. 보증금 비율은 70% / 80% 기준 | 7 |
| 결과 | 전체 등급 `NO_SIGNAL` / `CHECK_NEEDED` / `SIGNAL`. 항목은 여기에 `UNKNOWN` 추가. "안전" 미사용 | 7.3 |
| 카드 | RiskReviewCard는 `documentId`만, RiskReportCard는 마스킹된 결과 요약 | 9 |
| 보관 | 원본·확인 전 추출값은 임시 저장소에만(최대 1시간). DB에는 확인값·보고서만, 이름 마스킹 | 11 |

남은 결정은 [13절](#13-확인-필요-항목)에 모았다.

## 1. 범위

업로드부터 OCR 추출, 사용자 확인, 위험 판정, 보고서·결과 카드까지를 다룬다. API 형식은 API 명세, 테이블은 테이블 정의서, 권한·폐기 전체 정책은 보안·개인정보 정책서를 따른다.

## 2. 전체 흐름

```mermaid
flowchart LR
    U["B1. 업로드<br/>POST documents"] --> O["B2. 추출<br/>PDF 텍스트 → OCR 보완"]
    O --> C["B3. 사용자 확인·수정<br/>GET / PUT fields"]
    C --> G{"B4. 분석 진행 버튼<br/>필수 항목 확인"}
    G -->|충족| A["B5. 위험 판정"]
    G -->|누락| C
    A --> S["B6. 보고서·이력 저장"]
    A --> X["B7. 원본·임시값 즉시 삭제"]
```

- [기존] 위험분석 실행은 Agent Tool이 아니다. 채팅에서 분석 승인을 건너뛸 수 없다(REQ-042).
- [기존] 회원만 사용한다. 비회원은 로그인 안내 후 원래 화면으로 돌아온다(NFR-002).

### 2.1 서류 상태 [제안]

`GET /ai/v1/documents/{documentId}`의 `status` 값이다.

| status | 의미 | 다음 상태 |
| --- | --- | --- |
| `EXTRACTING` | 업로드 완료, 추출 중 | `REVIEW`, `FAILED` |
| `REVIEW` | 추출 완료. 사용자 확인·수정 대기(일부 인식 실패 포함) | `ANALYZING`, `CANCELLED`, `EXPIRED` |
| `ANALYZING` | "분석 진행" 후 판정 중 | `ANALYZED`, `FAILED` |
| `ANALYZED` | 판정·저장 완료. 원본 삭제됨 | - |
| `FAILED` | 등기부 아님, 전체 판독 실패, 분석 실패. 원본 삭제됨 | - |
| `CANCELLED` | 사용자 취소(`DELETE`). 원본·추출값 삭제됨 | - |
| `EXPIRED` | 업로드 후 1시간 경과. 삭제됨. 이후 조회는 410 | - |

- [제안] 추출은 업로드 응답(202) 뒤에 따로 돌기 때문에, "등기부 아님"·"판독 실패"는 업로드 요청의 422로 돌려줄 수 없다. 화면이 `GET`으로 조회할 때 `status = FAILED`와 이유 코드(`NOT_REGISTRY_DOCUMENT`, `OCR_FAILED`, `RISK_ANALYSIS_FAILED`)로 알린다. [확인] API 명세의 422 표기를 이렇게 바꿀지(현식).

## 3. 추출 처리 방식

### 3.1 처리 순서 [제안]

1. PDF는 텍스트 레이어를 먼저 읽는다(1차: pdfplumber).
2. 텍스트 레이어가 없거나(스캔 PDF, JPG, PNG) 필수 항목을 못 읽으면 이미지 OCR로 보완한다(외부 OCR. 네이버 CLOVA OCR 유력).
3. 추출한 값은 형식 검증 후 사용자에게 보여 주고, 사용자가 확인·수정한다(REQ-041).

- [확인] OCR 서비스는 간단한 비교 테스트 후 확정해 개발환경 문서 OCR 항목에 적는다(화영).
- [기존] 외부 OCR은 입력 데이터를 학습에 쓰지 않고 보관하지 않는 서비스만 쓴다. 이 사실은 개인정보 처리방침에 알린다(D-23). 원본 이미지는 LLM에 보내지 않는다(NFR-031).

### 3.2 문서 확인 [기존]

- 첫 페이지에서 문서 제목 "등기사항전부증명서"가 확인되지 않으면 등기부가 아니라고 안내하고 원본을 즉시 삭제한다(D-20).
- [제안] "(말소사항 포함)"본과 "(현재 유효사항)"본을 모두 인정한다. 현재 유효사항본은 말소 사항이 없으므로 4.3절 처리를 건너뛴다.

## 4. 추출 스키마

### 4.1 추출 항목 [기존]

D-21과 정책정의서 8절의 항목이다. key는 API `fields[].key` 값이다.

| 구역 | key | 항목 | 형식 | 필수 |
| --- | --- | --- | --- | --- |
| 기본 | `issuedDate` | 발급일 | `YYYY-MM-DD` | 예 |
| 기본 | `uniqueNo` | 부동산 고유번호 | `0000-0000-000000` | 아니요 |
| 표제부 | `address` | 주소(동·호수) | 문자열 | 예 |
| 표제부 | `buildingUse` | 건물 용도 | 문자열(예: 아파트, 다세대주택) | 아니요 |
| 표제부 | `exclusiveArea` | 전용면적(단독·다가구는 연면적, 7.1절) | ㎡, 소수 둘째 자리 | 아니요 |
| 갑구 | `owners` | 소유자 | 목록 | 예 |
| 갑구 | `provisionalSeizures` | 가압류 | 목록 | 아니요 |
| 갑구 | `seizures` | 압류 | 목록 | 아니요 |
| 갑구 | `auctions` | 경매개시결정 | 목록 | 아니요 |
| 갑구 | `trusts` | 신탁 | 목록 | 아니요 |
| 갑구 | `provisionalRegistrations` | 가등기 | 목록 | 아니요 |
| 을구 | `mortgages` | 근저당(채권최고액·근저당권자) | 목록 | 아니요 |
| 을구 | `jeonseRights` | 전세권 | 목록 | 아니요 |
| 을구 | `leaseRegistrations` | 임차권등기 | 목록 | 아니요 |

목록 항목의 원소:

| 필드 | 형식 | 대상 |
| --- | --- | --- |
| `rankNo` | 문자열(예: `3`, `3-1`) | 전체 |
| `registeredAt` | `YYYY-MM-DD`(접수일) | 전체 |
| `holder` | 권리자 이름 | 전체(소유자는 소유자 이름) |
| `holderType` | `PERSON` / `CORPORATION` | 전체. 11.2절 마스킹에 사용 |
| `maxClaimKrw` | 원 | `mortgages`만 |

### 4.2 필드 응답 형식 [제안]

확인 화면이 `GET /ai/v1/documents/{documentId}`로 추출값을 받을 때, `fields[]` 목록의 항목 하나가 아래 모양이다. 4.1절 항목마다 하나씩 온다. 예: 근저당 1건이 있는 경우.

```json
{
  "key": "mortgages",
  "value": [
    {
      "rankNo": "1",
      "registeredAt": "2021-03-02",
      "holder": "○○은행",
      "holderType": "CORPORATION",
      "maxClaimKrw": 240000000
    }
  ],
  "source": "PDF_TEXT",
  "status": "EXTRACTED"
}
```

| 필드 | 값 | 설명 |
| --- | --- | --- |
| `source` | `PDF_TEXT` / `OCR` / `USER` | 값을 어디서 얻었는지 |
| `status` | `EXTRACTED` / `EMPTY` / `EDITED` | `EMPTY`는 읽지 못함, `EDITED`는 사용자가 고침 |

- [기존] "해당 없음"도 값으로 인정한다. 목록 항목에서 **빈 목록 + `EXTRACTED`는 "해당 없음"**, **`EMPTY`는 "읽지 못함"**으로 구분한다. 판정에서 `EMPTY`인 선택 항목은 해당 없음으로 보지 않고, 사용자에게 입력을 요청한다.
- [제안] 분석 이력의 `confirmed_data`에는 사용자가 고친 항목 목록(`editedKeys`)을 함께 남겨, 보고서가 "사용자 확인값 기준"임을 알 수 있게 한다.

### 4.3 말소 사항 처리 [제안]

말소된 사항은 유효 항목으로 추출하지 않는다(D-21). 두 방식을 함께 쓴다.

| 순서 | 방식 | 내용 | 결과 |
| --- | --- | --- | --- |
| 1 (기본) | 말소 기재 문구 매칭 | 등기목적 칸의 "○번근저당권설정등기말소", "○번가압류등기말소" 같은 말소 등기를 읽어 가리키는 순위번호를 말소 목록에 넣는다. 부기등기(예: `3-1`)는 주등기 번호에 묶는다 | 해당 순위번호 항목 제외 확정 |
| 2 (보조) | 취소선 검출 | PDF는 텍스트 위를 지나는 선(빨간 실선) 객체를, 이미지는 행 위의 가로 빨간 선을 찾는다 | 1에서 못 찾은 말소 후보 |

- 1과 2의 결과가 같으면 제외한다.
- 2에서만 말소로 검출된 항목도 제외하되, `warnings[]`에 "말소로 판단해 제외한 항목"으로 순위번호와 등기목적을 보여 준다. 사용자가 원본과 대조해 되살릴 수 있다.
- 이유: 유효한 근저당·압류를 말소로 잘못 빼면 위험을 놓친다. 잘못 뺀 항목은 반드시 사용자 눈에 보이게 한다.
- 현재 유효사항본(3.2절)은 이 처리를 건너뛴다.

## 5. 실패 처리

- [기존] 처리 방식과 안내 문구는 D-20, API 명세 오류 코드, 정책정의서 13절을 그대로 따른다(등기부 아님, 전체·일부 판독 실패, 필수 항목 누락, 발급 1개월 초과, 1시간 만료, 시세 없음, 분석 실패).
- [제안] "전체 판독 실패"는 문서 제목은 확인됐지만 필수 항목 3개(발급일·주소·소유자)를 모두 읽지 못한 경우다. 하나라도 읽었으면 일부 인식 실패로 보고 빈칸 입력을 안내한다.
- [제안] 분석 실패(`RISK_ANALYSIS_FAILED`)도 원본을 삭제한다. 정책정의서 문구: "분석을 완료하지 못했습니다. 잠시 후 다시 시도해주세요."

## 6. 확인·수정과 분석 승인

- [기존] 사용자는 원본과 비교하며 항목별 입력 UI에서 값을 고친다. 채팅으로 값을 말하면 입력 UI에서 고치도록 안내한다(REQ-041).
- [기존] 발급일·주소·소유자가 비어 있으면 "분석 진행" 버튼을 비활성화한다. 서버도 다시 검사해 422를 돌려준다(REQ-042).
- [기존] 분석은 사용자가 최종 확인한 값으로 한다.
- [제안] 시세가 없으면 "분석 진행" 전에 매매가 입력칸을 보여 준다. 입력하면 `salePriceOverride`로 보내고, 비워 두면 보증금 비율 항목을 `UNKNOWN`으로 둔다.
- [제안] 채팅 화면의 RiskReviewCard는 `props`에 `{ documentId, status, expiresAt }`만 넣고, 추출값은 카드를 열 때 `GET /ai/v1/documents/{documentId}`로 가져온다. 카드 `props`는 `ui_components`와 이벤트 스트림에 남기 때문에, 확인 전 추출값을 넣으면 1시간 삭제 규칙을 지킬 수 없다.
- [제안] RiskReviewCard는 "가장 최근 AI 답변의 입력 카드만 활성"(Agent 인터페이스 명세 6.3) 규칙의 예외로, 서류가 `REVIEW` 상태이고 만료 전이면 활성화한다.

## 7. 위험 판정 규칙

### 7.1 매매 시세 산정 [제안]

정책정의서 8절("같은 건물 또는 인근 같은 유형의 매매 실거래 중앙값")과 테이블 정의서 `sale_transactions`를 따른다. 시세는 혜빈 배치가 적재하고 위험분석은 조회만 한다(D-22-1).

| 순서 | 기준 | 조건 | `salePrice.basis` |
| --- | --- | --- | --- |
| 1 | 같은 건물·같은 유형(`bjd_code` + `jibun` + `building_type`) 최근 2년 매매 | 1건 이상 | `TRADE_MEDIAN` |
| 2 | 같은 법정동·같은 유형(`building_type`) 최근 2년 매매 | 3건 이상 | `TRADE_MEDIAN` |
| 3 | 사용자 입력 매매가 | `salePriceOverride` 있음 | `USER_INPUT` |
| 4 | 없음 | - | `UNAVAILABLE` |

- 1단계에 유형을 넣는 이유: 주상복합은 한 지번에 아파트와 오피스텔이 함께 있어, 유형을 빼면 ㎡당 가격이 섞인다.
- 면적 차이를 보정하기 위해 ㎡당 거래가 중앙값에 대상 전용면적(`exclusiveArea`)을 곱한다. 전용면적이 없으면 거래가 중앙값을 그대로 쓴다.
- 사용자가 매매가를 입력하면 1·2보다 우선한다.
- 주소는 업로드 때 쓰는 주소 검색 API 결과의 법정동코드(10자리)·지번으로 `sale_transactions`를 찾는다.
- 지번은 시세 표와 같은 모양인 `본번-부번`(예: `123-4`)으로 맞춘다. 부번이 없거나 0이면 본번만 쓴다(예: `123`). 산 지번이면 앞에 `산`을 붙인다(예: `산69-1`). 시세 표는 국토부 실거래 원본의 지번을 그대로 저장한다(jipge-ai `app/domains/housing/README.md` 4절).
- 시세 표의 거래가(`price_manwon`)는 만원 단위라 원으로 바꿔 계산한다. 계약 해제·직거래·토지임대부 거래는 수집 단계에서 이미 빠져 있다.
- 등기부 건물 용도는 `building_type`에 아래처럼 대응시킨다. 시세 표의 유형은 국토부 실거래 API 4종(아파트, 연립다세대, 오피스텔, 단독/다가구)을 그대로 따른다. 대응하지 않는 용도(근린생활시설 등)는 2단계를 건너뛴다.

| 등기부 `buildingUse` | `building_type` |
| --- | --- |
| 아파트 | `APT` |
| 연립주택, 다세대주택 | `ROW_HOUSE` |
| 오피스텔 | `OFFICETEL` |
| 단독주택, 다가구주택 | `DETACHED` |

- 단독·다가구(`DETACHED`)는 원본에서 지번이 가려져 시세 표에 지번이 없다. 그래서 1단계(같은 건물)를 건너뛰고 2단계(같은 동 중앙값)부터 쓴다. 시세 표의 면적도 연면적(건물 전체)이라, 단독·다가구 등기부는 표제부의 연면적을 `exclusiveArea`로 추출해 곱한다.
- 다가구주택은 다른 세입자의 보증금이 등기부에 나오지 않아 비율이 실제보다 낮게 나올 수 있다. 보고서의 "등기부만으로 확인할 수 없는 항목"(선순위 임차인)으로 안내한다.

### 7.2 항목별 판정표 [제안]

| code | 입력 | 조건 | 결과 | reasonCode | 권장 확인 조치(actionKey) |
| --- | --- | --- | --- | --- | --- |
| `AUCTION` | `auctions` | 1건 이상 | `SIGNAL` | `CONTRACT_AUCTION_EXISTS` | `AVOID_OR_EXPERT_CHECK` |
| `SEIZURE` | `seizures` | 1건 이상 | `SIGNAL` | `CONTRACT_SEIZURE_EXISTS` | `CHECK_CANCELLATION_BEFORE_CONTRACT` |
| `PROVISIONAL_SEIZURE` | `provisionalSeizures` | 1건 이상 | `SIGNAL` | `CONTRACT_PROVISIONAL_SEIZURE_EXISTS` | `CHECK_CANCELLATION_BEFORE_CONTRACT` |
| `PROVISIONAL_REGISTRATION` | `provisionalRegistrations` | 1건 이상 | `SIGNAL` | `CONTRACT_PROVISIONAL_REGISTRATION_EXISTS` | `CHECK_OWNERSHIP_TRANSFER_RISK` |
| `LEASE_REGISTRATION` | `leaseRegistrations` | 1건 이상 | `SIGNAL` | `CONTRACT_LEASE_REGISTRATION_EXISTS` | `CHECK_PREVIOUS_DEPOSIT_RETURN` |
| `TRUST` | `trusts` | 1건 이상 | `CHECK_NEEDED` | `CONTRACT_TRUST_EXISTS` | `CHECK_TRUST_CONSENT` |
| `MORTGAGE` | `mortgages` | 1건 이상 | `CHECK_NEEDED` | `CONTRACT_MORTGAGE_EXISTS` | `CHECK_MORTGAGE_BALANCE` |
| `JEONSE_RIGHT` | `jeonseRights` | 1건 이상 | `CHECK_NEEDED` | `CONTRACT_JEONSE_RIGHT_EXISTS` | `CHECK_SENIOR_JEONSE` |
| `DEPOSIT_RATIO` | 채권최고액 합계, 보증금, 시세 | 7.2.1절 | 7.2.1절 | 7.2.1절 | `CHECK_DEPOSIT_RATIO` |

- 각 항목이 0건(해당 없음)이면 `NO_SIGNAL`, reasonCode는 `CONTRACT_<code>_NONE`이다.
- 판정은 규칙 엔진이 한다. LLM은 판정에 관여하지 않는다(NFR-014).

#### 7.2.1 보증금 비율 (`DEPOSIT_RATIO`)

```text
비율(%) = (말소되지 않은 근저당 채권최고액 합계 + 보증금) ÷ 매매 시세 × 100
```

| 비율 | 결과 | reasonCode |
| --- | --- | --- |
| 70% 미만 | `NO_SIGNAL` | `CONTRACT_DEPOSIT_RATIO_LOW` |
| 70% 이상 80% 미만 | `CHECK_NEEDED` | `CONTRACT_DEPOSIT_RATIO_MEDIUM` |
| 80% 이상 | `SIGNAL` | `CONTRACT_DEPOSIT_RATIO_HIGH` |
| 시세 없음(`UNAVAILABLE`) | `UNKNOWN` | `CONTRACT_SALE_PRICE_UNAVAILABLE` |

- 경계는 반올림하지 않은 정확한 값으로 비교한다(예: 79.96%는 80% 미만). 화면에는 소수 첫째 자리까지 표시한다.
- 채권최고액은 실제 대출 잔액보다 크다. 보고서에는 "채권최고액 기준이라 실제 잔액은 더 적을 수 있다"는 안내를 붙인다(`CHECK_MORTGAGE_BALANCE`).
- 전세권·임차권등기의 금액은 D-21 추출 항목이 아니라 비율 계산에 넣지 않는다. 이 항목들은 각자 `CHECK_NEEDED`·`SIGNAL`로 따로 표시된다.

### 7.3 결과 등급과 집계 [제안]

**전체 등급 `RiskLevel`**: 테이블 정의서 `risk_analyses.overall_level`과 같은 값을 쓴다.

| 값 | 화면 문구 |
| --- | --- |
| `NO_SIGNAL` | 위험 신호 없음 |
| `CHECK_NEEDED` | 확인 필요 |
| `SIGNAL` | 위험 신호 있음 |

**항목 결과 `FindingLevel`**: 위 3개에 `UNKNOWN`(확인 불가)을 더한다. `risk_analyses.unknown_count`와 짝을 이룬다.

**집계 규칙** (정책정의서 8절 "시세가 없으면 해당 항목을 판정에서 뺀다")

1. `UNKNOWN` 항목은 전체 등급 계산에서 뺀다.
2. 남은 항목 중 `SIGNAL`이 하나라도 있으면 `SIGNAL`이다.
3. 아니고 `CHECK_NEEDED`가 하나라도 있으면 `CHECK_NEEDED`다.
4. 나머지는 `NO_SIGNAL`이다.

- `UNKNOWN`을 "위험 신호 없음"으로 바꾸지 않는다. 개수는 항상 표시한다.
- "안전"이라는 표현은 문구·카드·답변 어디에도 쓰지 않는다(D-22).
- 화면 문구는 이 표에서만 가져온다. jipge-ai 초안의 `NO_RISK_SIGNAL / NEEDS_REVIEW / RISK_SIGNAL_FOUND`와 예전 `danger / caution / unknown`은 쓰지 않는다.

### 7.4 버전

| 항목 | 형식 | 예 |
| --- | --- | --- |
| `rule_version` | `risk-rules-<연월>-v<번호>` | `risk-rules-2026.12-v1` |
| `data_version` | `sale:<시세 적재일>` 또는 `sale:USER_INPUT` | `sale:2026-12-17` |

판정표나 기준값(70%·80%)을 바꾸면 `rule_version`을 올린다.

### 7.5 판정 테스트 [기존]

정답 입력 기준 판정 테스트를 100% 통과해야 한다(REQ-043, D-42). 최소 아래 경계 사례를 포함한다.

| 사례 | 입력 | 기대 결과 |
| --- | --- | --- |
| 비율 경계 아래 | 비율 69.9% | `DEPOSIT_RATIO = NO_SIGNAL` |
| 비율 경계 | 비율 70.0% | `CHECK_NEEDED` |
| 비율 경계 아래 | 비율 79.9% | `CHECK_NEEDED` |
| 비율 경계 | 비율 80.0% | `SIGNAL` |
| 시세 없음, 다른 항목 없음 | 시세 `UNAVAILABLE`, 갑구·을구 해당 없음 | 전체 `NO_SIGNAL`, `unknown = 1` |
| 말소된 근저당 | 근저당 1건이 말소됨 | `MORTGAGE = NO_SIGNAL`, 비율 계산에서 제외 |
| 경매 + 근저당 | 경매 1건, 근저당 1건 | 전체 `SIGNAL` |
| 신탁만 | 신탁 1건 | 전체 `CHECK_NEEDED` |

## 8. 보고서 템플릿

### 8.1 구성 [제안]

| 순서 | 구역 | 내용 |
| --- | --- | --- |
| 1 | 요약 | 전체 등급, 항목 결과별 개수, 8.2절 요약 문장 |
| 2 | 기본 정보 | 주소, 보증금, 발급일(1개월 초과면 경고), 분석 시각 |
| 3 | 항목별 결과 | 결과 순서: `SIGNAL` → `CHECK_NEEDED` → `UNKNOWN` → `NO_SIGNAL`. 항목마다 결과, 근거(구역·순위번호·접수일·권리자), 권장 확인 조치 |
| 4 | 보증금 비율 | 계산식, 채권최고액 합계, 시세와 시세 기준(같은 건물 / 같은 동 / 사용자 입력 / 확인 불가) |
| 5 | 등기부만으로 확인할 수 없는 항목 | 고정: 선순위 임차인, 국세·지방세 체납, 위반건축물, 집주인 본인 확인(REQ-044) |
| 6 | 고지 | 9.5절 고지 문구 |

- 보고서 상세 화면은 권한을 확인한 본인만 본다. 주소는 원문, 이름은 마스킹 값으로 표시한다(11.2절).

### 8.2 요약 문장 [제안]

| 전체 등급 | 문장 |
| --- | --- |
| `SIGNAL` | 계약 전에 반드시 확인해야 할 위험 신호가 {n}건 있어요. |
| `CHECK_NEEDED` | 위험 신호는 없지만 계약 전에 확인이 필요한 항목이 {m}건 있어요. |
| `NO_SIGNAL` | 등기부에서 위험 신호를 찾지 못했어요. 아래 "등기부만으로 확인할 수 없는 항목"은 따로 확인해 주세요. |

- `unknown > 0`이면 문장 뒤에 "확인하지 못한 항목이 {k}건 있어요."를 붙인다.
- 계약 여부를 단정하지 않는다("계약하세요", "계약하지 마세요" 금지).

## 9. 결과 카드

### 9.1 RiskReviewCard [제안]

| 항목 | 내용 |
| --- | --- |
| `props` | `{ documentId, status, expiresAt }` |
| 값 조회 | 카드를 열 때 `GET /ai/v1/documents/{documentId}` |
| 활성 조건 | `status = REVIEW`이고 만료 전 |
| 만료 | 410이면 "다시 올려 주세요" 안내 |

### 9.2 RiskReportCard Card DTO [제안]

| 항목 | 내용 |
| --- | --- |
| type | `RiskReportCard` |
| schemaVersion | `1` |
| resultId | 위험분석 실행 결과의 `analysis_results.id` |
| 원본 | `analysis_results.output` (`tool = analyze_risk`) |

`props` 필드 (camelCase):

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `overallLevel` | `RiskLevel` | 전체 등급 |
| `counts` | `{ signal, checkNeeded, unknown }` | `risk_analyses`의 개수와 같은 값 |
| `addressMasked` | `str` | 카드용 마스킹 주소(11.2절). 항상 넣는다 |
| `depositKrw` | `int` | 보증금 |
| `issuedDate` | `date` | 발급일 |
| `issuedDateWarning` | `bool` | 발급 1개월 초과 |
| `salePrice` | `{ amountKrw: int \| null, basis }` | `basis`: `TRADE_MEDIAN` / `USER_INPUT` / `UNAVAILABLE` |
| `findings` | `list[{ code, level, reasonCode, evidence[], values?, actionKey? }]` | 7.2절 항목. `evidence`: `{ section, rankNo, registeredAt, holderMasked }` |
| `uncheckedItems` | `list[str]` | `SENIOR_TENANT`, `TAX_ARREARS`, `ILLEGAL_BUILDING`, `OWNER_IDENTITY` |
| `notices` | `list[{ code, text }]` | 9.5절 고지 |
| `analyzedAt` | `datetime` | 분석 완료 시각 |

- 수치·판정은 원본과 100% 같아야 한다(NFR-014). 반올림·단위 변환을 하지 않는다.
- 제외: 부동산 고유번호, 주민등록번호, 주소 원문, 이름 원문, `documentId`, `rule_version`·`data_version`, 기준값 설정.
- `analysis_results.output`은 이름만 마스킹돼 있고 주소는 원문이므로, Card Adapter가 주소를 카드용으로 가린다.

### 9.3 fallbackText 템플릿 [제안]

```text
{시군구} {도로명} 등기부 분석({M/D}): {등급 문구} - 위험 신호 {n}건, 확인 필요 {m}건, 확인 불가 {k}건
예) 마포구 월드컵로 등기부 분석(12/17): 확인 필요 - 위험 신호 0건, 확인 필요 2건, 확인 불가 1건
```

- `recentMessages`를 통해 매 턴 LLM에 들어가므로 건물번호 이하 주소, 이름, 금액, 고유번호를 넣지 않는다.
- 등급 문구는 7.3절 표에서만 가져온다. 0건이어도 세 개수를 모두 적는다.

### 9.4 카드 생성 시점 [제안]

- 결과 카드는 "분석 진행" 실행이 끝날 때 한 번 만든다. `conversationId`가 있으면 그 대화에 붙인다(API 명세 `POST …/analyze`).
- 보고서 질문(`ASK_RISK_REPORT`)에서는 P0 기준으로 카드를 다시 보내지 않고 설명만 한다.
- [제안] 위험분석 작업자(FastAPI)가 `componentId`(`cmp_` + ULID)와 `fallbackText`를 만들어 `POST /internal/v1/runs/complete`의 `components[]`로 보낸다. 보고서는 같은 요청의 `riskAnalysis`로 보낸다(API 명세 v2.1 내부 API 형식 그대로).

### 9.5 고지 문구 [제안]

| code | 문구 | 표시 조건 |
| --- | --- | --- |
| `AI_REFERENCE_ONLY` | AI 답변은 참고용이며 법률·금융 전문 판단을 대신하지 않습니다. | 항상(정책정의서 4절) |
| `REGISTRY_ONLY` | 이 결과는 등기부등본에 적힌 내용만으로 판단한 것입니다. | 항상 |
| `ORIGINAL_NOT_STORED` | 원본 서류는 보관하지 않습니다. | 항상(REQ-046) |
| `ISSUED_DATE_OLD` | 발급한 지 1개월이 지난 등기부예요. 최신 등기부로 확인하는 것을 권장해요. | 발급 1개월 초과 |
| `SALE_PRICE_UNAVAILABLE` | 이 주소의 매매 시세를 찾지 못해 보증금 비율 항목은 판정하지 못했어요. | 시세 없음 |

## 10. 보고서 질문 [제안]

보고서 질문은 `contract_get_report`(보고서 조회)와 `contract_search_law`(법령 검색)를 병렬 실행해 답한다(jipge-ai `docs/agent/task-catalog.md`). 이 절은 그 Tool 명세의 보류 항목을 정한다.

### 10.1 보고서 조회 섹션(`requested_sections` allowlist)

| section | 내용 | 질문 예 |
| --- | --- | --- |
| `SUMMARY` | 전체 등급, 개수, 요약 문장 | "결과가 어때?" |
| `FINDING:<code>` | 해당 항목의 결과·근거·권장 조치 | "근저당이 위험한 거야?" |
| `DEPOSIT_RATIO` | 계산식, 채권최고액 합계, 시세 기준 | "보증금 비율이 왜 이렇게 나왔어?" |
| `UNCHECKED_ITEMS` | 등기부만으로 확인할 수 없는 항목 | "더 확인할 게 있어?" |

- 질문과 맞는 섹션을 찾지 못하면 `SUMMARY`만 보낸다. 전체 보고서를 보내지 않는다(NFR-031).
- LLM에 보내는 주소는 fallbackText 수준(시군구·도로명)이고, 이름은 마스킹 값이다.

### 10.2 법령 검색 범위

| 항목 | 내용 |
| --- | --- |
| 색인 대상 | 주택임대차보호법·시행령, 민법 중 전세권·저당권 규정, 신탁법 중 신탁재산 처분 규정 |
| 출처 | 국가법령정보센터 원문. 법령명·조항·URL·시행일 포함 |
| 검색 개수 | 상위 5개 문단 |
| 일반 법령 질문 | P0에서는 보고서와 관련된 질문만 지원. 무관한 법령 질문은 지원 범위 밖으로 안내 |
| 근거 없음 | 원문 문단이 없으면 근거를 만들지 않고 찾지 못했다고 안내 |

## 11. 저장·폐기·개인정보

### 11.1 위치별 보관 [기존 + 제안]

| 위치 | 담는 것 | 보관 |
| --- | --- | --- |
| 임시 저장소(FastAPI 임시 볼륨) | 원본, 추출값, 사용자 수정값 | 최대 1시간. 분석 완료·실패·취소·만료 시 즉시 삭제(D-19) |
| `analysis_results.output` | 판정 결과 전체 | 이름 마스킹. 주민번호 미저장 |
| `risk_analyses` | 이력 목록용 요약, `confirmed_data` | `address_masked`, 이름 마스킹 |
| 카드 `props`·fallbackText | 9절 | 11.2절 마스킹 |
| LLM 입력 | 질문 관련 섹션만 | 11.2절 마스킹 |
| trace/log | 요청 ID, 보고서 ID, 상태, 시각, 오류 코드 | 보고서 원문·주소·이름 금지(NFR-017) |

- [제안] 임시 저장소 정리는 두 겹으로 한다. 상태 변화 시 즉시 삭제하고, 놓친 파일은 주기 작업(10분마다)이 `expiresAt`이 지난 것을 지운다.

### 11.2 마스킹 규칙 [제안]

**주소**

| 용도 | 남기는 범위 | 예 |
| --- | --- | --- |
| 카드·이력 목록 | 시군구, 도로명, 건물번호, 건물명, 동. 호수는 가림 | `서울 마포구 ○○로 12, ○○아파트 101동 ****호` |
| fallbackText·LLM | 시군구, 도로명(지번 주소면 법정동) | `마포구 월드컵로` |
| 보고서 상세(본인) | 원문 | - |


**이름**

| 대상 | 규칙 | 예 |
| --- | --- | --- |
| 개인 | 첫 글자와 끝 글자만 남김. 2글자는 끝 글자 가림 | `홍길동` → `홍*동`, `김철` → `김*` |
| 법인 | 그대로 | `○○은행` |

- `holderType`을 판단할 수 없으면 개인으로 보고 가린다.
- 주민등록번호는 추출 단계에서 버리고 어디에도 저장하지 않는다.
- 부동산 고유번호는 카드·LLM·로그에 넣지 않는다.

## 12. 평가 [기존]

| 지표 | 목표 | 정의 |
| --- | --- | --- |
| 판정 정확도 | 100% | 정답 입력으로 7.5절 등 판정 테스트를 돌렸을 때 기대 결과와 같은 비율(D-42 코드 로직) |
| 필드 추출 정확도 | ≥ 90% (필수 항목 ≥ 95%) | 평가셋의 정답 필드 중 값이 정확히 일치하는 비율. 목록 항목은 원소(순위번호·접수일·권리자·금액) 단위로 센다 |
| 말소 오추출률 | ≤ 5% | 말소된 사항 중 유효 항목으로 잘못 추출된 비율 |

- [기존] 평가 데이터셋은 50개 이상이다(NFR-018).
- [기존] 저장소가 Public이므로 실제 등기부를 쓰지 않고 합성·비식별 데이터만 쓴다(Git 협업 규칙 1절).
- [제안] 평가셋에는 PDF 텍스트본, 스캔 PDF, 사진을 섞고, 말소 사항이 있는 문서를 20% 이상 넣는다.

## 13. 확인 필요 항목

| 항목 | 담당 | 절 |
| --- | --- | --- |
| OCR 서비스 확정(간단한 비교 테스트 후) | 화영 | 3.1 |
| 추출 실패를 422 대신 `GET`의 `status`로 알리기(API 명세 수정) | 현식 | 2.1 |
| 마스킹 규칙(11.2)을 보안·개인정보 정책서에 반영 | 현식·화영 | 11.2 |

## 14. 변경 이력

| 날짜 | 버전 | 내용 | 작성 |
| --- | --- | --- | --- |
| 2026-12-17 | v1.0 (초안) | 최초 작성 | 화영 |
| 2026-12-21 | v1.0 | 기준 문서인 API 명세서·테이블 정의서가 v2.1로 바뀌어 링크와 표기를 v2.1로 변경(내용 변경 없음) | 현식 |
