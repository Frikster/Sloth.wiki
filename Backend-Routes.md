## HTML
- `GET / StaticPagesController#root`

## API Endpoints
### `users`
- `POST /api/users` - sign up
### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out
### `channels`
- `GET /api/channels` - returns relevant channels (filtered by data/params)
- `GET /api/channels/:id` - returns channel
- `POST /api/channels` - creates a channel
- `PATCH /api/channels/:id` - edit a channel
- `DELETE /api/channels/:id` - remove a channel
### `messages`
- `GET /api/messages` - returns relevant messages (filtered by data/params)
- `GET /api/messages/:id` - returns message
- `POST /api/messages` - creates a message
- `PATCH /api/messages/:id` - edit a message
- `DELETE /api/messages/:id` - remove a message

(I'm unsure whether it's better for message routes to be nested under channel routes? It can be done without nesting or maybe I'm thinking in Rails and not in React)