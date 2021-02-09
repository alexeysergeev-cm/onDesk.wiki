## HTML
* `GET /StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:id` - desks index
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `desks`
* `GET /api/desk/:id `- return a desk
* `POST /api/desks` - creates a desk
* `PATCH /api/desks/:id` - edit a desk
* `DELETE /api/desks/:id` - remove a desk

### `papers`
* `POST /api/paper` - create a paper
* `DELETE /api/paper/:id` - delete a paper

### `lists`
* `POST /api/list` - create a list
* `DELETE /api/list/:id` - delete a list

### `deskMembership`
* `POST /api/deskMembership/:deskId` - join a desk
* `DELETE /api/deskMembership/:deskId` - leave a desk
* `POST /api/deskMembership/:userId` - invite a user
* `DELETE /api/deskMembership/:userId` - remove a user


