> 전액·부분 환불은 `Refund`와 `RefundItem`으로 기록한다. `Payment` 하나에는 여러 환불이 연결될 수 있고, 주문 항목 단위 수량으로 전액 여부와 재고 복구 범위를 판단한다.

## 관계

```mermaid
erDiagram
    USER ||--o{ ORDER : owns
    ORDER ||--|| PAYMENT : has
    PAYMENT ||--o{ REFUND : has
    USER o|--o{ REFUND : reviews
    ORDER ||--o{ ORDER_ITEM : contains
    REFUND ||--|{ REFUND_ITEM : contains
    ORDER_ITEM ||--o{ REFUND_ITEM : selected_for
```



## `payments` 변경

기존 `Payment.amount`는 서버가 결제 생성 때 PortOne에 전달한 금액으로 유지한다. 현재 범위에서는 할인·포인트·쿠폰·배송비·복수 결제수단이 없으므로 정상 결제의 PortOne 승인 금액과 같다.

| 컬럼 | 타입 예시 | NULL | 제약 | 설명 |
| --- | --- | --- | --- | --- |
| status | VARCHAR(30) | N |  | `READY`, `SUCCESS`, `PARTIALLY_CANCELLED`, `CANCELLED`, `FAILED` |

금액 불일치 자동 환불은 `Refund.amount`에 PortOne이 실제로 승인한 금액을 기록한다. 정상 결제와 같은 값을 `payments`에 중복 저장하지 않는다.

## `refunds`

| 컬럼 | 타입 예시 | NULL | 제약 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | N | PK | 환불 번호 |
| payment_id | BIGINT | N | FK | 환불 대상 결제 |
| amount | BIGINT | N |  | 이번 환불 금액, 승인 뒤 PortOne 취소 요청에 사용하는 금액 |
| status | VARCHAR(30) | N |  | 환불 처리 상태 |
| initiator | VARCHAR(20) | N |  | `CUSTOMER`, `SYSTEM` |
| reason_type | VARCHAR(40) | N |  | 환불 사유 분류 |
| reason | VARCHAR(500) | N |  | 고객 또는 시스템 사유 원문 |
| reviewed_by | BIGINT | Y | FK → users.id | 승인·거절한 관리자 |
| reviewed_at | DATETIME | Y |  | 관리자 검토 시각 |
| rejection_reason | VARCHAR(500) | Y |  | 관리자 거절 사유 |
| portone_cancellation_id | VARCHAR(255) | Y | UNIQUE | PortOne 취소 ID |
| requested_cancellable_amount | BIGINT | Y |  | 취소 직전 PortOne에서 조회한 잔액 이력 |
| created_at | DATETIME | N |  | 환불 요청 생성 시각 |
| updated_at | DATETIME | N |  | 수정 시각 |

### 상태와 주체

```text
RefundStatus
PENDING_APPROVAL → REQUESTED
PENDING_APPROVAL → REJECTED
REQUESTED → COMPLETED
REQUESTED → FAILED

RefundInitiator
CUSTOMER: 고객이 요청해 관리자 승인을 기다리는 환불
SYSTEM: 결제 금액 불일치 등 서버 정책으로 즉시 취소 결과를 동기화하는 환불
```

`REFUND.FAILED`는 PortOne 취소 이력에서 최종 실패를 확인한 경우에만 사용한다. 네트워크 오류, 타임아웃, 5xx는 `REQUESTED`를 유지한다.

일반 고객 환불이 `FAILED`가 돼도 주문은 `PAID`로 남으므로 고객은 새 환불 요청을 만들 수 있다. 금액 불일치 시스템 환불이 `FAILED`가 되면 주문은 `PENDING`으로 남으며, 고객 환불 API로 재요청하지 않는다.

오래 남은 `REQUESTED` 환불을 재조회하는 scheduler는 별도 작업으로 분리한다. 해당 작업에서 `last_reconcile_attempt_at`과 재조회 인덱스를 추가한다.

## `refund_items`

| 컬럼 | 타입 예시 | NULL | 제약 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | N | PK | 환불 항목 ID |
| refund_id | BIGINT | N | FK | 소속 환불 |
| order_item_id | BIGINT | N | FK | 원 주문 항목 |
| quantity | INT | N | 1 이상 | 이번 환불 수량 |

`RefundItem`은 환불 당시 상품명·단가를 복제하지 않는다. `OrderItem.productName`, `OrderItem.productPrice`, `OrderItem.quantity`가 주문 시점 스냅샷이므로 이를 조회 기준으로 사용한다.

## 제약과 인덱스

```text
payments
UNIQUE (order_id)
UNIQUE (portone_payment_id)

refunds
UNIQUE (portone_cancellation_id)
INDEX  (payment_id, status)

refund_items
UNIQUE (refund_id, order_item_id)
INDEX  (order_item_id)
```

- 하나의 `Payment`에는 여러 `Refund`가 가능하다. 따라서 `refunds.payment_id`에는 UNIQUE를 두지 않는다.
- `PENDING_APPROVAL`, `REQUESTED` 환불은 결제당 하나만 허용한다. 이 규칙은 `Order → Payment` 비관적 락을 먼저 획득한 뒤 애플리케이션에서 검사한다. 활성 행이 없을 때까지 막아야 하므로 단순 unique 제약으로 대체하지 않는다.
- `portone_cancellation_id`는 PortOne 취소 응답과 웹훅이 같은 환불에 연결되도록 하며, 다른 환불의 취소 ID 중복 연결을 막는다.
- 별도 `idempotency_key` 컬럼은 두지 않는다. PortOne 취소 요청 키는 `onion-store-refund-{refundId}`로 결정적으로 만든다.

## 전액·부분 환불 판단

환불 금액 합계가 아니라 주문 항목의 완료 환불 수량으로 판단한다.

```text
모든 OrderItem에 대해
완료된 RefundItem.quantity 합계 == OrderItem.quantity
→ 전액 환불
→ Order.CANCELLED, Payment.CANCELLED

그 외
→ 부분 환불
→ Payment.PARTIALLY_CANCELLED
```

