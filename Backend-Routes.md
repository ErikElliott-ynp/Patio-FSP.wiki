## HTML

* `GET /` `StaticPagesController#root` 

## API Endpoints

### `users`
* `GET /api/users` - returns user information for displayed posts and comments and for  the search feature 
* `GET /api/users/:id` - returns user information for profile
* `POST /api/users` - sign up 
* `PATCH /api/user/:id` - update user profile info

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `posts`
* `GET /api/posts` - returns all relevant posts
* `GET /api/post/:id` - returns a post
* `POST /api/posts` - creates a post
* `PATCH /api/posts/:id` - edits a post by creator
* `DELETE /api/posts/:id` - removes a post

### `comments`
* `GET /api/comments` - returns all relevant comments 
* `POST /api/comments` - creates a comment
* `PATCH`/api/comments/:id` - updates a comment
* `DELETE /api/comment/:id` - removes a comment

### `likes`
* `POST /api/posts/:post_id/likes` - likes a post
* `DELETE /api/posts/:post_id/likes` - unlikes a post
* `POST /api/comments/:comment_id/likes` - likes a comment
* `DELETE /api/comments/:comment_id/likes` - unlikes a comment