## `users`
| column name       | data type | details                          |
|-------------------|-----------|----------------------------------|
| `id `             | integer   | not null, primary key            |
| `username  `      | string    | not null, unique, indexed        |
| `buying_power`    | decimal   | not null, precision: 12, scale: 2|
| `password_digest` | string    | not null                         |
| `session_token`   | string    | not null, unique, indexed        |
| `created_at`      | datetime  | not null                         |
| `updated_at`      | datetime  | not null                         |

* index on `username, unique: true`
* index on `session_token, unique: true`

## `assets`
| column name      | data type | details                   |
|------------------|-----------|---------------------------|
| `id`             | integer   | not null, primary key     |
| `company_name`   | string    | not null, unique, indexed |
| `ticker_symbol`  | string    | not null, unique, indexed |
| `price`          | decimal   | precision: 9, scale: 2    |
| `percent_change` | decimal   | precision: 4, scale: 2    |
| `created_at`     | datetime  | not null                  |
| `updated_at`     | datetime  | not null                  |

* index on `company_name, unique: true`
* index on `ticker_symbol, unique: true`

## `holdings`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `asset_id`    | integer   | not null, indexed, foreign key |
| `amount`      | integer   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* index on `user_id, unique: true`
* index on `asset_id, unique: true`
* index on `[:user_id, :asset_id], unique: true`
* if holding amount `0` indicates the asset is being watched, not owned