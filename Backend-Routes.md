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

### `links`
* `GET /api/links` - return relevant `users` for the logged in user depending on the `link` type:
  * `"Friends"`: `linking_user_id` or `linked_user_id` is the logged in user's `id`
  * `"Pending"` or `"Blocked"`: `linking_user_id` is the logged in user's `id`
* `GET /api/links:id` - return a link
* `POST /api/links` - create a link
* `PATCH /api/links/:id` - edit a link
* `DELETE /api/links/:id` - remove a link

### `messages`
* `GET /api/messages` - return relevant messages for the logged in user: ( channel messages of relevant servers)
  * "Authored Messages": `author_id` is the logged in user's `id`
  * "Received Direct Messages": `receipient_id` in the `direct_messages` join table for a `message` is the logged in user's `id`
  * "Server Channel Messages":
    * the logged in user's relevant server(s)'s `id` is the `server_id` in the `channels` table
    * these channel(s)'s `id` is the `channel_id` in the `channel_messages` join table for a `message`
* `GET /api/messages:id` - return a message
* `POST /api/messages` - create a message
* `PATCH /api/messages/:id` - edit a message
* `DELETE /api/messages/:id` - remove a message

### `servers`
* `GET /api/servers` - return relevant servers for the logged in user
  * "Created Servers": `creator_id` is the logged in user's `id`
  * "Joined Servers": `user_id` in the `joined_servers` join table for a `server` is the logged in user's `id`
* `GET /api/servers:id` - return a server
* `POST /api/servers` - create a server
* `PATCH /api/servers/:id` - edit a server
* `DELETE /api/servers/:id` - remove a server

