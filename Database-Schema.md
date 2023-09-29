# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null                  |
| `display_name`    | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `phone_number`    | string    |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## `messages`
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | bigint    | not null, primary key          |
| `body`            | string    | not null                       |
| `author_id`       | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* `author_id` references `users`
* indexed on `author_id`
* `belongs_to :author`

## `servers`

## `friends`