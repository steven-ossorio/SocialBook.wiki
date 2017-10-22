# Database Schema

#users

|**column name**|**data type**|**details**|
|     :---:     |    :---:    |   :---:   |
|      id       |   integer   |  not null, primary key|
|  first_name   |   string    |  not null, indexed |
|  last_name    |   string    |  not null, indexed |
|    email      |   string    |  not null, indexed, unique |
|     dob       |   string    |  not null |
|     sex       |   string    |  not null |
|    avatar     |   string    |           |
|password_digest|   string    |  not null |
| session_token |   string    |           |
|  created_at   |  datetime   |  not null |      
|  update_at    |  datetime   |  not null |

#posts

|**column name**|**data type**|**details**|
|     :---:     |    :---:    |   :---:   |
|      id       |   integer   |  not null, primary key|
|    owner_id   |   integer   |  not null, indexed |
|     text      |   string    |  not null |
|  created_at   |  datetime   |  not null |      
|  update_at    |  datetime   |  not null |

#comments

|**column name**|**data type**|**details**|
|     :---:     |    :---:    |   :---:   |
|      id       |   integer   |  not null, primary key|
|    owner_id   |   integer   |  not null, indexed |
|    post_id    |   integer   |  not null, indexed |
|  comment_id   |   integer   |  not null, indexed |
|     text      |   string    |  not null |
|  created_at   |  datetime   |  not null |      
|  update_at    |  datetime   |  not null |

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