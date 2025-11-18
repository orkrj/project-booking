# 📐 ERD 

---

## 서비스 경계

- **Auth**: 사용자
- **Catalog**: 공연/공연장/회차 **메타**
- **Booking**: 좌석 **홀드/확정**
- **Wallet**: 잔액/원장(충전/차감)
- **Queue**: 입장 대기열(토큰)
- **Query**: **CQRS Read**(반정규화)

---

## 1) Auth

### `users`
| column     | type         | constraints        |
|------------|--------------|--------------------|
| id         | UUID (v7)    | PK                 |
| email      | VARCHAR(255) | NOT NULL           |
| name       | VARCHAR(100) | NOT NULL           |
| created_at | TIMESTAMPTZ  | DEFAULT now()      |
| updated_at | TIMESTAMPTZ  | DEFAULT now()      |
| deleted_at | TIMESTAMPTZ  | DEFAULT NULL       |

**UNIQUE**: `lower(email)` **WHERE** `deleted_at IS NULL`  
**INDEX**: `lower(email)` 조회용 함수 인덱스

---

## 2) Catalog (공연/공연장/회차 메타)

> **Concert ↔ Venue = M:N** 관계를 `schedule`이 실현  
> (한 회차가 특정 공연과 특정 공연장에 매핑됨)

### `venue`
| column     | type           | constraints   |
|------------|----------------|---------------|
| id         | UUID (v7)      | PK            |
| name       | VARCHAR(120)   | NOT NULL      |
| address    | VARCHAR(255)   |               |
| created_at | TIMESTAMPTZ    | DEFAULT now() |
| updated_at | TIMESTAMPTZ    | DEFAULT now() |
| deleted_at | TIMESTAMPTZ    | DEFAULT NULL  |

### `concert`
| column     | type           | constraints                                                  |
|------------|----------------|--------------------------------------------------------------|
| id         | UUID (v7)      | PK                                                           |
| title      | VARCHAR(200)   | NOT NULL                                                     |
| status     | VARCHAR(16)    | NOT NULL CHECK (status IN ('DRAFT','OPEN','CLOSED'))        |
| created_at | TIMESTAMPTZ    | DEFAULT now()                                                |
| updated_at | TIMESTAMPTZ    | DEFAULT now()                                                |
| deleted_at | TIMESTAMPTZ    | DEFAULT NULL                                                 |

### `schedule`
| column     | type        | constraints                           |
|------------|-------------|---------------------------------------|
| id         | UUID (v7)   | PK                                    |
| concert_id | UUID        | NOT NULL                              |
| venue_id   | UUID        | NOT NULL                              |
| start_at   | TIMESTAMPTZ | NOT NULL                              |
| seat_count | INT         | NOT NULL                              |
| price      | BIGINT      | NOT NULL                              |
| created_at | TIMESTAMPTZ | DEFAULT now()                         |
| updated_at | TIMESTAMPTZ | DEFAULT now()                         |
| deleted_at | TIMESTAMPTZ | DEFAULT NULL                          |

**UNIQUE**: `(concert_id, venue_id, start_at)`  
**INDEX**: `(concert_id)`, `(venue_id)`, `(start_at)`

---

## 3) Booking (좌석 홀드/확정)

### `seat_hold`
| column      | type           | constraints                                                                 |
|-------------|----------------|-----------------------------------------------------------------------------|
| id          | UUID (v7)      | PK                                                                          |
| hold_id     | UUID (v7)      | UNIQUE NOT NULL                                                             |
| user_id     | UUID           | NOT NULL                                                                     |
| schedule_id | UUID           | NOT NULL                                                                     |
| seat_no     | INT            | NOT NULL                                                                     |
| status      | VARCHAR(16)    | NOT NULL CHECK (status IN ('HELD','EXPIRED','RELEASED','CONFIRMED'))         |
| expires_at  | TIMESTAMPTZ    | NOT NULL                                                                     |
| created_at  | TIMESTAMPTZ    | DEFAULT now()                                                                |
| updated_at  | TIMESTAMPTZ    | DEFAULT now()                                                                |

