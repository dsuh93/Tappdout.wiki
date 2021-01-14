# Postgres Database Schema

## `users`
| **column**        | **data type** | **details**         |
|---------------|-----------|-----------------------------|
| `id`           | integer   | not null, primary key      |
| `username`      | string    | not null, indexed, unique |
| `session_token` | string    | not null, indexed, unique |
| `password_digest` | string  | not null                  |
| `created_at`    | datetime  | not null                  |
| `updated_at`    | datetime  | not null                  |
- index on `username, unique: true`
- index on `session_token, unique: true`
- has many `checkins`
- has many `comments`
- has many `toasts`

## `checkins`
| **column**      | **data type** | **details**              |
|-------------|-----------|----------------------------------|
| `id`          | integer   | not null, primary key          |
| `rating`      | integer   | not null                       |
| `description` | string    | not null                       |
| `user_id`     | integer   | not null, indexed, foreign key |
| `drink_id`    | integer   | not null, indexed, foreign key |
| `brewery_id`  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
- `user_id` references `users`
- `drink_id` references `drinks`
- `brewery_id` references `breweries`
- index on `user_id`
- index on `drink_id`
- index on `brewery_id`
- has many `toasts`
- has many `comments`


## `drinks`
| **column**    | **data type** | **details**                   |
|---------------|---------------|-------------------------------|
| `id`          | integer       | not null, primary key         |
| `drink_name`  | string        | not null, indexed, unique     |
| `brewery_id`  | integer       | not null, indexed, foreign key|
| `abv`         | integer       | not null                      |
| `ibu`         | integer       | not null                      |
| `style`       | string        | not null                      |
| `description` | string        | not null                      |
| `created_at`  | datetime      | not null                      |
| `updated_at`  | datetime      | not null                      |
- index on `drink_name, unique: true`
- index on `brewery_id, unique: true`
- `brewery_id` references `breweries`
- has many `checkins`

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
- `brewery_name` has many `checkins`

## `toasts`
| **column**   | **data type** | **details**                    |
|--------------|---------------|--------------------------------|
| `id`         | integer       | not null, primary key          |
| `status`     | boolean       | not null                       |
| `toaster_id` | integer       | not null, indexed, foreign_key |
| `checkin_id` | integer       | not null, indexed, foreign key |
| `created_at` | datetime      | not null                       |
| `updated_at` | datetime      | not null                       |
- `toaster_id` references `users`
- `checkin_id` references `checkins`
- index on `user_id`
- index on `checkin_id`

## `comments`
| **column**   | **data type** | **details**                    |
|--------------|---------------|--------------------------------|
| `id`         | integer       | not null, primary key          |
| `body`       | string        | not null                       |
| `author_id`  | integer       | not null, indexed, foreign key |
| `checkin_id` | integer       | not null, indexed, foreign key |
| `created_at` | datetime      | not null                       |
| `updated_at` | datetime      | not null                       |
- `author_id` references `users`
- `checkin_id` references `checkins`
- index on `user_id`
- index on `checkin_id`