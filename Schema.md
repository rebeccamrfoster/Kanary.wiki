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

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `title`       | string    | not null              |
| `year`        | integer   | not null              |
| `duration`    | integer   | not null              |
| `genre`       | string    | not null              |
| `description` | string    | not null              |
| `director`    | string    | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

# `genres`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| `id`        | integer   | not null, primary key     |
| category    | string    | not null, indexed, unique |