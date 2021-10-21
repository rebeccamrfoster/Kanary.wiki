# Postgres Database Schema

# `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `email, unique: true`
- index on `session_token, unique: true`

# `movies`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `year`        | integer   | not null                       |
| `duration`    | integer   | not null                       |
| `genre_id`    | integer   | not null, indexed, foreign_key |
| `description` | string    | not null                       |
| `director`    | string    | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- index on `genre_id`

# `genres`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| `id`        | integer   | not null, primary key     |
| `name`      | string    | not null, indexed, unique |

- index on `name, unique: true`

# `movie_genre`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `movie_id`  | integer   | not null, indexed, foreign key |
| `genre_id`  | integer   | not null, indexed, foreign key |

- index on `movie_id`
- index on `genre_id`

# `watchlists`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `user_id`   | integer   | not null, indexed, foreign key |
| `movie_id`  | integer   | not null, indexed, foreign key |
