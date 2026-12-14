# 🔑 Slot Key (3차, Kotlin)

**회의실과 공유오피스 30분 단위 예약 서비스(Spring Boot, MySQL)를 Java에서 Kotlin으로 전환하면서, 예약, PG 충전, 대기열, Outbox, 알림 영역의 전환과 토스페이먼츠 크레딧 충전의 정합성 및 복구 설계, 알림 이벤트 확장, 테스트 품질 검증을 맡은 프로젝트입니다.**
같은 주문에 승인 요청 2건이 동시에 와도 PG 호출 1회와 충전 1건만 일어나고, HTTP 응답 기준 파일 3개를 일부러 바꾸면 3건 모두 실패하는 것을 확인했고, 2026-10-28 운영 환경에 교체 배포했습니다.

## 👤 담당 역할 및 주요 구현

| 구분 | 구현 내용 | 위치 |
| --- | --- | --- |
| Kotlin 전환 | 예약 본체, PG 충전, 대기열, Outbox, 알림 운영 파일 84개와 Java 테스트 71개 파일을 Kotlin으로 전환. 내부 필수값은 non-null로 두고, 실제로 누락될 수 있는 PG 응답만 어댑터에서 처리 | `reservation`, `credit/pg`, `waitlist`, `outbox`, `notification`, [전환 담당](docs/plans/kotlin-migration/team-guide.md) |
| 전환 안전장치 | 전환 규칙 문서화, ktlint를 Gradle 빌드에 연결, CI에서 테스트 수가 기준선보다 줄면 빌드 실패 | [`kotlin-ktlint.md`](docs/decisions/kotlin-ktlint.md), [`kotlin-test-guardrails.md`](docs/decisions/kotlin-test-guardrails.md) |
| HTTP 계약 고정 | 전환 전 Java 응답을 JSON 기준 파일로 고정하고 Kotlin 결과와 비교. 전체 103개 중 담당 영역 39개 | [`java-kotlin-golden-guide.md`](docs/testing/java-kotlin-golden-guide.md) |
| PG 크레딧 충전 | 토스페이먼츠 sandbox 연동. 주문 생성 → 승인(DB 1 → PG → DB 2) → 조회 복구 스케줄러 → 웹훅 처리 | [`pg-charge.md`](docs/decisions/pg-charge.md), `credit/pg`, `credit/scheduler`, `credit/webhook` |
| 알림 이벤트 확장 | 빈자리 알림 하나뿐이던 Outbox + Kafka 경로에 강제 취소, 크레딧 지급, 문의 답변, 문의 등록 알림 4종 추가 (토픽 `notification-events`, Flyway V27) | [`notification-events.md`](docs/decisions/notification-events.md), `outbox`, `notification` |
| 뮤테이션 테스트 | PIT 도입, 생존 변이 분류, PIT가 변조하지 못하는 JPQL, 필드 대입은 수동 변조로 보완하고 빈 단언을 테스트로 채움 | [`mutation-testing.md`](docs/decisions/mutation-testing.md) |
| 문서, 코드 정합성 | API 명세, ERD를 코드와 맞추고, 컨트롤러 경로, 에러 코드 ↔ API 명세, Flyway 스키마 ↔ ERD 일치를 CI 스크립트로 매 PR 검사 | [`doc-code-consistency-checks.md`](docs/decisions/doc-code-consistency-checks.md) |
| 운영 교체 배포 | 3차 JAR를 2차와 같은 EC2, RDS로 교체 배포하고 로그인, 예약 결제, sandbox 충전, 도어 토큰 발급을 수동 확인 | [`deploy-cicd.md`](docs/operations/deploy-cicd.md#4-2-3차kotlin-교체-배포-2026-10-28) |

예약 동시성은 2차에서, 대기열, Outbox, PG 충전은 2차 발표 뒤 기능 동결(10/20) 전까지 Java로 설계, 구현했습니다([2차 레포](https://github.com/anton061311/NBE12-14-2-OVENGERS)). 3차에서는 이를 Kotlin으로 옮기면서 동작이 그대로인지 검증하고 알림 종류를 넓혔습니다.

## 🏗️ 시스템 아키텍처

![CloudFront가 정적 프론트는 S3로, /api/* 요청은 c7i-flex.large EC2의 Spring Boot(Kotlin)로 보내고, 앱은 같은 EC2의 Kafka에 Outbox 이벤트를 주고받으며 RDS MySQL을 쓰고, 토스페이먼츠에 승인과 조회를, Gmail SMTP로 인증 메일을 보내는 3차 AWS 아키텍처. NEW는 Kotlin 앱, Kafka, 토스페이먼츠, Gmail SMTP](docs/img/architecture.png)

배포 구조는 2차와 같습니다. 프론트는 정적 export로 S3에 올려 CloudFront로 서빙하고, `/api/*`만 EC2의 Spring Boot(Kotlin)로 넘깁니다. Kafka는 같은 EC2에서 docker compose로 띄웁니다. 그림의 NEW는 2차 발표(10/01) 이후 추가한 부분(Kotlin 앱, Kafka, 토스페이먼츠, Gmail SMTP)이고, Redis는 로컬에서 시험만 하고 도입하지 않았습니다. 계층별 상세는 [시스템 아키텍처](docs/architecture/system-architecture.md), 데이터 모델은 [ERD](docs/architecture/erd.md)에 있습니다. 그림 원본은 [`architecture.excalidraw`](docs/img/architecture.excalidraw)입니다.

## 📡 주요 API

Base URL `/api/v1`, 인증은 `Authorization: Bearer {accessToken}`

| Method | Endpoint | 설명 |
| --- | --- | --- |
| `POST` | `/credits/charge-orders` | 충전 주문 생성 (서버가 금액 검증, `orderId` 발급) |
| `POST` | `/credits/charge-orders/confirm` | 충전 승인, `Idempotency-Key` 필수. 결과 모름이면 202 `CONFIRMING` |
| `GET` | `/credits/charge-orders/{orderId}` | 충전 주문 상태 조회 |
| `POST` | `/webhooks/tosspayments` | 토스 `PAYMENT_STATUS_CHANGED` 수신 (기록 후 즉시 200, 처리는 별도) |
| `POST` | `/reservations/{id}/pay` | 예약 결제 확정 (크레딧 차감), `Idempotency-Key` 필수 |
| `POST` | `/waitlist` | 빈자리 대기 신청 |
| `GET` | `/notifications` | 알림 목록 (빈자리, 강제 취소, 크레딧 지급, 문의) |
| `GET` | `/notifications/unread-count` | 미읽음 알림 수 |

전체 명세는 [API 명세](docs/api/api-spec.md)와 로컬 Swagger UI(`/swagger-ui/index.html`)에 있습니다.

## 🔧 트러블슈팅

### 1. PG 승인까지 한 트랜잭션으로 묶으면 롤백이 승인을 되돌리지 못한다

- **문제**: `@Transactional` 하나로 PG 승인 호출까지 묶으면, 승인 뒤 DB 저장이 실패해 롤백돼도 이미 승인된 결제는 되돌아가지 않습니다. 네트워크를 기다리는 동안 DB 잠금과 커넥션도 오래 잡습니다.
- **선택**: 승인을 **DB 1 → PG 승인 → DB 2** 세 단계로 나눴습니다. DB 1은 본인 주문, 회원 `ACTIVE`, 금액을 확인하고 `PENDING → CONFIRMING`을 조건부 UPDATE로 바꿉니다(동시에 와도 한 요청만 통과). PG 승인은 트랜잭션 밖에서 연결 3초, 읽기 60초 타임아웃으로 호출하고, DB 2가 `PAID`와 원장 `TOP_UP` 1행을 한 트랜잭션에 씁니다. 두 단계는 `ChargeOrderConfirmService`(트랜잭션 없음)와 `ChargeOrderConfirmTransactionService`로 빈을 분리했습니다.
- **검토한 대안**: `@Transactional` 하나로 묶기 → DB 롤백으로 승인된 결제를 되돌릴 수 없고 잠금도 길어집니다.

<p align="center">
  <img src="docs/img/ts-pg-confirm-boundary.png" alt="한 번의 승인 요청은 DB 1에서 CONFIRMING으로 바꾸고 트랜잭션 밖에서 토스 승인을 호출한 뒤 DB 2에서 PAID와 TOP_UP 1행을 쓴다. 같은 주문에 동시 승인 2건이 오면 요청 A만 PG를 호출해 200 PAID, 요청 B는 상태 확인에서 멈춰 PG를 호출하지 않고 202 처리 중을 받아 PG 호출 1회, TOP_UP 1행이 된다" width="560">
</p>

- **검증**: 실제 MySQL에서 같은 주문에 승인 2건을 래치로 동시에 보내고 Fake PG를 400ms 지연시켜, PG 호출 1회, `PAID` 응답 1건, `CONFIRMING` 응답 1건, `TOP_UP` 1건을 확인했습니다. Fake PG 안에서 트랜잭션 활성 여부를 기록해 승인, 조회 호출이 모두 트랜잭션 밖인 것도 확인했습니다 (`ChargeOrderConfirmIntegrationTest`).

### 2. 응답이 없는 것은 실패가 아니라 "결과 모름"이다

- **문제**: 응답이 늦거나 PG 서버 오류(5xx)를 실패로 처리하면, 실제로는 결제가 됐는데 크레딧이 없는 상태가 남습니다.
- **선택**: `FAILED`는 토스 공식 에러 코드 중 **명확한 거절**로 확인한 코드에만 씁니다. 타임아웃, 5xx, 목록에 없는 코드는 `CONFIRMING`을 유지하고 PG 조회로 확정합니다. 확인 경로는 셋입니다. 같은 키의 재요청은 PG를 다시 부르지 않고 현재 상태만 조회하고, 복구 스케줄러가 1분마다 최대 50건을 조회하며, 웹훅은 본문을 믿지 않고 PG 조회 결과로만 처리합니다. 셋 모두 같은 DB 2 경로로 확정하고, 24시간이 지나도 모르면 수동 처리 대상으로 표시합니다.
- **검토한 대안**: 응답이 없으면 새 주문으로 다시 결제 → 이중 결제 위험이 있어 먼저 조회로 결과를 확인합니다.

<p align="center">
  <img src="docs/img/ts-pg-unknown-result.png" alt="PENDING에서 CONFIRMING을 거쳐 PAID로 가고, 명확한 거절일 때만 FAILED로 간다. 결과를 모르면 CONFIRMING을 유지하고 승인 재요청(상태만 조회), 복구 스케줄러(1분, 50건), 웹훅(PG 조회 후) 세 경로가 확인해 모두 같은 DB 2로 확정하며 24시간 후에는 수동 처리한다" width="560">
</p>

- **검증**: 승인 API와 웹훅이 경합하는 4가지 경우에서 `TOP_UP`은 1행이고 잔액이 원장 합계와 같았습니다 (`PgWebhookEventProcessorIntegrationTest`). sandbox 수동 결제에서 잔액 50,000 → 51,000원, `TOP_UP` 1,000원 1행을 확인했고, 같은 `paymentKey`를 새 키로 다시 보내도 잔액과 원장이 바뀌지 않았습니다.

### 3. 빈자리는 대기자 전원에게 알리고, 슬롯은 먼저 잡은 사람에게

- **문제**: 순번대로 자리를 주려면 선점 구간 동안 대기자가 아닌 사람의 직접 예약을 막아야 합니다. 그러면 이미 동시성을 검증한 예약 경로를 건드려야 합니다.
- **선택**: 슬롯이 풀리면 대기자 전원에게 알리고, 예약은 기존 `POST /reservations`로 받습니다. 알림은 힌트일 뿐이고 최종 판정은 슬롯 `UNIQUE(space_id, slot_start)`가 합니다. 그래서 `createHold`는 한 줄도 바꾸지 않았습니다.
- **검토한 대안**: 순번 자동 선점권 → 예약 동시성 경로를 바꾸고 이월, 만료 상태가 늘어나 보류했습니다.

<p align="center">
  <img src="docs/img/ts-waitlist-notify.png" alt="A가 HELD 상태에서 결제 전에 취소해 슬롯이 해제되면 대기 등록한 B와 C가 모두 알림을 받고, 동시에 예약하면 B는 201 HELD, C는 409 충돌이 된다. 알림은 힌트이고 최종 판정은 UNIQUE(space_id, slot_start)" width="560">
</p>

- **검증**: 로컬 Kafka E2E에서 알림을 받은 두 사용자가 동시에 예약하면 201 `HELD` 1건, 409 1건이었습니다.

### 4. Outbox로 발행 누락을 막고, Kafka 도입 근거는 다시 판단했다

- **문제**: 취소 커밋과 Kafka 발행은 원자적이지 않아 알림이 유실될 수 있고, 발행 뒤 상태 갱신이 실패하면 같은 이벤트가 다시 옵니다. 발표에서는 "현재 규모라면 Kafka 없이도 됐을 것"이라는 피드백을 받았습니다.
- **선택**: 업무 변경과 `outbox_event` 기록을 같은 트랜잭션에 두고, relay가 1초마다 50건씩 Kafka로 보냅니다. 실패하면 `PENDING`으로 남아 다시 발행합니다. 중복은 막지 않고 흡수합니다. 컨슈머는 `processed_event`와 알림을 한 트랜잭션에 저장하고 `INSERT IGNORE`로 중복을 판정해, 알림 저장이 실패하면 처리 기록도 함께 롤백됩니다. 3차에서 추가한 알림 4종은 소비자가 하나이고 수신자, 문구가 정해진 요청이라 종류마다 토픽을 늘리지 않고 `notification-events` 하나에 `eventType`으로 담았습니다. 빈자리 알림 1종에서 만든 구조를 5종에 그대로 재사용했습니다.
- **재평가**: Outbox는 "기록 원자성", Kafka는 "전달 분리"로 서로 독립된 결정입니다. Kafka가 DB 폴링 기반 처리보다 유리한지는 비교하지 못했습니다. 다음에는 독립 소비, 재처리 요구와 비용을 먼저 비교합니다.

<p align="center">
  <img src="docs/img/ts-outbox-kafka.png" alt="취소, 강제 취소, 만료와 outbox_event를 같은 트랜잭션에 기록하고, relay가 1초마다 50건씩 Kafka로 보내며 실패하면 PENDING으로 남아 재발행한다. 컨슈머는 processed_event와 알림을 한 트랜잭션에 저장한다. 재평가: Outbox는 기록 원자성, Kafka는 독립 소비, 재처리가 필요할 때의 전달 분리로 두 결정은 서로 독립" width="560">
</p>

- **검증**: 실제 Kafka로 6개 시나리오를 로컬과 배포 환경에서 수동 확인했습니다. Kafka가 멈춘 동안에도 취소는 성공했고 복구 뒤 발행됐으며, 같은 `eventId`를 2회 받거나 4스레드가 동시에 처리해도 대상별 알림은 1건이었습니다. 운영 환경의 발행 지연은 측정하지 않았습니다.

### 5. API 응답과 이벤트 형식을 Java 기준 파일로 고정하고 전환 후 비교한다

- **문제**: 전환 후에도 API 응답이 같은지 눈으로 비교하면 필드 누락, null 처리, 날짜, 숫자 형식 차이를 놓치기 쉽습니다. 컴파일과 테스트 수가 같아도 null 처리나 호출 경로는 달라질 수 있습니다.
- **선택**: 전환 전 Java 코드로 응답과 이벤트 원문을 만들어 사람이 검토한 뒤 JSON 기준 파일로 고정하고, Kotlin 전환 후 같은 입력으로 같은 파일과 비교합니다. 키 순서, 공백은 비교에서 빼고, 누락, null, 순서, 값, 타입은 비교합니다. 기준 파일은 자동으로 갱신하지 않습니다.
- **검토한 대안**: 테스트할 때마다 기준 파일을 새로 만들기 → 기준이 코드를 따라 바뀌어 비교할 의미가 없어집니다.

<p align="center">
  <img src="docs/img/ts-golden-file.png" alt="전환 전 Java 코드로 응답을 만들어 사람이 검토하고, JSON 기준 파일 103개(담당 39개)로 고정해 자동 갱신하지 않으며, Kotlin 전환 후 같은 입력으로 같은 파일과 비교한다. 키 순서, 공백은 비교에서 제외하고 누락, null, 순서, 값, 타입은 비교한다" width="560">
</p>

- **검증**: 기준 파일 3개를 일부러 바꾸자(충전 `amount` 1000 → 1100, 대기 `position` 2 → 3, 알림 `totalPages` 3 → 4) 바꾼 곳마다 1건씩, 3건이 실패했고 원복하면 통과했습니다 (`ChargeConfirmHttpBodyGoldenTest` 외 2종).

### 검증 결과

| 항목 | 방식 | 결과 | 조건 / 출처 |
| --- | --- | --- | --- |
| 동시 승인 | 같은 주문 승인 2건, 래치 동시 시작 | PG 호출 1회, `TOP_UP` 1건 | Testcontainers MySQL, Fake PG 400ms 지연 |
| 승인 ↔ 웹훅 경합 | 4가지 경합 | `TOP_UP` 1행, 잔액 = 원장 합계 | `PgWebhookEventProcessorIntegrationTest` |
| sandbox 충전 | 수동 결제 1,000원 | 잔액 50,000 → 51,000, 재요청 시 변화 없음 | 토스 테스트 키, 로컬 |
| 전환 후 테스트 보존 | 담당 Java 테스트 71개 파일 전환 | 파일별 테스트 수 동일, 동명 `.java`/`.kt` 공존 0 | [step-1 검증](docs/testing/kotlin-test-migration/step-1-verification.md) |
| 기준 파일 검출력 | 기준 파일 3개 변조 | 3건 실패, 원복 후 통과 | [golden step-4 검증](docs/testing/golden-survey/step-4-verification.md) |
| 쿼리 경계 | 예약 조건부 UPDATE 수동 변조 20건 | 기존 테스트가 놓친 6건을 정각, 1초 전, 1초 후 MySQL 통합 테스트로 모두 검출 | [mutation-testing](docs/decisions/mutation-testing.md) |
| 원장-예약 연결 | `CreditServiceImpl` 수동 변조 5건 | 기존 테스트 5건 모두 통과(공백) → 새 테스트가 5건 모두 검출 | 같은 문서 |
| 백엔드 전체 회귀 | `./gradlew ktlintCheck test` | **1,498 / 1,498 통과** (실패, 스킵 0), PR CI 통과 | 2026-10-28, PR #246, 로컬 |
| 운영 교체 배포 | 3차 JAR → 같은 EC2, RDS | 로그인, 예약 결제, sandbox 충전, 도어 토큰 발급 수동 확인 | 2026-10-28 |

전체 테스트 수는 팀 전체의 수이며 본인 작성 수와 구분합니다. 자동 테스트는 구현과 같은 환경에서 돌린 자기검증이고, ktlint로 예방한 오류 수나 리뷰 시간 절감은 측정하지 않았습니다.

## 🔍 한계와 개선 방향

| 한계 | 개선 방향 |
| --- | --- |
| 현재 규모에서는 Kafka 없이도 구현할 수 있었다는 피드백을 받았습니다. Kafka 때문에 더 높은 사양의 EC2를 쓰게 됐지만 비용을 충분히 비교하지 않았습니다 | DB 기반 처리와 브로커 도입안을 자원 사용량, 운영 복잡도, 월 예상 비용으로 비교하고, Kafka가 필요한 조건부터 정하기 |
| Outbox가 기록은 보존해도 최종 알림 처리까지 보장하지는 않습니다. 재시도가 끝난 이벤트는 로그에만 남습니다(DLT 없음) | DLT, FAILED 상태, 백오프 |
| 토스 `PAYMENT_STATUS_CHANGED` 웹훅에는 서명이 없어 발신자를 검증할 수 없습니다 | 본문은 "다시 확인할 주문" 힌트로만 쓰고 PG 조회 결과로만 확정(현재 방식 유지) |
| 24시간 넘게 결과를 모르는 충전은 수동 처리 표시만 하고 관리자 화면이 없습니다 | 관리자 확인 목록과 알림 |
| PIT는 필드 대입과 JPQL 문자열을 변조하지 못해 수동 변조로 보완했고, 재현에 사람 시간이 듭니다. CI에는 넣지 않았습니다 | 핵심 도메인만 정기 실행, 필요하면 대입 변조 확장 검토 |
| 운영 환경의 Kafka 발행 지연과 처리량은 측정하지 않았습니다 | 발행 지연, 컨슈머 lag 지표 수집 |
| 충전 취소(환불)는 범위에서 뺐습니다 | 충전 직후 미사용분 전액 취소부터, 예약 결제와의 잔액 경합을 먼저 설계 |

## 📋 프로젝트 정보

| 항목 | 내용 |
| --- | --- |
| 과정 | 프로그래머스 백엔드 데브코스 3차 팀 프로젝트 (05팀 오벤져스, 5명) |
| 기간 | 2026.10.22 ~ 10.29 (10.28 운영 교체 배포, 10.29 발표) |
| 원본 레포 | [prgrms-be-devcourse/NBE12-14-3-OVENGERS](https://github.com/prgrms-be-devcourse/NBE12-14-3-OVENGERS) |
| 원본 README | [팀 README](https://github.com/prgrms-be-devcourse/NBE12-14-3-OVENGERS#readme) (전체 기능, 설계, 실행 방법), [이 레포 보존본](docs/SETUP.md) |
| 이전 단계 | [2차 Slot Key (Java)](https://github.com/anton061311/NBE12-14-2-OVENGERS): 예약 동시성, 결제 멱등성, 배포, 부하 테스트, 대기열, Outbox |
| 설계 문서 | [의사결정 기록](docs/decisions/README.md), [Kotlin 전환 계획](docs/plans/kotlin-migration/README.md), [다이어그램](docs/diagrams/) |

| 구성원 | Kotlin 전환 범위 | 3차 주요 작업 |
| --- | --- | --- |
| **이태호 (PL)** | **예약, PG 충전, 대기열, Outbox, 알림** | **ktlint, CI 테스트 수 하한, PIT 도입, 알림 이벤트 4종, 운영 교체 배포** |
| 김재철 | 공간, 감사 로그, 통계, 공통 설정 | 공간, 감사, 통계 골든과 PIT 생존 변이 분류, 랭킹 확정 동시성 직렬화 |
| 박창현 | 출입, 보안 필터, 토큰 | 출입, 보안 PIT 설정과 회귀 테스트, DB, 인증 연동 테스트 보강 |
| 백한비 | 크레딧 원장, 멱등성, 예약 상태 이력 | JPA 엔티티 프록시 호환성 개선, 상태 이력 골든, 재취소, 위약금 롤백 테스트 |
| 천종원 | 인증, 회원, 문의 | 로그인 제한 컴포넌트 전환, 회원, 인증, 문의 골든 테스트 |

전환 범위는 [전환 담당표](docs/plans/kotlin-migration/team-guide.md), 팀원의 3차 주요 작업은 2026-10-21 이후 커밋 기록을 기준으로 정리했습니다.

## 🤝 협업과 피드백

| 구분 | 내용 |
| --- | --- |
| 전환 기준 | 전환을 시작하기 전에 Lombok 경계, JPA 엔티티 `open`, `data class` 범위, 트랜잭션 빈 분리 금지 같은 규칙을 문서로 합의하고, ktlint와 테스트 수 하한을 빌드에 넣어 5명이 같은 기준으로 전환했습니다 |
| 결정 기록 | 결정마다 문제 → 대안 → 선택 → 검증 → 한계 순서로 [decisions/](docs/decisions/README.md)에 남겨, 리뷰와 인수인계의 근거로 썼습니다 |
| 발표 피드백 | "현재 규모라면 Kafka 없이도 됐을 것"이라는 지적을 받았습니다. 기능 구현과 별개로 기술 선택의 경제성을 다시 보게 됐고, 위 한계 표의 첫 번째 과제로 남겼습니다 |
| AI 활용 | 구현, 검증에 AI를 썼고, 결과는 별도 세션에서 테스트를 재실행하고 변조를 재현해 확인했습니다. 결론은 실행 기록과 함께 문서에 남겼습니다 |

## 🛠️ 기술 스택

| 영역 | 기술 |
| --- | --- |
| Backend | Kotlin 1.9.25 (JVM 21), Spring Boot 3.3.4, Spring Security 6, Spring Data JPA, Flyway |
| Database | MySQL 8.4 |
| Payment | Toss Payments 주문서형 결제위젯 SDK v2 (sandbox), Core API 승인, 조회, 웹훅 |
| Messaging | Spring Kafka, Kafka (KRaft 단일 노드, docker compose), Transactional Outbox |
| Test | JUnit 5, Mockito-Kotlin, Testcontainers MySQL, PIT, 골든 파일 테스트 |
| Code Quality | ktlint (Gradle 빌드, CI) |
| Frontend | Next.js 16 (정적 export), React 19, TypeScript, Tailwind CSS |
| Infra / CI | AWS EC2, RDS, S3, CloudFront, GitHub Actions |
