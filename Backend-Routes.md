## HTML

* `GET /` `StaticPagesController#root`

## Users

* `POST /api/users` `UsersController#create` - a user signs up and creates an account in the database. returns the user's information. 
* ```GET /api/user/:user_id``` `UsersController#show` - returns the user's profile information, such as first and last names, birth date, profile picture url, photos
* `GET /api/users` `UsersController#index` - returns a list of all the users, ideally for a search

## Session
* `POST /api/session` `SessionsController#create`- user log in
* `DELETE /api/session` `SessionsController#destroy`- user logs out

## Posts
* `GET /api/users/:user_id/posts` `PostsController#index` - returns all the posts that are made to a user's timeline. 
* 'POST /api/users/:user_id/posts` `PostsController#create` - creates a post and returns the post information
* 'PATCH /api/users/:user_id/posts/:post_id` `PostsController#update` - updates a post and returns the updated post information
* 'DELETE /api/users/:user_id/posts/:post_id` `PostsController#destroy` - deletes a post from the database, along with all the comments on the post

## Comments
* 