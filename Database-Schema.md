## `users`

| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null, unique          |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many posts`
* `has_many comments_made`


## `posts`

| **column name**   | **data type** | **details**                            |
|-------------------|---------------|----------------------------------------|
| `id`              | integer       | not null, primary key                  |
| `title`           | string        | not null                               |
| `body`            | string        | not null.                              |
| `user_id`         | integer       | not null, indexed, unique, foreign key |
| `created_at`      | datetime      | not null                               |
| `updated_at`      | datetime      | not null                               |

* index on `user_id, unique: true`
* `user_id` references `users`
* `belongs_to user`
* `has_many comments`


## `comments`

| **column name**   | **data type** | **details**                            |
|-------------------|---------------|----------------------------------------|
| `id`              | integer       | not null, primary key                  |
| `body`            | string        | not null                               |
| `user_id`         | integer       | not null, indexed, unique, foreign key |
| `post_id`         | integer       | not null, indexed, unique, foreign key |
| `created_at`      | datetime      | not null                               |
| `updated_at`      | datetime      | not null                               |

* index on `user_id, unique: true`
* index on `post_id, unique: true`
* `user_id` references `users`
* `post_id` references `posts`
* `belongs_to commenter`
* `belongs_to post`