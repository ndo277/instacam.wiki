
| users           |           |                           |
|-----------------|-----------|---------------------------|
| **column name**     | **data type** | **details**                   |
| id              | integer   | not null, indexed, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

| followings  |            |                                |
|-------------|------------|--------------------------------|
| **column name** | **data type**  | **details**                        |
| follower_id | integer    | not null, indexed, foreign key |
| followee_id | integer    | not null, indexed, foreign key |