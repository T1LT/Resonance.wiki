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

* combination of `username` and `tag` is unique
* `email` and `session token` have a unique constraint
* `password` has a minimum length of 8 characters.

### `servers` table

| Column Name   | Data Type | Constraints                  |
|---------------|-----------|------------------------------|
| `id`          | integer   | primary key, not null        |
| `server_name` | string    | index, unique, not null      |
| `owner_id`    | integer   | foreign key, index, not null |
| `created_at`  | datetime  | not null                     |
| `updated_at`  | datetime  | not null                     |

* `server name` is unique
* `owner_id` references the `users` table

### `channels` table

| Column Name    | Data Type | Constraints                  |
|----------------|-----------|------------------------------|
| `id`           | integer   | primary key, not null        |
| `channel_name` | string    | not null                     |
| `server_id`    | integer   | foreign key, index, not null |
| `created_at`   | datetime  | not null                     |
| `updated_at`   | datetime  | not null                     |

* `server_id` references the `servers` table

### `messages` table

| Column Name  | Data Type | Constraints                  |
|--------------|-----------|------------------------------|
| `id`         | integer   | primary key, not null        |
| `sender_id`  | integer   | foreign key, index, not null |
| `channel_id` | integer   | foreign key, index, not null |
| `body`       | text      | not null                     |
| `parent_id`  | integer   | foreign key, index           |
| `created_at` | datetime  | not null                     |
| `updated_at` | datetime  | not null                     |

* `sender_id` references the `users` table
* `channel_id` references the `channels` table
* `parent_id` references the `messages` table