# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users`
* `POST /api/users` - sign up
* `GET /api/users/:user_id` - profile page 
* `PATCH /api/users/:user_id` - edit profile page
* `GET /api/users/:user_id/interests` - get all companies a user is following ?????

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `educations`
* `POST /api/educations` - creates an education 
* `PATCH /api/educations/:id` - edit an education
* `DELETE /api/education/:id` - remove an education

### `experiences`
* `POST /api/experiences` - creates an experience 
* `PATCH /api/experiences/:id` - edit an experience 
* `DELETE /api/experiences/:id` - remove an experience 

### `skills`
* `POST /api/skills` - creates a skill 
* `PATCH /api/skills/:id` - edit a skill
* `DELETE /api/skills/:id` - remove a skill

### `posts`
* `GET /api/posts` - get posts for the newsfeed (authored by 1st connections & companies)
* `POST /api/posts` - creates a post 
* `PATCH /api/posts/:id` - edit a post
* `DELETE /api/posts/:id` - remove a post

### `comments`  
* `POST /api/posts/:id/comments` - creates a comment on a post 
* `PATCH /api/posts/:id/comments/:comment_id` - edit a comment on a post
* `DELETE /api/posts/comments/:comment_id` - remove a comment on a post

### `endorsements`
* `POST /api/endorsements` - create endorsements
* `DELETE /api/endorsements/:id` - remove an endorsement

### `connections`
* `POST /api/connections` - creates a connection 
* `PATCH /api/connections/:id` - edit a connection
* `DELETE /api/connections/:id` - remove a connection

### `interests`
* `POST /api/interests` - follow a company
* `DELETE /api/interests/:id` - unfollow a company