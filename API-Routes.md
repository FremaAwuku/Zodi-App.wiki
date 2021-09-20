# API-Routes
----
## users
- GET api/users
- GET api/users/:userID
- POST api/users/:userID
- PUT api/users/:userId/sun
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
- POST api/users/:userId/zodiac_list/compatibility 

## Friends Request
- GET api/users/:userId/friend_request
- POST api/users/:userId/friend_request
- DELETE api/users/:userId/friend_request

## Friends List 
- GET api/users/:userId/friends_list/
- POST api/users/:userId/friends_list/
- DELETE api/users/:userId/friends_list/


## Horoscope Feed
- GET api/posts/
- GET api/posts/:postID
- POST api/posts/new
- PUT api/posts/:postID
- DELETE api/posts/:postID


## comments
- GET api/posts/:postID/comments/
- POST api/posts/:postID/comments/
- PUT api/posts/:postID/comments/:commentID
- DELETE api/posts/:postID/comments/:commentID



## likes
- GET post/:postID/likes
- POST post/:postID/likes/:likeID
- DELETE post/:postID/likes/:likeID