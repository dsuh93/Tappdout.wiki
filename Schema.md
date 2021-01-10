# Postgres Database Schema

## `users`
| **column**        | **data type** | **details**                   |
|---------------|-----------|---------------------------|
| `id`           | integer   | not null, primary key     |
| `username`      | string    | not null, indexed, unique |
| `session_token` | string    | not null, indexed, unique |
| `created_at`    | datetime  | not null                  |
| `updated_at`    | datetime  | not null                  |
- index on username, unique: true
- index on email, unique: true
- index on session_token, unique: true

## checkins

- author_id references users
- index on author_id

## toast

- user_id references users
- checkin_id references checkins
- index on [:checkin_id, :user_id], unique: true