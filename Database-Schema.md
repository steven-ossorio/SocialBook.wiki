# Database Schema

# users

|**column name**|**data type**|**details**|
|     :---:     |    :---:    |   :---:   |
|      id       |   integer   |  not null, primary key|
|  first_name   |   string    |  not null, indexed |
|  last_name    |   string    |  not null, indexed |
|    email      |   string    |  not null, indexed, unique |
|     dob       |   string    |  not null |
|     sex       |   string    |  not null |
|password_digest|   string    |  not null |
| session_token |   string    |           |
|  created_at   |  datetime   |  not null |      
|  update_at    |  datetime   |  not null |

# posts

|**column name**|**data type**|**details**|
|     :---:     |    :---:    |   :---:   |
|      id       |   integer   |  not null, primary key|
|    owner_id   |   integer   |  not null, indexed |
|     text      |   string    |  not null |
|  created_at   |  datetime   |  not null |      
|  update_at    |  datetime   |  not null |
* owner_id references users

# comments

|**column name**|**data type**|**details**|
|     :---:     |    :---:    |   :---:   |
|      id       |   integer   |  not null, primary key|
|    owner_id   |   integer   |  not null, indexed |
|    post_id    |   integer   |  not null, indexed |
|   parent_id   |   integer   |  not null, indexed |
|     text      |   string    |  not null |
|  created_at   |  datetime   |  not null |      
|  update_at    |  datetime   |  not null |
* owner_id references users
* post_id references posts
* parent_id references comments

# friends

|**column name**|**data type**|**details**|
|     :---:     |    :---:    |   :---:   |
|      id       |   integer   |  not null, primary key|
|  friender_id  |   integer   |  not null, indexed |
|  friendee_id  |   integer   |  not null, indexed |
|    status     |   string    |  default: pending |
|  created_at   |  datetime   |  not null |      
|  update_at    |  datetime   |  not null |
* friender_id references users
* friendee_id references users

# likes

|**column name**|**data type**|**details**|
|     :---:     |    :---:    |   :---:   |
|      id       |   integer   |  not null, primary key|
|   liker_id    |   integer   |  not null, indexed |
|   liked_id    |   integer   |  not null, indexed |
|  created_at   |  datetime   |  not null |      
|  update_at    |  datetime   |  not null |
* liker_id references users
* liked_id references comments/posts