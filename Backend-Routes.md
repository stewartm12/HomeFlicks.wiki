# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints 

### `users`
* `GET /api/users/:user_id` - return the user's account information
* `POST /api/users/new` - sign up
* `GET /api/users/:user_id/movies` - returns the user's list of movies

### `genres`
* `GET /api/genres/:id` - gets a specific genre

### `movies`
* `GET /api/movies/:id` - gets a movie