**INDEX**: `(schedule_id, seat_no)`, `(expires_at)`, `(user_id)`  
**UNIQUE**: `(schedule_id, seat_no)` **WHERE** `status = 'HELD'`

### `booking`
| column       | type           | constraints                                                           |
|--------------|----------------|-----------------------------------------------------------------------|
| id           | UUID (v7)      | PK                                                                    |
| booking_id   | UUID (v7)      | UNIQUE NOT NULL                                                       |
| user_id      | UUID           | NOT NULL                                                              |
| schedule_id  | UUID           | NOT NULL                                                              |
| seat_no      | INT            | NOT NULL                                                              |
| hold_id      | UUID           | NULLABLE                                                              |
| status       | VARCHAR(16)    | NOT NULL CHECK (status IN ('CONFIRMED','CANCELLED'))                  |
| confirmed_at | TIMESTAMPTZ    |                                                                       |
| created_at   | TIMESTAMPTZ    | DEFAULT now()                                                         |
| updated_at   | TIMESTAMPTZ    | DEFAULT now()                                                         |

**UNIQUE**: `(schedule_id, seat_no)`  
**INDEX**: `(user_id, created_at)`, `(schedule_id, seat_no)`

---

## 4) Wallet (지갑/충전/차감, 원장)

### `wallet_account`
| column     | type          | constraints                 |
|------------|---------------|-----------------------------|
| id         | UUID (v7)     | PK                          |
| user_id    | UUID          | UNIQUE NOT NULL             |
| currency   | VARCHAR(3)    | NOT NULL DEFAULT 'KRW'      |
| created_at | TIMESTAMPTZ   | DEFAULT now()               |
| updated_at | TIMESTAMPTZ   | DEFAULT now()               |
| deleted_at | TIMESTAMPTZ   | DEFAULT NULL                |

### `wallet_ledger`
| column     | type           | constraints                                                                    |
|------------|----------------|--------------------------------------------------------------------------------|
| id         | UUID (v7)      | PK                                                                             |
| account_id | UUID           | NOT NULL                                                                        |
| entry_id   | UUID (v7)      | UNIQUE NOT NULL                                                                 |
| type       | VARCHAR(8)     | NOT NULL CHECK (type IN ('CREDIT','DEBIT'))                                     |
| amount     | BIGINT         | NOT NULL CHECK (amount > 0)                                                     |
| ref_type   | VARCHAR(12)    | NOT NULL CHECK (ref_type IN ('TOPUP','PAYMENT','REFUND'))                       |
| ref_id     | VARCHAR(64)    |                                                                                |
| status     | VARCHAR(10)    | NOT NULL DEFAULT 'COMPLETED' CHECK (status IN ('PENDING','COMPLETED','REVERSED')) |
| created_at | TIMESTAMPTZ    | DEFAULT now()                                                                   |
| updated_at | TIMESTAMPTZ    | DEFAULT now()                                                                   |

**INDEX**: `(account_id, created_at)`, `(ref_type, ref_id)`

### `wallet_balance`
| column     | type        | constraints                     |
|------------|-------------|---------------------------------|
| account_id | UUID        | PK                              |
| balance    | BIGINT      | NOT NULL DEFAULT 0              |
| updated_at | TIMESTAMPTZ | DEFAULT now()                   |

---

## 5) Queue (입장 대기열)

### `queue_ticket`
| column      | type           | constraints                                                 |
|-------------|----------------|-------------------------------------------------------------|
| id          | UUID (v7)      | PK                                                          |
| token       | VARCHAR(400)   | UNIQUE NOT NULL *(JWT/랜덤 토큰)*                          |
| user_id     | UUID           | NOT NULL                                                    |
| state       | VARCHAR(10)    | NOT NULL CHECK (state IN ('PENDING','ADMITTED','EXPIRED')) |
| issued_at   | TIMESTAMPTZ    | DEFAULT now()                                               |
| admitted_at | TIMESTAMPTZ    |                                                             |
| expired_at  | TIMESTAMPTZ    |                                                             |

---