# Backend Routes

## HTML
*  `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
* `POST /api/users` - sign up

### `session`
* `GET /api/session` - restore session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `messages`
* `POST /api/messages` - creates a message
* `PATCH /api/messages/:id` - edit a message
* `DELETE /api/messages/:id` - remove a message

### `servers`

### `links`