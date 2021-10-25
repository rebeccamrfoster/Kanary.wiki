# Backend Routes

## HTML
- `GET /` `StaticPagesController#root`

## API Endpoints

### `session`
- `POST /api/sessions` -- login and create new session
- `DELETE /api/sessions` -- logout and destroy session

### `users`
- `POST /api/users` -- sign up and create new user

### `movies`
- `GET /api/movies` -- returns all movies in the database, organized by genre
- `GET /api/movies/:id` -- returns a single movie with the given id



### `genres`

### `watchlists`
