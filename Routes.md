# Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns user information for User Search bar
+ `POST /api/users` - sign up
+ `GET /api/users/:userId` - returns signed in user info for profile fill in
+ `GET /api/users/:userId/friends` - returns a list of the user friends
+ `GET /api/users/:userId/posts` - return list of post own by user
+ `GET /api/users/:userId/friends/posts` - all post of the user friends

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `posts`
+ `GET /api/posts/:postId/comments` -  All comments associated with the post

### `comments`
+ `GET /api/comments/:commentId/comments` - All comments replied to a comment

## Frontend Routes
+ `/` - signup/login (user is logged out)
+ `/` - newsfeed, homepage (user is logged in)
+ `/users/:userId` - user profile/timeline
+ `/users/:userId/about` - Information about the user
+ `/users/:userId/friends` - List all friends
