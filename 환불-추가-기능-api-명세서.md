# 환불 API 명세

> 고객은 환불을 요청하고, 관리자는 Onion Store API에서 승인 또는 거절한다. 관리자와 고객은 PortOne 관리자 콘솔을 사용하지 않는다. 이번 작업은 승인된 환불의 PortOne 취소 요청과 완료 웹훅 동기화까지 다룬다.

## 추가 API 기능

| 구분  | API                                          | 용도                           |
| --- | -------------------------------------------- | ---------------------------- |
| 고객  | `POST /api/orders/{orderId}/refunds`         | 주문 항목 전체 또는 일부 수량 환불 요청      |
| 고객  | `GET /api/refunds`                           | 내 환불 이력 목록 조회                |
| 고객  | `GET /api/refunds/{refundId}`                | 내 환불 건 상세 조회                 |
| 관리자 | `GET /api/admin/refunds`                     | 환불 요청·처리 이력 목록 조회            |
| 관리자 | `GET /api/admin/refunds/{refundId}`          | 환불 건 상세 조회                   |
| 관리자 | `POST /api/admin/refunds/{refundId}/approve` | 환불 승인 및 서버의 PortOne 취소 처리 시작 |
| 관리자 | `POST /api/admin/refunds/{refundId}/reject`  | 환불 요청 거절                     |
| 내부  | `POST /api/webhooks/portone`                 | PortOne 취소 결과 웹훅 수신          |

## 공통 규칙

모든 응답은 기존 `ApiResponse<T>` 형식을 사용한다.

```json
{
  "success": true,
  "code": "SUCCESS",
  "message": "성공 메시지",
  "data": {}
}
```

인증이 필요한 API는 Bearer JWT를 사용한다. 고객 API는 JWT의 사용자 본인 주문·환불 건만, `/api/admin/**` API는 `ADMIN` 역할만 호출할 수 있다.

현재 범위에서는 할인·포인트·쿠폰·배송비·복수 결제수단을 고려하지 않는다. 따라서 정상 결제의 PortOne 승인 금액은 주문 금액과 같으며, 환불 조회에는 주문 당시 총액인 `orderAmount`를 제공한다.

| 상태 | 의미 |
| --- | --- |
| `PENDING_APPROVAL` | 고객 요청이 저장됐고 관리자 검토를 기다리는 상태 |
| `REQUESTED` | 관리자 승인 또는 시스템 정책에 따라 PortOne 취소 결과를 기다리는 상태 |
| `COMPLETED` | PortOne 취소 완료를 확인했고 로컬 재고·주문·결제 상태까지 반영한 상태 |
| `REJECTED` | 관리자가 업무상 거절한 상태 |
| `FAILED` | PortOne 취소 이력에서 최종 실패를 확인한 상태 |

`REQUESTED`는 실패가 아니다. 타임아웃, 5xx, 웹훅 유실처럼 외부 결과가 불확실한 경우에 유지한다. 이번 작업에서는 완료 웹훅으로 동기화하며, 오래 남은 건의 재조회 scheduler는 후속 작업으로 분리한다.

## 1. 고객 환불 요청

### `POST /api/orders/{orderId}/refunds`

`PAID` 상태인 주문의 소유자가 주문 항목 전체 또는 일부 수량의 환불을 요청한다. 이 API는 `Refund(PENDING_APPROVAL)`과 `RefundItem`만 생성하며 PortOne 취소나 재고 복구를 호출하지 않는다.

#### 요청

```json
{
  "reason": "상품 일부가 파손되어 환불을 요청합니다.",
  "items": [
    {
      "orderItemId": 11,
      "quantity": 1
    },
    {
      "orderItemId": 12,
      "quantity": 2
    }
  ]
}
```

| 필드 | 조건 | 설명 |
| --- | --- | --- |
| `reason` | 필수, 1~500자 | 고객이 작성한 환불 사유 원문 |
| `items` | 필수, 비어 있을 수 없음 | 환불할 주문 항목 목록 |
| `items[].orderItemId` | 필수 | 해당 주문에 속한 주문 항목 ID |
| `items[].quantity` | 필수, 1 이상 | 이번 환불 요청 수량 |

같은 `orderItemId`를 요청 본문에 중복으로 넣을 수 없다. 완료된 환불 수량과 이번 요청 수량의 합은 원 주문 수량을 넘을 수 없다.

#### 성공 응답: `202 Accepted`

```json
{
  "success": true,
  "code": "SUCCESS",
  "message": "환불 요청이 접수되었습니다.",
  "data": {
    "refundId": 31,
    "status": "PENDING_APPROVAL",
    "requestedAmount": 18000,
    "requestedAt": "2026-09-14T14:30:00"
  }
}
```

#### 주요 실패 조건

