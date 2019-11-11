## Component directory:
* Root
  + App
    * Nav Bar
    * Main Component
    * Footer
## Front End Routes:
* `/`
  + Home
* `/login`
  + `SessionForm`
* `/signup`
  + `SessionForm`
* `/feed`
  + `PostIndex`
    * `PostIndexItem`
* `/users/userId`
  + `UserProfileComponent`
  + `PostIndex`
    * `PostIndexItem`
* `/posts/new`
  + `PostForm`
* `/posts/postId`
  + `PostShow`
* `/posts/postId/edit`
  + `PostForm`
* `/posts/postId/comments`
  + `CommentIndex`
* `/posts/postId/comments/:commentId`
  + `CommentShow`
* `/posts/p

## Back End Routes
### Users
`GET /api/users` -returns all users for search functionality
`POST /api/users` -sign up
### Session
`GET /api/session` -login
`POST /api/session` -logout
### Posts
`GET /api/posts` - returns relevant posts filtered but search params
`GET /api/posts/:postId` - returns single post
`POST /api/posts` - creates a post
`PATCH /api/posts/:postId` - edit a post
`DELETE /api/posts/postId` - delete a post
### Likes
`POST /api/posts/:postId/likes` - likes a post
`DELETE /api/posts/:postId/likes` - unlike a post
### Comments
`POST /api/posts/:postId/comments` - creates a comment
`DELETE /api/posts/:postId/comments/commentId` - delete a comment


