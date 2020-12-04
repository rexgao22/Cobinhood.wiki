# HTML
* GET / StaticPagesController#root

# API Endpoints
## `users`
* `PATCH /api/users/:id` - update buying power after assets are bought/sold
* `POST /api/users` - sign up
## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
## `assets`
* `GET /api/assets` -show all the assets in the user side bar
* `GET /api/assets/search/:searchBar`- returns assets from search bar query
* `GET /api/assets/:tickerSymbol` - returns an asset from ticker symbol
## `holdings`
* `POST /api/holdings` - user purchase/watch an asset
* `PATCH /api/holdings/:id` - user purchase/sell an watched/owned asset
* `DELETE /api/holdings/:id` - unwatch an asset