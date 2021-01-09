# Postgres Database Schema

## users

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