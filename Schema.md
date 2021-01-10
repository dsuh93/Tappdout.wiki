# Postgres Database Schema

## `users`
| **column**        | **data type** | **details**                   |
|---------------|-----------|---------------------------|
| `id`           | integer   | not null, primary key     |
| `username`      | string    | not null, indexed, unique |
| `session_token` | string    | not null, indexed, unique |
| `password_digest` | string  | not null                  |
| `created_at`    | datetime  | not null                  |
| `updated_at`    | datetime  | not null                  |
- index on `username, unique: true`
- index on `session_token, unique: true`
- `user` has many `checkins`
- `user` has many `comments`
- `user` has many `toasts`

## `checkins`
| **column**      | **data type** | **details**                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `rating`      | integer   | not null                       |
| `description` | string    | not null                       |
| `user_id`     | integer   | not null, indexed, foreign key |
| `drink_id`    | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
- `user_id` references `users`
- `drink_id` references `drinks`
- index on `user_id`
- index on `drink_id`
- `checkin` has many `toasts`
- `checkin` has many `comments`


## `drinks`
| **column**    | **data type** | **details**               |
|---------------|---------------|---------------------------|
| `id`          | integer       | not null, primary key     |
| `drink_name`  | string        | not null, indexed, unique |
| `brewery_id`  | integer       | not null, indexed, unique |
| `abv`         | integer       | not null                  |
| `ibu`         | integer       | not null                  |
| `style`       | string        | not null                  |
| `description` | string        | not null                  |
| `created_at`  | datetime      | not null                  |
| `updated_at`  | datetime      | not null                  |
- index on `drink_name, unique: true`
- index on `brewery_id, unique: true`
- `brewery_id` references `breweries`
- `drink` has many `checkins`

## `breweries`
| **column**        | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `brewery_name`    | string        | not null, indexed, unique |
| `brewery_type`    | string        | not null, indexed         |
| `country`         | string        | not null, indexed         |
| `city`            | string        | not null, indexed         |
| `state`           | string        | not null, indexed         |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |
- index on `brewery_name, unique: true`
- index on `brewery_type`
- index on `country`
- index on `city`
- index on `state`
- `brewery_name` has many `drinks`
- `brewery_name` has many `checkins` through `drinks`

## `toasts`
| **column**   | **data type** | **details**               |
|--------------|---------------|---------------------------|
| `id`         | integer       | not null, primary key     |
| `status`     | boolean       | not null                  |
| `user_id`    | integer       | not null, indexed, unique |
| `checkin_id` | integer       | not null, indexed, unique |
| `created_at` | datetime      | not null                  |
| `updated_at` | datetime      | not null                  |
- `user_id` references `users`
- `checkin_id` references `checkins`
- index on `user_id, unique: true`
- index on `checkin_id, unique: true`

## `comments`
| **column**   | **data type** | **details**               |
|--------------|---------------|---------------------------|
| `id`         | integer       | not null, primary key     |
| `body`       | string        | not null                  |
| `user_id`    | integer       | not null, indexed, unique |
| `checkin_id` | integer       | not null, indexed, unique |
| `created_at` | datetime      | not null                  |
| `updated_at` | datetime      | not null                  |
- `user_id` references `users`
- `checkin_id` references `checkins`
- index on `user_id, unique: true`
- index on `checkin_id, unique: true`