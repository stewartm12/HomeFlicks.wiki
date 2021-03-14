# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints 

### `users`
* `GET /api/users/:id` - return the user's account information
* `POST /api/users/new` - sign up

### `profiles`
* `GET /api/profiles/:id` - gets all information of a specific profile
* `PATCH api/profiles/:id` - edits a specific profile
* `POST /api/profiles` - creates a new profile
* `DELETE api/profiles/:id` - deletes a specific profile

### `genres`
* `GET /api/genres/:id` - gets a specific genre

### `movies`
* `GET /api/movies/:id` - gets a movie
