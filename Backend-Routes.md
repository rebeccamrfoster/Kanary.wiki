# Backend Routes

## HTML
- `GET /` `StaticPagesController#root`

## API Endpoints

### `session`
- `POST /api/session` -- login and create new session
- `DELETE /api/session` -- logout and destroy session

### `users`
- `POST /api/users` -- sign up and create new user
- `GET /api/users/:id` -- returns information for a single user with the given id

### `movies`
- `GET /api/movies` -- returns all movies in the database
- `GET /api/movies/:id` -- returns information for a single movie with the given id
  - Can use `has_many genres through moviegenres` association to access all the genres of a single movie

### `genres`
- `GET /api/genres` -- returns all genres in the database
- `GET /api/genres/:id` -- returns information for a single genre with the given id
  - Can use `has_many movies through moviegenres` association to access all the movies of a single genre

### `watchlists`
- `GET /api/watchlists` -- returns all movies on the current user's watchlist
- `GET /api/watchlist/:id` -- returns information for a single watchlist item with the given id
- `POST /api/watchlists` -- adds a movie to the current user's watchlist
- `DELETE /api/watchlists/:id` -- removes the watchlist item with the given id from the current user's watchlist
