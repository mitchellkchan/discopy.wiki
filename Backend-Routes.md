# Backend Routes

## HTML
*  `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `session`
* `GET /api/session` - restore session
* `POST /api/session` - log in user and return all relevant data for that user
  * `servers`
    * Created Servers - `creator_id` is the logged in user's `id`
    * Joined Servers - `user_id` in the `joined_servers` join table for a `server` is the logged in user's `id`
  * `channels`
    * Created Channels - `creator_id` is the logged in user's `id`
    * Joined Server Channels - the logged in user's relevant server(s)'s `id` is the `server_id` for the relevant `channels`
  * `messages`
    * Authored Messages - `author_id` is the logged in user's `id`
    * Channel Messages - the logged in user's relevant channel(s)'s `id` is the `sendable_id` for the relevant `messages`
    * Direct Messages - 
      * either the `firstUserId` or `secondUserId` in the `direct_messages` join table for a `user` is the logged in user's `id`
      * these `direct_messages`(s)'s `id` is the `sendable_id` for the relevant `messages`
  * `users`
    * Direct Message Users - `id` is either the `firstUserId` or `secondUserId` in the `direct_messages` join table
    * `"Friends"` - `id` is either the `linking_user_id` or `linked_user_id` in the `links` join table
    * `"Pending"` or `"Blocked"` - `id` is the `linked_user_id` in the `links` join table
* `DELETE /api/session` - log out

### `users`
* `GET /api/users` - return user information for the User Search feature
* `POST /api/users` - sign up

### `servers`
* `POST /api/servers` - create a server
* `PATCH /api/servers/:id` - edit a server
* `DELETE /api/servers/:id` - remove a server

### `joined_servers`
* `POST /api/joined_servers` - create a joined_server
* `DELETE /api/joined_servers/:id` - remove a joined_server

### `channels`
* `POST /api/channels` - create a channel
* `PATCH /api/channels/:id` - edit a channel
* `DELETE /api/channels/:id` - remove a channel

### `messages`
* `POST /api/messages` - create a message
* `PATCH /api/messages/:id` - edit a message
* `DELETE /api/messages/:id` - remove a message

### `direct_messages`
* `POST /api/direct_messages` - create a direct_message
* `DELETE /api/direct_messages/:id` - remove a direct_message

### `links`

* `POST /api/links` - create a link
* `PATCH /api/links/:id` - edit a link
* `DELETE /api/links/:id` - remove a link
