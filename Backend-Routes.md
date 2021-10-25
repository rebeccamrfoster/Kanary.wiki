# Backend Routes

## HTML
- `GET /` `StaticPagesController#root`

## API Endpoints

### `session`
- `POST /api/sessions` -- login and create new session
- `DELETE /api/sessions` -- logout and destroy session

### `users`
- `POST /api/users` -- sign up and create new user
- `GET /api/users/:id` -- returns information for a single user with the given id

### `movies`
- `GET /api/movies` -- returns all movies in the database
- `GET /api/movies/:id` -- returns information for a single movie with the given id

### `genres`
- `GET /api/genres` -- returns all genres in the database
- `GET /api/genres/:id` -- returns single genre with the given genre id

### `moviegenres`
- `GET /api/genres/:genre_id/moviegenres` -- returns all movies associated with the given genre id
- `GET /api/genres/:genre_id/moviegenres/:id` -- returns single movie associated with the given genre id

### `watchlists`
- `GET /api/users/:user_id/watchlists` -- returns all movies associated with the given user id
- `GET /api/users/:user_id/watchlists/:id` -- returns single movie with the given id associated with the given user id
- `POST /api/users/:user_id/watchlists` -- adds movie to the user's watchlist
- `DELETE /api/users/:user_id/watchlists/:id` -- removes movie with the given id from the user's watchlist
