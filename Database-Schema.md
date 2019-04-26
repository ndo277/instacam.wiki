
| users           |           |                           |
|-----------------|-----------|---------------------------|
| **column name**     | **data type** | **details**                   |
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| name        | string    | limit: 30 |
| email           | string    | not null, indexed, unique |
| website        | string    |  |
| bio        | string    | limit: 150  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique                   |
| phone_number      | string  |                   |
| gender      | string  |                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

| followings  |            |                                |
|-------------|------------|--------------------------------|
| **column name** | **data type**  | **details**                        |
| id | integer    | not null, primary key |
| follower_id | integer    | not null, indexed, foreign key |
| followee_id | integer    | not null, indexed, foreign key |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |

* follower_id references users
* followee_id references users

| posts       |            |                                |
|-------------|------------|--------------------------------|
| **column name** | **data type**  | **details**                        |
| id          | integer    | not null, primary key          |
| user_id     | integer    | not null, indexed, foreign key |
| image       | binary     | not null                       |
| body        | text       |                                |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |

* user_id references users

| likes       |            |                                |
|-------------|------------|--------------------------------|
| **column name** | **data type**  | **details**                        |
| id          | integer    | not null, primary key          |
| user_id     | integer    | not null, indexed, foreign key |
| post_id     | integer    | not null, indexed, foreign key |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |

* user_id references users
* post_id references posts

| comments    |            |                                |
|-------------|------------|--------------------------------|
| **column name** | **data type**  | **details**                        |
| id          | integer    | not null, primary key          |
| user_id     | integer    | not null, indexed, foreign key |
| post_id     | integer    | not null, indexed, foreign key |
| body        | text       | not null                       |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |

* user_id references users
* post_id references posts