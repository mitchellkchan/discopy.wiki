# Postgres Database Schema

## `users`
| column name       | data type | details                                                                    |
|-------------------|-----------|----------------------------------------------------------------------------|
| `id`              | bigint    | not null, primary key                                                      |
| `username`        | string    | not null, indexed, unique                                                  |
| `display_name`    | string    | not null                                                                   |
| `email`           | string    | not null, indexed, unique                                                  |
| `phone_number`    | string    |                                                                            |
| `avatar`          | string    |                                                                            |
| `about_me`        | string    |                                                                            |
| `status`          | string    | not null, in `["Online", "Offline", "Idle", "Do Not Disturb", "Invisible]` |
| `custom_status`   | string    |                                                                            |
| `password_digest` | string    | not null                                                                   |
| `session_token`   | string    | not null, indexed, unique                                                  |
| `created_at`      | datetime  | not null                                                                   |
| `updated_at`      | datetime  | not null                                                                   |
* indexed on `email, unique: true`
* indexed on `session_token, unique: true`
* `has_many :servers`
* `has_many :joined_servers`
* `has_many :channels`
* `has_many :messages`
* `has_many :direct_messages`
* `has_many :links`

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
* `has_many :channels`
* `has_many :joined_servers`
* `has_many :members through :joined_servers`

## `joined_servers`
| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| `id`                | bigint    | not null, primary key          |
| `server_id`         | bigint    | not null, indexed, foreign key |
| `creator_id`        | bigint    | not null, indexed, foreign key |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |
* `server_id` references `servers`
* `creator_id` references `users`
* index on `[:server_id, :creator_id], unique: true`
* `belongs_to :server`
* `belongs_to :user`

## `channels`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | bigint    | not null, primary key |
| `server_id`  | bigint    | not null, foreign key |
| `name`       | string    | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |
* `server_id` references `servers`
* `belongs_to :server`
* `has_many :messages`

## `messages`
| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| `id`                | bigint    | not null, primary key          |
| `body`              | string    | not null                       |
| `author_id`         | bigint    | not null, indexed, foreign key |
| `parent_message_id` | bigint    | foreign key                    |
| `sendable_id`       | bigint    | not null                       |
| `sendable_type`     | string    | not null                       |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |
* `author_id` references `users`
* `parent_message_id` references `messages`
* `sendable_id` references `polymorphic`; [`channels`, `direct_messages`]
* index on `author_id`
* `belongs_to :author`
* `belongs_to :parent_message`
* `belongs_to :sendable, polymorphic: true`
* `has_many :replies`

## `direct_messages`
| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| `id`              | bigint    | not null, primary key |
| `first_user_id`   | bigint    | not null, indexed, foreign key |
| `second_user_id`  | bigint    | not null, indexed, foreign key |
| `created_at`      | datetime  | not null              |
| `updated_at`      | datetime  | not null              |
* `first_user_id` references `users`
* `second_user_id` references `users`
* index on `[:first_user_id, :second_user_id], unique: true`
* `belongs_to :first_user`
* `belongs_to :second_user`
* `has_many :messages`

## `links`
| column name       | data type | details                                          |
|-------------------|-----------|--------------------------------------------------|
| `id`              | bigint    | not null, primary key                            |
| `linking_user_id` | bigint    | not null, indexed, foreign key                   |
| `linked_user_id`  | bigint    | not null, indexed, foreign key                   |
| `type`            | string    | not null, in `["Friends", "Pending", "Blocked"]` |
| `created_at`      | datetime  | not null                                         |
| `updated_at`      | datetime  | not null                                         |
* `linking_user_id` references `users`
* `linked_user_id` references `users`
* index on `[:linking_user_id, :linked_user_id], unique: true`
* `belongs_to :linking_user`
* `belongs_to :linked_user`

[_links table schema reference_](https://stackoverflow.com/questions/379236/how-to-model-database-tables-for-implementing-friend-relationship)
