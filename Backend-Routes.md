# Backend Routes

## HTML
*  `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `session`
* `GET /api/session` - restore session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `users`
* `GET /api/users` - return user information for the User Search feature
* `POST /api/users` - sign up

### `servers`
* `GET /api/servers` - return relevant servers for the logged in user
  * "Created Servers": `creator_id` is the logged in user's `id`
  * "Joined Servers": `user_id` in the `joined_servers` join table for a `server` is the logged in user's `id`
* `GET /api/servers/:id` - return a server
* `POST /api/servers` - create a server
* `PATCH /api/servers/:id` - edit a server
* `DELETE /api/servers/:id` - remove a server

### `joined_servers`
* `POST /api/joined_servers` - create a joined_server
* `PATCH /api/joined_servers/:id` - edit a joined_server
* `DELETE /api/joined_servers/:id` - remove a joined_server

### `channels`
* `GET /api/channels` - return relevant channels for the logged in user
  * "Created Channels": `creator_id` is the logged in user's `id`
  * "Joined Server Channels": the logged in user's relevant server(s)'s `id` is the `server_id` for the relevant `channels`
* `POST /api/channels` - create a channel
* `PATCH /api/channels/:id` - edit a channel
* `DELETE /api/channels/:id` - remove a channel

### `messages`
* `GET /api/messages` - return relevant messages for the logged in user: ( channel messages of relevant servers)
  * "Authored Messages": `author_id` is the logged in user's `id`
  * "Channel Messages": the logged in user's relevant channel(s)'s `id` is the `sendable_id` for the relevant `messages`
  * "Direct Messages": 
    * either the `firstUserId` or `secondUserId` in the `direct_messages` join table for a `user` is the logged in user's `id`
    * these `direct_messages`(s)'s `id` is the `sendable_id` for the relevant `messages`
* `POST /api/messages` - create a message
* `PATCH /api/messages/:id` - edit a message
* `DELETE /api/messages/:id` - remove a message

### `direct_messages`
* `POST /api/direct_messages` - create a direct_message
* `PATCH /api/direct_messages/:id` - edit a direct_message
* `DELETE /api/direct_messages/:id` - remove a direct_message

### `links`
* `GET /api/links` - return relevant `users` for the logged in user depending on the `link` type:
  * `"Friends"`: `linking_user_id` or `linked_user_id` is the logged in user's `id`
  * `"Pending"` or `"Blocked"`: `linking_user_id` is the logged in user's `id`
* `POST /api/links` - create a link
* `PATCH /api/links/:id` - edit a link
* `DELETE /api/links/:id` - remove a link
