# 🎟️ API 명세서 

---

### Headers:
- Authorization: Bearer access-token
- X-Queue-Token: token
- Idempotency-Key: uuid
- Content-Type: application/json

---


## 1. 인증(Auth)

### [로그인]
> POST /auth/sign-in

#### 요청
```json
{
  "email": "user@example.com",
  "password": "secret"
}
```

#### 응답 (201)
```json
{
  "accessToken": "jwt",
  "refreshToken": "opaque",
  "expiresIn": 900,
  "user": { "id": "uuid", "email": "user@example.com", "name": "홍길동" }
}
```

---

## 2. 사용자(Auth)

### [내 정보 조회]
> GET /auth/me 

#### 응답 (200)
```json
{
  "id": "uuid",
  "email": "user@example.com",
  "name": "홍길동"
}
```

---

## 3. 공연/좌석 조회(Catalog)

### [콘서트 일정 목록 조회]
> GET /catalog/schedules?from=2025-09-01&to=2025-09-30&concertId=concertuuidv7&venueId=venueuuidv7

응답 (200)
```json
{
  "items": [
    {
      "id": "sch-uuid",
      "concert": { "id": "uuid", "title": "Awesome Concert" },
      "venue": { "id": "uuid", "name": "Big Hall" },
      "startAt": "2025-09-10T10:00:00Z",
      "price": 200000,
      "seatCount": 50
    }   
  ]
}
```

<br>

### [특정 콘서트 좌석 현황 조회]
> GET /catalog/schedules/{scheduleId}/seats

응답 (200)
```json
{
  "scheduleId": "sch-uuid",
  "seats": [
    { "no": 1, "status": "AVAILABLE" },
    { "no": 2, "status": "HELD", "holdExpiresAt": "2025-09-05T07:20:00Z" },
    { "no": 3, "status": "RESERVED" }
  ]
}
```


---

## 4. 지갑(Wallet)

### [잔액 조회]
> GET /wallet/balance

응답 (200)
```json
{
  "accountId": "acc-uuid",
  "currency": "KRW",
  "balance": 120000,
  "updatedAt": "2025-09-06T07:15:00Z"
}
```

<br>

### [잔액 충전]
> POST /wallet/topups, Idempotency-Key 필수

요청
```json
{
  "amount": 80000,
  "method": "card",
  "note": "promo-SEP"
}
```

응답 (201)
```json
{
  "entryId": "ledger-uuid",
  "amount": 80000,
  "balanceAfter": 200000,
  "status": "COMPLETED"
}
```

---

## 5. 예매(Booking)

### [좌석 홀드 (임시 선점)]
> POST /booking/holds, X-Queue-Token 필수

요청
```json
{
  "scheduleId": "sch-uuid",
  "seatNo": 12
}
```

응답 (201)
```json
{
  "holdId": "hold-uuid",
  "status": "HELD",
  "expiresAt": "2025-09-06T07:20:00Z"
}
```

<br>

### [결제 및 예매 확정]
> POST /payments/charge, X-Queue-Token 필수

요청
```json
{
  "holdId": "hold-uuid",
  "amount": 200000
}
```

응답 (201)
```json
{
  "bookingId": "booking-uuid",
  "status": "CONFIRMED",
  "seatNo": 12,
  "scheduleId": "sch-uuid",
  "confirmedAt": "2025-09-06T07:16:30Z"
}
```