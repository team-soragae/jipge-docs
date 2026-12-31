# 집게 외부 API 목록 v1.0 (초안)

- 작성일: 2026-12-29
- 상태: 초안
- 기준 문서: [개발환경 v2.0](집게-개발환경-v2.0.md), [요구사항 v2.1](../requirements/집게-요구사항-정의서-v2.1.md), jipge-infra `ENV.md`·`docker-compose.prod.yml`, 각 레포 `.env.example`
- 관련 요구사항: NFR-021(비밀값 관리), NFR-035(외부 API 장애 대응), D-07(구글 로그인), D-27(전환율 기준 금리)
- 담당: 나혜빈 (각 API의 사용 담당은 표의 "담당" 칸)

집게가 부르는 외부 API를 한곳에 모은다. 키 **값**은 적지 않는다. 키는 개발용은 각자 `.env`, 운영용은 서버 `jipge-infra/.env`에만 둔다(NFR-021). 이 문서에는 변수 **이름**과 어디서 쓰는지만 적는다.

## 1. 한눈에 보기

| # | API | 제공처 | 담당 | 언제 부르나 | 키 변수 (레포) | 상태 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 구글 OAuth (OpenID Connect) | Google Cloud | 현식 | 로그인할 때 | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` (backend) | 사용 중 |
| 2 | LLM (Claude) | Anthropic | 소민 | - | `ANTHROPIC_API_KEY` (ai) | 후보, 연결 안 함 |
| 3 | LLM (GPT) | OpenAI | 소민 | - | `OPENAI_API_KEY` (ai) | 후보, 연결 안 함 |
| 4 | LLM (Gemini `gemini-3.5-flash-lite`) | Google AI | 소민 | 채팅 질문의 의도·조건 추출 (답변 생성에는 쓰지 않음) | `AGENT_GOOGLE_API_KEY` (ai) | 연결 중 (jipge-ai #141) |
| 5 | 임베딩 `gemini-embedding-001` | Google AI | 화영 | 법령 조항 검색(질문 임베딩), 법령 데이터 만들 때 | `CONTRACT_GOOGLE_API_KEY` (ai) | 사용 중 |
| 6 | 임베딩 `gemini-embedding-001` (1536차원) | Google AI | 용현 | 정책 공고 검색(질문 임베딩), 공고 데이터 만들 때 | `POLICY_GOOGLE_API_KEY` (ai) | 사용 중 |
| 7 | 국토교통부 전월세 실거래가 (아파트·연립다세대·오피스텔·단독다가구) | 공공데이터포털 | 혜빈 | 데이터 갱신 배치 | `HOUSING_DATA_GO_KR_API_KEY` (ai) | 사용 중 |
| 8 | 국토교통부 매매 실거래가 (같은 4종) | 공공데이터포털 | 혜빈 (조회: 화영) | 데이터 갱신 배치 | `HOUSING_DATA_GO_KR_API_KEY` (ai) | 사용 중 |
| 9 | 서울시 버스 노선정보조회 | 공공데이터포털 (서울시) | 혜빈 | 데이터 갱신 배치 (통근 시간) | `HOUSING_DATA_GO_KR_API_KEY` (ai) | 사용 중 |
| 10 | 한국은행 ECOS 통계 (예금은행 정기예금 가중평균금리) | 한국은행 | 혜빈 | 데이터 갱신 배치 (전세·월세 비교 금리) | `HOUSING_ECOS_API_KEY` (ai) | 사용 중 |
| 11 | 도로명주소 검색 | 행정안전부 (juso.go.kr) | 화영 | 위험분석 (주소 → 법정동코드·지번) | `CONTRACT_ADDR_API_KEY` (ai) | 사용 중 |
| 12 | 건축물대장 (건축HUB) | 공공데이터포털 (국토교통부) | 화영 | 위험분석 (건물 용도·위반건축물) | `CONTRACT_DATA_GO_KR_API_KEY` (ai) | 사용 중 |
| 13 | 카카오맵 JavaScript SDK | 카카오 | 혜빈 (지도 화면: 용현) | 브라우저에서 지도 표시 | `VITE_KAKAO_MAP_KEY` (frontend) | 사용 중 |
| 14 | 이미지 OCR | 미정 (네이버 CLOVA OCR 유력) | 화영 | 위험분석 (스캔 PDF·사진일 때만) | 미정 | `[화영님 확인 필요]` ai #60, 지금은 목업 |

API가 아닌 것:
- **지하철 노선·역**: 공개 파일 데이터를 받아 DB에 넣는다(통근 시간 계산). 실행 중에는 부르지 않는다.
- **국가법령정보센터**: 법령 원문을 파일(`law_chunks.json`)로 저장해 쓰고, 카드에는 원문 링크(`law.go.kr`)만 보여 준다. API로 부르지 않는다.
- **정책 공고 원문 (SH·LH·서울주거포털·복지로)**: 공고를 어떻게 모을지는 ai #52에서 정한다. `[용현님 확인 필요]`

## 2. 키 관리

| 구분 | 어디에 두나 | 비고 |
| --- | --- | --- |
| 개발용 키 | 각자 레포의 `.env` (커밋 금지) | 개발용 키는 카톡 공지사항 댓글로만 공유(관리: 혜빈) |
| 운영용 키 | 서버 `jipge-infra/.env`에만 | 변수 목록과 설명은 jipge-infra `ENV.md`. 값은 어디에도 적지 않는다 |
| 개발·운영 분리 | 개발용과 운영용은 다른 값 | LLM 키 3개, 구글 OAuth는 운영용을 따로 발급했다 (12/29) |

키별 메모:
- **공공데이터포털 키는 계정당 하나**다. 서버 `.env`에는 `DATA_GO_KR_API_KEY` 하나만 두고, compose가 ai의 `HOUSING_DATA_GO_KR_API_KEY`·`CONTRACT_DATA_GO_KR_API_KEY`에 같은 값을 넘긴다. 쓰는 API(7·8·9·12번)는 모두 그 계정에서 활용신청한다.
- **Gemini 키는 도메인마다 이름을 나눈다**(jipge-ai #160): `AGENT_GOOGLE_API_KEY`(4번), `CONTRACT_GOOGLE_API_KEY`(5번), `POLICY_GOOGLE_API_KEY`(6번), `HOUSING_GOOGLE_API_KEY`(지역추천, 아직 쓰는 코드 없음). 기능별 사용량을 따로 보려고 테스트 기간에는 키를 도메인마다 따로 발급한다. 개발 중에는 같은 키를 여러 이름에 넣어도 된다. 예전 공용 이름 `GOOGLE_API_KEY`는 모든 코드가 새 이름으로 바뀌면 지운다.
- **`OPENAI_API_KEY`**는 GPT(3번, 지금은 연결 안 함)만 쓴다.
- **카카오맵 키는 브라우저에 공개된다**(JavaScript 키). 그래서 비밀이 아니고, 대신 카카오 개발자 콘솔에 우리 도메인(`localhost`, `https://jipge.kro.kr`)만 등록해 다른 사이트에서 못 쓰게 막는다. 무료 사용량은 계정당 앱 하나에만 주어져서 개발·운영이 같은 앱("Jipge")을 쓴다.
- **구글 OAuth 운영용**은 별도 프로젝트(`jipge-prod`)에 있다. 리디렉션 URI는 `https://jipge.kro.kr/api/v1/auth/oauth2/callback/google`, 범위는 openid·profile·email이다.
- frontend 이미지를 GitHub Actions에서 빌드하게 되면 `VITE_KAKAO_MAP_KEY`를 jipge-frontend 레포 Secret에 넣는다(이미지 배포 준비).

## 3. 장애 대응 (NFR-035)

외부 API는 10초 타임아웃 후 1회 재시도하고, 실패하면 저장된 데이터로 대체하고 기준일을 보여 준다. 공통 클라이언트를 두지 않고 도메인마다 적용한다(WBS 12/22 조정).

| API | 실패하면 | 현재 코드 |
| --- | --- | --- |
| 7·8·9·10 (배치용) | 배치만 실패하고 서비스는 DB에 저장된 지난 데이터로 계속 동작한다. 적재·집계 단계의 성공·실패는 `data_sync_logs`에 남는다 | 타임아웃 10초 |
| 11·12 (위험분석) | 그 확인 항목만 "확인 불가"(`UNKNOWN`)로 안내한다 | 타임아웃 10초, 1회 재시도 |
| 5 (법령 임베딩) | 법령 근거 검색만 실패한다 | 타임아웃 30초, 제한 초과 시 15·30·60초 기다렸다 다시 시도 |
| 4 (Gemini 의도·조건 추출) | 키워드로 의도를 분류하고 답변을 계속한다 | 타임아웃 10초, 재시도 없음 (jipge-ai #141) |
| 1 (구글 OAuth) | 로그인을 할 수 없다. 이미 로그인한 사용자는 세션이 끝날 때까지 쓸 수 있다 | - |

## 4. 사용량·한도

한도와 요금은 제공처 콘솔에서 확인한다. 이 문서에는 숫자를 적지 않는다(바뀔 수 있고, 계정 등급마다 다르다).

| 제공처 | 확인할 곳 | 주의할 점 |
| --- | --- | --- |
| 공공데이터포털 | 마이페이지 → 활용신청 현황 | API마다 하루 호출 한도가 있다. 배치는 하루 한도 안에서 나눠 받는다 |
| 한국은행 ECOS | ECOS Open API 인증키 관리 | - |
| Anthropic·OpenAI | 각 콘솔의 사용량·결제 | 선불 크레딧이 떨어지면 그 모델을 쓰는 기능만 멈춘다 |
| Google AI (Gemini) | Google Cloud 콘솔 → 결제·할당량 | 결제 계정이 없는 프로젝트는 무료 등급이라 분당 요청 수가 낮다 |
| 카카오 | 카카오 개발자 콘솔 → 앱 → 쿼터 | 무료 사용량은 계정당 앱 하나 |

외부 테스트(사용자 약 25명) 기간에는 LLM과 Gemini 한도를 먼저 확인한다.

## 5. 변경 이력

| 변경일 | 버전 | 변경 내용 | 작성자 / 승인자 |
| --- | --- | --- | --- |
| 2026-12-29 | v1.0 | 초안: 레포 코드·`.env.example`·infra `ENV.md` 기준으로 외부 API 14개, 키 관리, 장애 대응, 한도 확인 위치 정리. OCR(화영)·공고 수집(용현)은 확인 필요로 표시 (#82) | 혜빈 / - |
| 2026-12-31 | v1.0 | LLM(2~4번)을 jipge-ai #141 기준으로 고침: Gemini는 의도·조건 추출에만 쓰고 Claude·GPT는 후보로 연결 안 함, 장애 대응은 키워드 분류로 계속 (소민 리뷰, #82) | 혜빈 / - |
| 2026-12-31 | v1.0 | Gemini 키를 도메인별 이름으로 나눔(4번 `AGENT_`, 5번 `CONTRACT_`, 6번 `POLICY_GOOGLE_API_KEY`, jipge-ai #160). 6번 공고 임베딩을 OpenAI에서 Gemini `gemini-embedding-001`(1536차원)로 고침(jipge-ai #158) | 용현 / - |
