Welcome to the Aesop wiki!

# Database Schema

## users

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| 'id'              | integer   | not null, primary key     |
| 'first_name'      | string    | not null                  |
| 'last-name'       | string    | not null                  |
| 'email'           | string    | not null                  |
| 'birthday'        | string    | not null                  |
| 'password_digest' | string    | not null                  |
| 'session_token'   | string    | not null, indexed, unique |

## cart items

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| 'id'         | integer   | not null, primary key |
| 'user_id'    | integer   | not null              |
| 'product_id' | integer   | not null              |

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