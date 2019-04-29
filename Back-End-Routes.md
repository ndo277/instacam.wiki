## HTML
  *  `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
  * `POST /api/users` - sign up

### `followings`
  * `GET /api/users/:id/followings` - return index of followees
  * `POST /api/users/:id/followings` - create following
  * `DELETE /api/users/:id/followings` - remove following

### `followers`
  * `GET /api/users/:id/followers` - return index of followers

### `session`
  * `POST /api/session` - login
  * `DELETE /api/session` - logout

### `posts`
  * `GET /api/posts` - return filtered posts
  * `GET /api/posts/:id` - return post
  * `POST /api/posts` - create post
  * `PATCH /api/posts/:id` - edit post
  * `DELETE /api/posts/:id` - remove post

### `comments`
  * `POST /api/posts/:post_id/comments` - create comment on post
  * `DELETE /api/posts/:post_id/comments/:id` - remove comment on post
