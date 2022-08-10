# Backend Routes


## HTML

+ ```GET /``` - ```StaticPagesController#root```

## API Endpoints

### ```Users```
 + ```POST /api/users``` - Signs Up a user.
 + ```GET /api/users``` - Takes user to homepage.


###  ```Session```
 + ```POST /api/session``` - Log in.
 + ```DELETE /api/session``` - Log out.


### ```Posts```
 + ```GET /api/posts/``` - return posts.
 + ```GET /api/posts/:id``` - returns a specific post.
 + ```POST /api/post``` - creates a post.
 + ```DELETE /api/post/:id``` - deletes a post.
 + ```PATCH /api/post/:id``` - edits a post.


### ```Comments```
 + ```POST /api/comment``` - creates a post.
 + ```DELETE /api/comment/:id``` - deletes a post.
 + ```PATCH /api/comment/:id``` - edits a post.

