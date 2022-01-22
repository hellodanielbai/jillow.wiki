# Postgres Database Schema

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`
- `has_many listings`
- `has_many likes`

## `listings`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `address`     | string    | not null                       |
| `price`       | integer   | not null                       |
| `bd`          | integer   | not null                       |
| `ba`          | float     | not null                       |
| `sqft`        | integer   | not null                       |
| `lister_id`   | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- `lister_id` references `users`
- index on `lister_id`
- `belongs_to lister`

## `likes`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `listing_id`  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- `user_id` references `users`
- `listing_id` references `listings`
- index on `[:listing_id, :user_id], unique: true`
- `belongs_to user`
- `belongs_to listing`

## `reviews`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `listing_id`  | integer   | not null, indexed, foreign key |
| `body`        | string    | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- `user_id` references `users`
- `listing_id` references `listings`
- index on `[:listing_id, :user_id], unique: true`
- `belongs_to user`
- `belongs_to listing`