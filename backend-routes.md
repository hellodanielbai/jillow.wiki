# Backend Routes

## HTML
- `GET /` - `StaticPagesController#root`

## API Endpoints
### `users`
- `GET /api/users` - returns the user information
- `POST /api/users` - sign up
- `GET /api/users/:id` - show the user information
- `DELETE /api/users` - delete user
### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out
### `listings`
- `GET /api/listings` - returns relevant listings
- `GET /api/listings/:id` - returns listing
- `POST /api/listings` - creates a listing
- `PATCH /api/listings/:id` - edit a listing
- `DELETE /api/listings/:id` - remove a listing
### `likes`
- `POST /api/likes` - like a listing
- `DELETE /api/likes/:id` - unlike a listing
### `reviews`
- `POST /api/reviews` - create a review for a listing
- `PATCH /api/reviews/:id` - edit a review for a listing
- `DELETE /api/reviews/:id` - delete a review for a listing

