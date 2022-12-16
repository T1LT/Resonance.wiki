### `users` table
| Column Name       | Data Type | Constraints             |
|-------------------|-----------|-------------------------|
| `id`              | integer   | primary key, not null   |
| `username`        | string    | index, not null         |
| `tag`             | string    | not null, length: 4     |
| `email`           | string    | index, unique, not null |
| `password_digest` | string    | not null                |
| `session_token`   | string    | unique, index, not null |
| `created at`      | datetime  | not null                |
| `updated at`      | datetime  | not null                |