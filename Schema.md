# Postgres Database Schema

## `users`
| column name     	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| `id`              	| integer   	| not null, primary key     	|
| `email`           	| string    	| not null, indexed, unique 	|
| `password_digest` 	| string    	| not null                  	|
| `session_token`   	| string    	| not null, indexed, unique 	|
| `created_at`      	| datetime  	| not null                  	|
| `updated_at`      	| datetime  	| not null                  	|

 * index on `username, unique: true`
 * index on `username, unique: true`
 * index on `session_token, unique: true`

## `profiles`
| column name 	| data type 	| details, primary key 	|
|-------------	|-----------	|----------------------	|
| `id`          | integer       | not null, primary key |
| `user_id`     | integer   	| not null, indexed    	|
| `image_id`    | integer    	| not null, indexed    	|
| `created_at`  | datetime  	| not null             	|
| `updated_at`  | datetime  	| not null             	|

* index on `user_id`
* index on `image_id`

## `images`
| column name 	| data type 	| details                   	|
|-------------	|-----------	|---------------------------	|
| `id`         	| integer   	| not null, primary key     	|
| `image_url`   | string      	| not null                  	|
| `created_at`  | datetime   	| not null                  	|
| `updated_at`  | datetime      | not null                      |

## `profile_image`
| column name 	| data type 	| details                   	|
|-------------	|-----------	|---------------------------	|
| `id`         	| integer   	| not null, primary key     	|
| `profile_id`  | integer    	| not null, indexed 	        |
| `image_id`    | integer      	| not null, indexed             |
| `created_at`  | datetime   	| not null                  	|
| `updated_at`  | datetime      | not null, indexed             |

* index on `profile_id`
* index on `image_id`

## `movies`
| column name 	| data type 	| details                   	|
|-------------	|-----------	|---------------------------	|
| `id`         	| integer   	| not null, primary key     	|
| `title`       | string    	| not null, indexed, unique 	|
| `description` | text      	| not null                  	|
| `year`        | integer   	| not null                  	|
| `genre_id`    | integer       | not null, indexed             |
| `rating`      | integer       | not null                      |
| `created_at`  | datetime  	| not null                  	|
| `updated_at`  | datetime  	| not null                  	|

* index at `title`
* index at `genre_id`

## `genres`
| column name     	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| `id`              	| integer   	| not null, primary key     	|
| `name`        	| string    	| not null, indexed, unique 	|
| `created_at`          | datetime  	| not null                  	|
| `updated_at`          | datetime  	| not null                  	|

* index at `name`

## `movie_genre`
| column name     	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| `id`              	| integer   	| not null, primary key     	|
| `movie_id`        	| integer    	| not null, indexed       	|
| `genre_id`        	| integer    	| not null, indexed     	|
| `created_at`          | datetime  	| not null                  	|
| `updated_at`          | datetime  	| not null                  	|

* index at `movie_id`
* index at `genre_id`

## `user_movies`
| column name     	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| `id`              	| integer   	| not null, primary key     	|
| `movie_id`        	| integer    	| not null, indexed       	|
| `profile_id`        	| integer    	| not null, indexed     	|
| `created_at`          | datetime  	| not null                  	|
| `updated_at`          | datetime  	| not null                  	|

* index at `movie_id`
* index at `profile_id`