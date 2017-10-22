# Routes

# HTML

* GET / StaticPagesController#root

# API Endpoints

## users
* GET /api/users - returns user information for User Search bar
* POST /api/users - sign up

## session
* POST /api/session - log in
* DELETE /api/session - log out

## posts
* GET /api/posts - 

# Frontend Routes
* / - signup/login (user is logged out)
* / - newsfeed, homepage (user is logged in)
* /users/:userId - user profile/timeline
* /users/:userId/about - Information about the user
* /users/:userId/friends - List all friends