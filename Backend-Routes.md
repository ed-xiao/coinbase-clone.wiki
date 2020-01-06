## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### `users`
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `cryptos`
* `GET /api/cryptos` - returns crypto information
* `GET /api/cryptos/:symbol` - return single crypto information

### `transactions`
* `GET /api/transactions` - returns user's transactions
* `GET /api/transactions/:id` - returns a specific transaction
* `POST /api/transactions` - adds a transaction
* `PATCH /api/transactions/:id` - updates a transaction
* `DELETE /api/transactions/:id` - removes a transaction


### `watchlist`
* `GET /api/watchlist` - returns cryptos in user's watchlist
* `POST /api/watchlist` - adds crypto to user's watchlist
* `DELETE /api/watchlist/:id` - removes crypto from user's watchlist