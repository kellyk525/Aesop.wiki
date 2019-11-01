Welcome to the Aesop wiki!

# Database Schema

## `users`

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

## `cart items`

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
** color

## `products`

| column name          | data type | details               |
|----------------------|-----------|-----------------------|
| `id`                 | integer   | not null, primary key |
| `name`               | string    | not null              |
| `size`               | string    | not null              |
| `price`              | float     | not null              |
| `category`           | string    | not null              |
| `sub_category`       | string    |                       |
| `skin_type`          | string    |                       |
| `skin_concern`       | string    |                       |
| `texture`            | string    |                       |
| `hair_type`          | string    |                       |
| `scalp_type`         | string    |                       |
| `scent_profile`      | string    |                       |
| `gifts_for`          | string    |                       |
| `description`        | text      | not null              |
| `skin_feel`          | string    |                       | -- not required for some (replaces aroma)
| `aroma`              | string    |                       | -- not required for some (replaces skin_feel)
| `application`        | string    |                       | -- may not need (same content as 'how_to_use'
| `key_ingredients`    | text      | not null              |
| 'how_to_use'         | text      | not null              |
| 'dosage'             | string    | not null              |
| 'texture'            | string    | not null              |

* index on `name`
* index on `price`
* index on `category`
* index on `sub_category`
* index on `skin_type`
* index on `skin_concern`
* index on `texture`
* index on `hair_type`
* index on `scalp_type`
* index on `scent_profile`
* index on `gifts_for`

## Aesop Design Documents

[MVP List](https://github.com/kellyk525/Aesop/wiki/Sample-State)<Enter>
[Schema](https://github.com/kellyk525/Aesop/wiki/Schema)<Enter>
[Sample State](https://github.com/kellyk525/Aesop/wiki/Sample-State)<Enter>
[Frontend routes and components](https://github.com/kellyk525/Aesop/wiki/Home/_edit)<Enter>
[Backend routes](https://github.com/kellyk525/Aesop/wiki/Home/_edit)<Enter>
