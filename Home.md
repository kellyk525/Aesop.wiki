Welcome to the Aesop wiki!

# Database Schema

## users

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `first_name`      | string    | not null                  |
| `last-name`       | string    | not null                  |
| `email`           | string    | not null                  |
| `title`           | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `email`, unique: true
* index on `session_token`, unique: true

## cart items

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null              |
| `product_id` | integer   | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

* `user_id` references `users`
* index on `user_id`
* `product_id` references `products`
* index on `product_id`

## products

| column name          | data type | details               |
|----------------------|-----------|-----------------------|
| 'id'                 | integer   | not null, primary key |
| 'name'               | string    | not null              |
| 'color'              | string    | not null              |
| 'size'               | string    | not null              |
| 'price'              | string    | not null              |
| 'category'           | string    | not null              |
| 'ingredients'        | text      | not null              |
| 'how_to_use_product' | string    | not null              |

[Link to description](https://GitHub.com)