| HTTP 상태 | 코드 후보 | 조건 |
| --- | --- | --- |
| `400` | `INVALID_INPUT_VALUE` | 사유·항목·수량 형식이 맞지 않음 |
| `401` | `UNAUTHENTICATED` | 로그인하지 않음 |
| `403` | `ORDER_ACCESS_DENIED` | 주문 소유자가 아님 |
| `404` | `ORDER_NOT_FOUND`, `ORDER_ITEM_NOT_FOUND` | 주문 또는 해당 주문의 항목을 찾을 수 없음 |
| `409` | `REFUND_ALREADY_IN_PROGRESS` | 같은 결제에 `PENDING_APPROVAL` 또는 `REQUESTED` 환불이 있음 |
| `409` | `EXCEEDS_REFUNDABLE_QUANTITY` | 이미 완료된 환불과 합산한 수량이 주문 수량을 초과함 |
| `409` | `REFUND_NOT_ALLOWED` | 주문이 `PAID`가 아니거나 결제 상태가 `SUCCESS`, `PARTIALLY_CANCELLED`가 아님 |

## 2. 고객 환불 목록 조회

### `GET /api/refunds`

로그인한 고객이 자신의 환불 이력을 최신 요청순으로 조회한다. 조회 대상 사용자 ID는 URL이 아니라 JWT에서 추출한다.

현재 범위에서는 고객별 환불 이력 수가 많지 않다고 보고 별도 pagination을 적용하지 않는다.

#### 성공 응답: `200 OK`

```json
{
  "success": true,
  "code": "SUCCESS",
  "message": "내 환불 이력을 조회했습니다.",
  "data": [
    {
      "refundId": 31,
      "status": "PENDING_APPROVAL",
      "requestedAmount": 18000,
      "requestedAt": "2026-09-14T14:30:00",
      "reviewedAt": null,
      "rejectionReason": null
    }
  ]
}
```

## 3. 고객 환불 상세 조회

### `GET /api/refunds/{refundId}`

로그인한 고객이 자신의 환불 건 한 건의 상세를 조회한다. `refundId`가 가리키는 주문의 소유권을 서버에서 확인한다.

#### 성공 응답: `200 OK`

```json
{
  "success": true,
  "code": "SUCCESS",
  "message": "환불 상세를 조회했습니다.",
  "data": {
    "order": {
      "orderNumber": "ORD-20260914-0001",
      "productSummaryName": "국내산 햇양파 5kg 외 1건",
      "totalOrderQuantity": 4,
      "orderAmount": 27800
    },
    "refund": {
      "refundId": 31,
      "status": "PENDING_APPROVAL",
      "initiator": "CUSTOMER",
      "reasonType": "CUSTOMER_REQUEST",
      "reason": "상품 일부가 파손되어 환불을 요청합니다.",
      "requestedAmount": 18000,
      "requestedAt": "2026-09-14T14:30:00",
      "reviewedAt": null,
      "rejectionReason": null
    },
    "refundItems": [
      {
        "orderItemId": 11,
        "productName": "국내산 햇양파 5kg",
        "orderedQuantity": 2,
        "requestedQuantity": 1
      }
    ]
  }
}
```

## 4. 관리자 환불 목록 조회

### `GET /api/admin/refunds`

관리자가 환불 요청과 처리 이력을 조회한다. `status`를 생략하면 모든 상태를 조회하며, 승인 대기 목록은 `status=PENDING_APPROVAL`로 조회한다.

| Query parameter | 필수 | 형식 | 설명 |
| --- | --- | --- | --- |
| `status` | 선택 | `RefundStatus` | 환불 상태 필터, 생략 시 전체 상태 |
| `from` | 선택 | ISO-8601 일시 | 요청 시각 시작, 포함 |
| `to` | 선택 | ISO-8601 일시 | 요청 시각 종료, 미포함 |
| `keyword` | 선택 | 문자열 | 주문번호 또는 고객명 검색 |
| `page` | 선택 | 1 이상, 기본 1 | 페이지 번호 |
| `size` | 선택 | 1 이상, 기본 20 | 페이지 크기 |

#### 성공 응답: `200 OK`

```json
{
  "success": true,
  "code": "SUCCESS",
  "message": "환불 목록을 조회했습니다.",
  "data": {
    "content": [
      {
        "refundId": 31,
        "orderNumber": "ORD-20260914-0001",
        "customerName": "홍길동",
        "requestedAt": "2026-09-14T14:30:00",
        "status": "PENDING_APPROVAL",
        "orderAmount": 27800,
        "requestedAmount": 18000,
        "initiator": "CUSTOMER"
      }
    ],
    "page": 1,
    "size": 20,
    "totalElements": 1,
    "totalPages": 1
  }
}
```

## 5. 관리자 환불 상세 조회

