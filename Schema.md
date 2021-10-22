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

// genre might need to be array of genre ids: t.integer :A_options, array: true, default: []
- index on `genre_id`
  - `genre_id` references `genres` table

# `genres`

| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| `id`         | integer   | not null, primary key     |
| `name`       | string    | not null, indexed, unique |
| `created_at` | datetime  | not null                  |
| `updated_at` | datetime  | not null                  |

- index on `name, unique: true`

# `movies` and `genres` Join Table

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `movie_id`   | integer   | not null, indexed, foreign key |
| `genre_id`   | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- index on `movie_id`
  - `movie_id` references `movies` table
- index on `genre_id`
  - `genre_id` references `genres` table

# `watchlists`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `movie_id`   | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
