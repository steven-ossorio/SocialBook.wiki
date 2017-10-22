Database Schema

|users|
|:---:|
|first_name|
|last_name|
|email|
|dob|
|sex|
|avatar|
|password_digest|
|session_token|
|created_at|
|update_at|

|posts|
|:---:|
|owner_id|
|text|
|created_at|
|updated_at|

|comments| 
|:---:| 
|owner_id| 
|post_id| 
|text|
|created_at|
|updated_at|

|friend_requests|
|:---:|
|requester_id|
|receiver_id|
|status|
|created_at|
|updates_at|

|followers|
|:---:|
|follower_id|
|followee_id|
|created_at|
|updates_at|

|albums| 
|:---:| 
|owner_id| 
|name| 
|description|
|location|
|created_at|
|updated_at|

|photos|
|:---:|
|owner_id|
|album_id|
|comment_id|
|post_id|
|caption|
|image|
|created_at|
|updates_at|

|likes|
|:---:|
|liker_id|
|liked_id|
|created_at|
|updates_at|