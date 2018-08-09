## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users/` - returns `current_user` information to be displayed as profile page 
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `events`
* `GET /api/events` - returns relevant events (filtered by `data`/`params`)
* `GET /api/events/:id` - returns event
* `POST /api/events`- creates an event
* `PATCH /api/events/:id` - edit an event
* `DELETE /api/events/:id` - remove an event
### `tickets`
* `GET /api/tickets` - returns `current_user`'s tickets
* `GET /api/tickets/:id` - returns ticket
* `POST /api/tickets` - create a ticket
* `PATCH /api/tickets/:id` - edit a ticket
* `DELETE /api/tickets/:id` - remove a ticket
### `categories`
* `GET /api/categories` - returns all categories
Note: categories does not have a `POST` or `DELETE` route because users cannot create or destroy categories.