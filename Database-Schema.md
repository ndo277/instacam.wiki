
| users           |           |                           |
|-----------------|-----------|---------------------------|
| **column name**     | **data type** | **details**                   |
| id              | integer   | not null, primary key     |
| follower_id     | integer   | foreign key, indexed      |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* follower_id references followers