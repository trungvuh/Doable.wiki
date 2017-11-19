# Routes

## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST` `/api/users` - sign up

### `session`
* `POST` `/api/session` - log in
* `DELETE` `/api/session` - log out

### `items`
* `GET` `/api/items` - returns search-relevant items
* `GET` `/api/items/:id` - returns an item
* `POST` `/api/items` - creates an item
* `PATCH` `/api/items/:id` - edits an item
* `DELETE` `/api/items/:id` - removes an item

### `stores`
* `GET` `/api/stores` - returns search-relevant stores
* `GET` `/api/stores/:id` - returns a store

### `reviews`
* `GET` `/api/reviews` - returns search-relevant reviews
* `POST` `/api/reviews` - creates a review
* `PATCH` `/api/reviews/:id` - edits a review
* `DELETE` `/api/reviews/:id` - removes a review

## Frontend Routes

* `/` - Home Page
* `/login`
* `/signup`
* `/items/new` - create new item
* `/items/:itemId` - item show page
* `/items/:itemId/edit` - edit an item
* `/stores/storeId` - store show page