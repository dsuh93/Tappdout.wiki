# Postgres Database Schema

## `users`
| **column**        | **data type** | **details**                   |
|---------------|-----------|---------------------------|
| `id`           | integer   | not null, primary key     |
| `username`      | string    | not null, indexed, unique |
| `session_token` | string    | not null, indexed, unique |
| `password_digest` | string  | not null
| `created_at`    | datetime  | not null                  |
| `updated_at`    | datetime  | not null                  |
- index on username, unique: true
- index on session_token, unique: true

## `checkins`
| **column**      | **data type** | **details**                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `rating`      | integer   | not null                       |
| `description` | string    | not null                       |
| `user_id`     | integer   | not null, indexed, foreign key |
| `drink_id`    | integer   | not null, indexed, foreign key |
| `brewery_id`  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
- user_id references users, indexed
- drink_id references drinks, indexed

## `drinks`
| **column**    | **data type** | **details**               |
|---------------|---------------|---------------------------|
| `id`          | integer       | not null, primary key     |
| `drink_name`  | string        | not null, indexed, unique |
| `brewery_id`  | integer       | not null, indexed         |
| `abv`         | integer       | not null                  |
| `ibu`         | integer       | not null                  |
| `style`       | string        | not null                  |
| `description` | string        | not null                  |
| `created_at`  | datetime      | not null                  |
| `updated_at`  | datetime      | not null                  |
- user_id references users
- checkin_id references checkins
- index on [:checkin_id, :user_id], unique: true

## `brewery`
