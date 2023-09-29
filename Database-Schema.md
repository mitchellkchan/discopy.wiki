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
* indexed on `email, unique: true`
* indexed on `session_token, unique: true`
* `has_many :messages`
* `has_many :associates`
* `has_many :friends though :associates`
* `has_many :friend_requests though :associates`
* `has_many :blocks though :associates`
* `has_many :servers`

## `messages`
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | bigint    | not null, primary key          |
| `body`            | string    | not null                       |
| `author_id`       | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* `author_id` references `users`
* index on `author_id`
* `belongs_to :author`

## `friends`
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | bigint    | not null, primary key          |
| `first_user_id`            | string    | not null                       |
| `second_user_id`       | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `servers`