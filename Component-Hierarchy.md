# React Component Hierarchy

## Session
+ `SessionFormContainer` + `SessionForm`
  + Route: `/`
  + State: errors.login

## User
+ `UserFormContainer` + `UserForm`
  + Route: `/`

+ `UserShowContainer` + `UserShow`
  + Route: `/users/:userId`

## Nav Search

+ `UserSearchIndexContainer` + `UserSearchIndex`
  + `UserSearchIndexItem`
  + Route: All Pages

## Post
+ `PostFormContainer` + `PostForm`
  Route: `/` and `/users/userId`

+ `PostIndexContainer` + `PostIndex`
  + `PostIndexItem`
  Route: `/` and `/users/userId`

## Friend Search
+ `FriendSearchIndexContainer` + `FriendSearchIndex`
  + `FriendSearchIndexItem`
  + Route: All Pages

## Friends
+ `UserFriendsContainer` + `UserFriends`
  + `UserFriendsItem`
  + Route: `/api/users/:userId/friends`

## Friend Request
+ `FriendRequestContainer` + `FriendRequest`
  + `FriendRequestItem`

## About
+ `AboutUserIndexContainer` + `AboutUserIndex`
    + `AboutUserList`
      + `AboutUserListShow`
      + Route: `/api/users/userId/about`

## Post
+ `PostIndexContainer` + `PostIndex`
  +  `PostIndexList`
  + Route: `/` and `/api/users/:userId`
+ `PostFormContainer` + `PostForm`
  + Route: `/` and `/api/users/:userId`

## Comment
+ `CommentFormContainer` + `CommentForm`
+ `CommentIndexContainer` + `CommentIndex`
  + `CommentIndexItem`

## Messages
+ `MessagesIndexContainer` + `MessagesIndex`
  +  `MessagesIndexItem`

## Notification
+ `NotificationIndexContainer` + `NotificationIndex`
  + `NotificationIndexItem`
