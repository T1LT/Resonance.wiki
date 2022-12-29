### `users` table

| Column Name       | Data Type | Constraints             |
|-------------------|-----------|-------------------------|
| `id`              | integer   | primary key, not null   |
| `username`        | string    | index, not null         |
| `tag`             | string    | not null, length: 4     |
| `email`           | string    | index, unique, not null |
| `status`          | string    | not null                |
| `password_digest` | string    | not null                |
| `session_token`   | string    | unique, index, not null |
| `created_at`      | datetime  | not null                |
| `updated_at`      | datetime  | not null                |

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
| `server_id`    | integer   | foreign key, index           |
| `type`         | string    | not null                     |
| `created_at`   | datetime  | not null                     |
| `updated_at`   | datetime  | not null                     |

* `server_id` references the `servers` table
* `type` can be public or private
* `type` public means that it belongs to a server
* `type` private means that it is a direct messages channel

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

### `server_memberships` table

| Column Name  | Data Type | Constraints                  |
|--------------|-----------|------------------------------|
| `id`         | integer   | primary key, not null        |
| `user_id`    | integer   | foreign key, index, not null |
| `server_id`  | integer   | foreign key, index, not null |
| `created_at` | datetime  | not null                     |
| `updated_at` | datetime  | not null                     |

* `user_id` references the `users` table
* `server_id` references the `servers` table
* this is a joins table joining the `users` table and the `servers` table

### `friendships` table

| Column Name  | Data Type | Constraints                  |
|--------------|-----------|------------------------------|
| `id`         | integer   | primary key, not null        |
| `user1_id`   | integer   | foreign key, index, not null |
| `user2_id`   | integer   | foreign key, index, not null |
| `status`     | string    | not null, default: pending   |
| `created_at` | datetime  | not null                     |
| `updated_at` | datetime  | not null                     |

* `user1_id` and `user2_id` reference the `users` table
* `status` can be either `"pending"` or `"friends"`
* `status` defaults to `"pending"`