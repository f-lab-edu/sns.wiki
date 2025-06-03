## 테이블 설계

### 유저

컬럼:
- uuid: Primary Key, UUID.
- hashedPw: 문자열 (60자, 예: bcrypt).
- nickname: 3-8자 문자열, 중복 가능.
- email: Unique, 문자열 (255자).
- discriminator: 4자리 숫자 (1000~9999, varchar(4)).
- createdAt: 타임스탬프, 계정 생성 시점.
- modifiedAt: 타임스탬프, 정보 수정 시점.
- role: Enum('REGULAR', 'PREMIUM'), 기본값 REGULAR.

제약:
- nickname + discriminator: 복합 Unique.
- email: Unique.
- discriminator: 1000~9999 제한 (CHECK 제약).


## 다이어그램

```mermaid
erDiagram
    USER ||--o{ SUBSCRIPTION : has
    USER {
        uuid uuid "Primary Key"
        string hashedPw "Hashed Password"
        string nickname "3-8 characters, allows duplicates"
        string email "Unique"
        varchar(4) discriminator "4-digit number (1000-9999), unique with nickname"
        timestamp createdAt "Account creation time"
        timestamp modifiedAt "Last modification time"
        enum role "REGULAR or PREMIUM, default: REGULAR"
    }
    SUBSCRIPTION {
        uuid subscription_id "Primary Key"
        uuid user_id "Foreign Key to USER.uuid"
        timestamp payment_date "Date of payment"
        timestamp subscription_end_date "Subscription expiration date"
        enum status "ACTIVE or EXPIRED, default: ACTIVE"
    }
    %% Composite unique constraint on USER(nickname, discriminator)
```