### `GET /api/admin/refunds/{refundId}`

관리자가 고객 정보, 주문·결제 금액, 환불 항목, 검토 정보를 조회한다.

고객 환불 상세와 동일하게 주문 요약, 환불 정보, 환불 요청 항목을 보여주며 관리자에게만 고객·검토자·PortOne 취소 식별자를 추가한다. 고객 이름·전화번호·이메일은 별도 구매자 스냅샷이 아니라 현재 `User` 정보에서 조회한다.

#### 성공 응답: `200 OK`

```json
{
  "success": true,
  "code": "SUCCESS",
  "message": "환불 상세를 조회했습니다.",
  "data": {
    "order": {
      "orderNumber": "ORD-20260914-0001",
      "productSummaryName": "국내산 햇양파 5kg 외 1건",
      "totalOrderQuantity": 4,
      "orderAmount": 27800
    },
    "customer": {
      "name": "홍길동",
      "phoneNumber": "010-1234-5678",
      "email": "hong@example.com"
    },
    "refund": {
      "refundId": 31,
      "status": "COMPLETED",
      "initiator": "CUSTOMER",
      "reasonType": "CUSTOMER_REQUEST",
      "reason": "상품 일부가 파손되어 환불을 요청합니다.",
      "requestedAmount": 18000,
      "requestedAt": "2026-09-14T14:30:00",
      "reviewedAt": "2026-09-14T15:00:00",
      "rejectionReason": null,
      "reviewerName": "관리자",
      "portoneCancellationId": "can_1234567890"
    },
    "refundItems": [
      {
        "orderItemId": 11,
        "productName": "국내산 햇양파 5kg",
        "orderedQuantity": 2,
        "requestedQuantity": 1
      }
    ]
  }
}
```

`portoneCancellationId`는 PortOne 취소 요청이 수락된 뒤부터 값이 있을 수 있으며, 고객 응답에는 노출하지 않는다.

## 6. 관리자 환불 승인

### `POST /api/admin/refunds/{refundId}/approve`

관리자가 `PENDING_APPROVAL` 환불을 승인한다. 서버는 짧은 트랜잭션에서 `REQUESTED`와 검토자·검토 시각을 기록한 뒤 트랜잭션 밖에서 PortOne 취소 요청을 시작한다.

관리자가 PortOne 콘솔에서 직접 취소하지 않는다. 이 API의 성공은 환불 완료가 아니라 서버가 취소 결과 동기화를 시작했다는 뜻이다.

#### 성공 응답: `202 Accepted`

```json
{
  "success": true,
  "code": "SUCCESS",
  "message": "환불을 승인하고 취소 결과 확인을 시작했습니다.",
  "data": {
    "refundId": 31,
    "status": "REQUESTED",
    "reviewedAt": "2026-09-14T15:00:00"
  }
}
```

`PortOne` 응답이 즉시 완료여도 실제 취소 이력을 다시 검증한다. 타임아웃·5xx·연결 오류는 `REQUESTED`로 남으며, 이번 작업에서는 완료 웹훅이 후속 동기화를 맡는다.

## 7. 관리자 환불 거절

### `POST /api/admin/refunds/{refundId}/reject`

관리자가 `PENDING_APPROVAL` 환불을 거절한다. PortOne 취소, 재고 복구, 주문·결제 상태 변경은 수행하지 않는다.

#### 요청

```json
{
  "reason": "주문 항목과 요청 수량을 다시 확인해주세요."
}
```

| 필드 | 조건 | 설명 |
| --- | --- | --- |
| `reason` | 필수, 1~500자 | 관리자가 작성한 거절 사유 |

#### 성공 응답: `200 OK`

```json
{
  "success": true,
  "code": "SUCCESS",
  "message": "환불 요청을 거절했습니다.",
  "data": {
    "refundId": 31,
    "status": "REJECTED",
    "reviewedAt": "2026-09-14T15:02:00",
    "rejectionReason": "주문 항목과 요청 수량을 다시 확인해주세요."
  }
}
```

## 8. PortOne 취소 웹훅

### `POST /api/webhooks/portone`

PortOne만 호출하는 내부 수신 endpoint다. 고객·관리자 화면은 호출하지 않는다.

`Transaction.PartialCancelled`, `Transaction.Cancelled` 이벤트를 받으면 서버는 웹훅 본문만으로 환불을 확정하지 않는다. PortOne 결제 단건 조회에서 `cancellationId`, 금액, `[refund:{refundId}]`가 포함된 취소 사유를 확인한 뒤에만 해당 `Refund`에 연결하고 완료 처리한다.

알 수 없거나 연결할 수 없는 취소 웹훅은 `WebhookEvent.IGNORED`와 경고 로그로 남기며 주문·결제·재고를 바꾸지 않는다.
