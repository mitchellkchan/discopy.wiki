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
* `has_many :links`
* `belongs_to :links`
* `has_many :friends though :links`
* `has_many :friend_requests though :links`
* `has_many :blocks though :links`
* `has_many :servers`

## `messages`
| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| `id`                | bigint    | not null, primary key          |
| `body`              | string    | not null                       |
| `author_id`         | bigint    | not null, indexed, foreign key |
| `parent_message_id` | bigint    | not null, foreign key          |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |
* `author_id` references `users`
* `parent_message_id` references `messages`
* index on `author_id`
* `belongs_to :author`
* `has_many :replies`
* `belongs_to :parent_message`

## `direct_messages`
| column name       | data type | details                                          |
|-------------------|-----------|--------------------------------------------------|
| `id`              | bigint    | not null, primary key                            |
| `sent_message_id` | bigint    | not null, foreign key                            |
| `receipient_id `  | bigint    | not null, foreign key                            |
| `created_at`      | datetime  | not null                                         |
| `updated_at`      | datetime  | not null                                         |
* `sent_message_id` references `messages`
* `receipient_id ` references `users`
* index on `[:linking_user_id, :linked_user_id], unique: true`
* `belongs_to :linking_user`
* `belongs_to :linked_user`

## `links`
| column name       | data type | details                                          |
|-------------------|-----------|--------------------------------------------------|
| `id`              | bigint    | not null, primary key                            |
| `linking_user_id` | bigint    | not null, indexed, foreign key                   |
| `linked_user_id`  | bigint    | not null, indexed, foreign key                   |
| `type`            | string    | not null, in `["friends", "pending", "blocked"]` |
| `created_at`      | datetime  | not null                                         |
| `updated_at`      | datetime  | not null                                         |
* `linking_user_id` references `users`
* `linked_user_id` references `users`
* index on `[:linking_user_id, :linked_user_id], unique: true`
* `belongs_to :linking_user`
* `belongs_to :linked_user`

[_links table schema reference_](https://stackoverflow.com/questions/379236/how-to-model-database-tables-for-implementing-friend-relationship)

## `servers`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `name`       | string    | not null                       |
| `creator_id` | bigint    | not null, indexed, foreign key |
| `public`     | boolean   | not null, in `[true, false]`   |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* `creator_id` references `users`
* index on `creator_id`
* `belongs_to :creator`

## `members`