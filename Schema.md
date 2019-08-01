## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| gender          | string    | not null                  |
| location        | string    |                           |
| workplace       | string    |                           |
| education       | string    |                           |
| current_city    | string    |                           |
| hometown        | string    |                           |
| bio             | text      |                           |
| birth_date      | datetime  | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* add_index to `email`, `unique: true`
* add_index to `session_token`, `unique: true`

## `posts`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| body            | text      | not null                  |
| author_id       | integer   | not null, indexed         |
| user_id         | integer   | not null, indexed         |
| media_url       | string    |                           |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* add_index to `author_id`
* add_index to `user_id`
* `author_id` refers to `users` (who authored this post)
* `user_id` refers to `users` (to whom the post belongs)
* `text` refers to whether or not the post is of text (true)  or if it's photo/video (false). If it is not text, the `body` will contain a URL instead of a normal post body.

## `comments`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| body              | text    | not null          |
| author_id         | integer | not null, indexed |
| post_id           | integer | not null, indexed |
| parent_comment_id | integer | optional, indexed |
| media_url       | string    |                           |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* add_index to `author_id`
* add_index to `post_id`
* add_index to `parent_comment_id`
* `author_id` refers to `users`
* `post_id` refers to `posts`

## `friendships`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| requester_id | integer | not null, indexed |
| requested_friend_id  | integer | not null, indexed |
| status          | string    | not null, default: "pending"|
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* add_index to `requester_id`
* add_index to `requested_friend_id`
* add_index to `[requester_id, requested_friend_id], unique: true`
* `requester_id` refers to `users`
* `requested_friend_id` refers to `users`

# BONUSES
## `workplaces`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| name            | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## `educations`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| name            | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## `locations`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| name            | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## `post_likes`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| post_liker_id | integer | not null, indexed |
| post_id  | integer | not null, indexed |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* add_index to `post_liker_id`
* add_index to `post_id`
* add_index to `[post_liker_id, post_id], unique: true`
* `post_liker_id` refers to `users`
* post_id `refers` to `posts`


## `comment_likes`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| comment_liker_id | integer | not null, indexed |
| comment_id  | integer | not null, indexed |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* add_index to `comment_liker_id`
* add_index to `comment_id`
* add_index to `[comment_liker_id, comment_id], unique: true`
* `comment_liker_id` refers to `users`
* `comment_id` refers to `posts`