## `users`

| column name     | data type  | details                   |
|-----------------|------------|---------------------------|
| id              | integer    | not null, primary key     |
| username        | string     | not null, unique, indexed |
| email           | string     | not null, unique, indexed |
| password_digest | string     | not null                  |
| display_name    | string     | limit: 30                 |
| bio             | string     | limit: 150                |
| website         | string     |                           |
| gender          | string     |                           |
| phone_number    | string     | limit: 15                 |
| created_at      | datetime   | not null                  |
| updated_at      | datetime   | not null                  |

| followings  |            |                                |
|-------------|------------|--------------------------------|
| **column name** | **data type**  | **details**                        |
| id | integer    | not null, indexed, primary key |
| follower_id | integer    | not null, indexed, foreign key |
| followee_id | integer    | not null, indexed, foreign key |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |

* follower_id references users
* followee_id references users

| posts       |            |                                |
|-------------|------------|--------------------------------|
| **column name** | **data type**  | **details**                        |
| id          | integer    | not null, indexed, primary key          |
| user_id     | integer    | not null, indexed, foreign key |
| caption        | text       |                                |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |

* user_id references users

| likes       |            |                                |
|-------------|------------|--------------------------------|
| **column name** | **data type**  | **details**                        |
| id          | integer    | not null, indexed, primary key          |
| user_id     | integer    | not null, indexed, foreign key |
| post_id     | integer    | not null, indexed, foreign key |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |

* user_id references users
* post_id references posts

| comments    |            |                                |
|-------------|------------|--------------------------------|
| **column name** | **data type**  | **details**                        |
| id          | integer    | not null, indexed, primary key          |
| user_id     | integer    | not null, indexed, foreign key |
| post_id     | integer    | not null, indexed, foreign key |
| body        | text       | not null                       |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |

* user_id references users
* post_id references posts