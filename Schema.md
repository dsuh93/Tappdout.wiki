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
- brewery_id references breweries, indexed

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
- drink_name is indexed and unique
- brewery_id references breweries, indexed

## `breweries`
| **column**        | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `brewery_name`    | string        | not null, indexed, unique |
| `brewery_type`    | string        | not null, indexed         |
| `brewery_country` | string        | not null, indexed         |
| `city`            | string        | not null, indexed         |
| `state`           | string        | not null, indexed         |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |
- brewery_name is unique
- brewery_type, brewery_country, city, and state are indexed

## `toasts`
| **column**   | **data type** | **details**               |
|--------------|---------------|---------------------------|
| `id`         | integer       | not null, primary key     |
| `status`     | boolean       | not null                  |
| `user_id`    | integer       | not null, indexed, unique |
| `checkin_id` | integer       | not null, indexed, unique |
| `created_at` | datetime      | not null                  |
| `updated_at` | datetime      | not null                  |
- user_id references users, indexed and unique
- checkin_id references checkins, indexed and unique

## `comments`
| **column**   | **data type** | **details**               |
|--------------|---------------|---------------------------|
| `id`         | integer       | not null, primary key     |
| `body`       | string        | not null                  |
| `user_id`    | integer       | not null, indexed, unique |
| `checkin_id` | integer       | not null, indexed, unique |
| `created_at` | datetime      | not null                  |
| `updated_at` | datetime      | not null                  |
- user_id references users, indexed and unique
- checkin_id references checkins, indexed and unique