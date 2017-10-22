# Database Schema

|**column name**|**data type**|**details**|
|     :---:     |    :---:    |   :---:   |
|      id       |   integer   | not null, primary key|
|  first_name   |   string    |  not null |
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
|comment_id| 
|text|
|created_at|
|updated_at|

|friends|
|:---:|
|friender_id|
|friendee_id|
|status|
|created_at|
|updates_at|

|likes|
|:---:|
|liker_id|
|liked_id|
|created_at|
|updates_at|