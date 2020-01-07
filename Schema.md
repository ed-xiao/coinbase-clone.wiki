# Database Schema

## `users`

| column        | data type           | details  |
| ------------- |:-------------:| ----- |
| `id`            | integer       | not null, primary key |
| `username`     | string        | not null, indexed, unique |
| `email` | string      | not null, indexed, unique |
| `password_digest` | string      | not null |
| `session_token` | string      | not null, indexed, unique |
| `created_at` | datetime      | not null |
| `updated_at` | datetime      | not null |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `cryptos`
| column        | data type           | details  |
| ------------- |:-------------:| ----- |
| `id` | integer       | not null, primary key |
| `symbol` | string        | not null, unique |
| `name` | string      | not null, unique |
| `price` | float      |  |
| `created_at` | datetime      | not null |
| `updated_at` | datetime      | not null |

## `portfolios`
| column        | data type           | details  |
| ------------- |:-------------:| ----- |
| `id` | integer       | not null, primary key |
| `user_id` | integer        | not null, indexed, foreign key |
| `crypto_id` | integer      | not null, indexed, foreign key |
| `units` | float      | not null |
| `created_at` | datetime      | not null |
| `updated_at` | datetime      | not null |
* `user_id` references `users`
* `crypto_id` references `cryptos`
* index on `[:user_id, :crypto_id], unique: true`

## `transactions`
| column        | data type           | details  |
| ------------- |:-------------:| ----- |
| `id` | integer       | not null, primary key |
| `user_id` | integer        | not null, indexed, foreign key |
| `crypto_id` | integer        | not null, indexed, foreign key |
| `units` | float        | not null |
| `price` | float        | not null |
| `transaction_type` | string        | not null |
| `created_at` | datetime      | not null |
| `updated_at` | datetime      | not null |
* `user_id` references `users`
* `crypto_id` references `cryptos`
* index on `user_id`

WILL REMOVE BELOW TABLE
## `watchlist_membership`
| column        | data type           | details  |
| ------------- |:-------------:| ----- |
| `id` | integer       | not null, primary key |
| `user_id` | integer        | not null, indexed, foreign key |
| `watchlist_id` | integer      | not null, indexed, foreign key |
| `created_at` | datetime      | not null |
| `updated_at` | datetime      | not null |
* `user_id` references `users`
* `watchlist_id` references `watchlists`
* index on `[:user_id, :watchlist_id], unique: true`

## `watchlists`
| column        | data type           | details  |
| ------------- |:-------------:| ----- |
| `id` | integer       | not null, primary key |
| `user_id` | integer       | not null, foreign key |
| `crypto_id` | integer        | not null, indexed, foreign key |
| `created_at` | datetime      | not null |
| `updated_at` | datetime      | not null |
* `user_id` references `users`
* `crypto_id` references `cryptos`