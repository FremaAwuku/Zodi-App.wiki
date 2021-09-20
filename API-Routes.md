# API-Routes
----
## users
- GET api/users
- GET api/users/:userID
- POST api/users/:userID
- PUT api/users/:userId/sun
- PUT api/users/:userId/moon
- PUT api/users/:userId/picture
- GET api/users/signup
- POST api/users/signup
- GET api/users/login
- POST api/users/login

## Zodiac List
- GET api/users/:userId/zodiac_list/
- POST api/users/:userId/zodiac_list/
- PUT api/users/:userId/zodiac_list/
- DELETE api/users/:userId/zodiac_list/

##friends list 
- GET api/users/:userId/friends_list/
- POST api/users/:userId/friends_list/
- DELETE api/users/:userId/friends_list/


## posts
- GET /posts/
- GET /posts/:postID
- POST /posts/new
- PUT /posts/:postID
- DELETE /posts/:postID
- GET /posts/:postID/likes
- POST /posts/:postID/likes
- DELETE /posts/:postID/likes


## comments
- GET /comments/
- POST /comments/
- PUT /comments/:commentID
- DELETE /comments/:commentID



## likes
- GET post/:postID/likes
- POST post/:postID/likes/:likeID
- DELETE post/:postID/likes/:likeID