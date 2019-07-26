## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| gender          | string    |                           |
| location_id     | integer   | indexed                   |
| workplace_id    | integer   | indexed                   |
| education_id    | string    | indexed                   |
| bio             | text      |                           |
| birth_date      | datetime  |                           |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* add_index to `email`, `unique: true`
* add_index to `session_token`, `unique: true`
* add_index to `location_id`
* add_index to `workplace_id`
* add_index to `education_id`
* `location_id` refers to `locations`
* `workplace_id` refers to `workplaces`
* `education_id` refers to `educations`


## `photos`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| url             | string    | not null                  |
| user_id         | integer   | not null, indexed         |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* add_index to user_id, unique: true
* this is for both the profile picture and the cover picture. 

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

## `posts`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| body            | text      | not null                  |
| author_id       | integer   | not null, indexed         |
| user_id         | integer   | not null, indexed         |
| text            | boolean   | default: true             |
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
* add_index to `author_id`
* add_index to `post_id`
* add_index to `parent_comment_id`
* `author_id` refers to `users`
* `post_id` refers to `posts`


## `post_likes`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| post_liker_id | integer | not null, indexed |
| post_id  | integer | not null, indexed |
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
* add_index to `comment_liker_id`
* add_index to `comment_id`
* add_index to `[comment_liker_id, comment_id], unique: true`
* `comment_liker_id` refers to `users`
* `comment_id` refers to `posts`

## `friend_requests`
_for pending friend requests_

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| requester_id    | integer   | not null, indexed |
| requested_friend_id  | integer | not null, indexed |
* add_index to `requester_id`
* add_index to `requested_friend_id`
* add_index to `[requester_id, requested_friend_id], unique: true`
* `requester_id` refers to `users`
* `requested_friend_id` refers to `users`
(for pending friend requests)


## `friendships`
_for accepted friend requests_

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| requester_id | integer | not null, indexed |
| requested_friend_id  | integer | not null, indexed |
* add_index to `requester_id`
* add_index to `requested_friend_id`
* add_index to `[requester_id, requested_friend_id], unique: true`
* `requester_id` refers to `users`
* `requested_friend_id` refers to `users`
