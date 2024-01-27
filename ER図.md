ER図

```mermaid
erDiagram
    user ||--o{ elected-court : elect
    user ||--o{ attendance : xxx
    elected-court ||..o{ attendance : xxx
    court-info ||--o{ elected-court : xxx

    user {
        bigint id PK "ID"
        varchar name "名前"
        varchar nickname "ニックネーム"
        varchar email "メールアドレス"
        varchar password "パスワード"
        timestamp created_at "作成日時"
        timestamp updated_at "更新日時"
    }
    elected-court {
        bigint id PK "ID"
        bigint elected_member_ID FK "当選者ID"
        bigint court_id FK "コートID"
        varchar court_number "コート番号"
        timestamp start_time "開始時間"
        timestamp end_time "終了時間"
        timestamp created_at "作成日時"
        timestamp updated_at "更新日時"
    }
    court-info {
        bigint id PK "ID"
        varchar court_name "コート名"
        varchar address "住所"
        timestamp created_at "作成日時"
        timestamp updated_at "更新日時"
    }
    attendance {
        bigint id PK "ID"
        bigint elected_court_id FK "当選コートID"
        bigint attend_member_id FK "参加者ID"
        varchar attend_flg "参加可否"
        timestamp created_at "作成日時"
        timestamp updated_at "更新日時"
    }
```