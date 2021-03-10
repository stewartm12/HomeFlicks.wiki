# Postgres Database Schema

## `users`
| column name     	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| `id`              	| integer   	| not null, primary key     	|
| `username`        	| string    	| not null, indexed, unique 	|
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
| `image_url`   | string    	| not null             	|
| `name`        | string    	| not null             	|
| `movie_id`    | integer   	| not null, indexed    	|
| `created_at`  | datetime  	| not null             	|
| `updated_at`  | datetime  	| not null             	|

* index on `user_id`
* index on `movie_id`

## `movies`
| column name 	| data type 	| details                   	|
|-------------	|-----------	|---------------------------	|
| `id`         	| integer   	| not null, primary key     	|
| `movie_url`   | string    	| not null, unique          	|
| `title`       | string    	| not null, indexed, unique 	|
| `description` | text      	| not null                  	|
| `year`        | integer   	| not null                  	|
| `genre_id`    | integer       | not null, indexed             |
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





