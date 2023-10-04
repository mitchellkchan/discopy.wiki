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
* `has_many :messages`
* `has_many :direct_messages`
* `has_many :received_messages through :direct_messages`
* `has_many :channel_messages through :messages`
* `has_many :links`
* `belongs_to :links`
* `has_many :friends through :links`
* `has_many :friend_requests through :links`
* `has_many :blocks through :links`
* `has_many :servers`
* `has_many :joined_servers`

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

## `messages`
| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| `id`                | bigint    | not null, primary key          |
| `body`              | string    | not null                       |
| `author_id`         | bigint    | not null, indexed, foreign key |
| `parent_message_id` | bigint    | foreign key                    |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |
* `author_id` references `users`
* `parent_message_id` references `messages`
* index on `author_id`
* `belongs_to :author`
* `has_many :replies`
* `belongs_to :parent_message`
* `has_many :direct_messages`
* `has_many :channel_messages`

## `direct_messages`
| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| `id`              | bigint    | not null, primary key |
| `sent_message_id` | bigint    | not null, foreign key |
| `receipient_id `  | bigint    | not null, foreign key |
| `created_at`      | datetime  | not null              |
| `updated_at`      | datetime  | not null              |
* `sent_message_id` references `messages`
* `receipient_id` references `users`
* `belongs_to :sent_message`
* `belongs_to :recepient`

## `channel_messages`
| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| `id`              | bigint    | not null, primary key |
| `sent_message_id` | bigint    | not null, foreign key |
| `channel_id `     | bigint    | not null, foreign key |
| `created_at`      | datetime  | not null              |
| `updated_at`      | datetime  | not null              |
* `sent_message_id` references `messages`
* `channel_id` references `channels`
* `belongs_to :sent_message`
* `belongs_to :channel`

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
* `has_many :joined_servers`
* `has_many :members through :joined_servers`
* `has_many :channels`

## `joined_servers`
| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| `id`                | bigint    | not null, primary key          |
| `server_id`         | bigint    | not null, indexed, foreign key |
| `user_id`           | bigint    | not null, indexed, foreign key |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |
* `server_id` references `servers`
* `user_id` references `users`
* index on `[:server_id, :user_id], unique: true`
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
* `has_many :channel_messages`
* `has_many :messages through :channel_messages`