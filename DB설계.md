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