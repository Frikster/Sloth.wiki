## HTML
- GET / StaticPagesController#root

## API Endpoints
### `users`
- `POST /api/users` - sign up
### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out
### `channels`
- GET /api/channels - returns relevant channels (filtered by data/params)
- GET /api/channels/:id - returns channel
- POST /api/channels - creates a channel
- PATCH /api/channels/:id - edit a channel
- DELETE /api/channels/:id - remove a channel
### `messages`
- GET /api/channels - returns relevant messages (filtered by data/params)
- GET /api/channels/:id - returns message
- POST /api/channels - creates a message
- PATCH /api/channels/:id - edit a message
- DELETE /api/channels/:id - remove a message


- POST /api/messages/:message_id/likes - like a chirp
- DELETE /api/messages/:message_id/likes - unlike a chirp


Note: likes does not include a GET route because we will have these routes render the api/chirps/show.json.jbuilder view. See Sample State.