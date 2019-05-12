# Backend Routes

## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` 
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `listing`
* `POST /api/listings` - create a new listing
* `GET /api/listings` - returns all listings
* `GET /api/listings/:id` - returns one listing
* `PATCH /api/listings/:id` - edits one listing
* `DELETE /api/listings/:id` - deletes one listing

### `booking`
* `POST /api/bookings` - create a new booking
* `GET /api/bookings` - returns all bookings
* `GET /api/bookings/:id` - returns one booking
* `PATCH /api/bookings/:id` - edits one booking
* `DELETE /api/bookings/:id` - deletes one booking
