# Database Schema


## users

| column name           | data type | details                   |
|-----------------------|-----------|---------------------------|
| id                    | integer   | not null, primary key     |
| first_name            | string    | not null                  |
| last_name             | string    | not null                  |
| email                 | string    | not null, unique          |
| password_digest       | string    | not null                  |
| session_token         | string    | not null, indexed, unique |
| date_of_birth         | date      | not null                  |
| Gender                | string    | not null                  |
| location              | string    | not null                  |
| created_at            | datetime  | not null                  |
| updated_at            | datetime  | not null                  |


## profile

| column name           | data type | details                               |
|-----------------------|-----------|---------------------------------------|
| id                    | integer   | not null, primary key                 |
| hosting status        | string    | not null default not accepting guests |
| home_town             | string    |                                       |
| occupation            | string    |                                       |
| education             | string    |                                       |
| education             | string    |                                       |
| about me              | string    |                                       |
| education             | string    |                                       |
| why_on_couchsurfing   | text      |                                       |
| favorite_things       | text      |                                       |
| amazing_thing         | text      | one amazing thing i've done           |
| teach_learn_share     | text      |                                       |
| profile_pic_url       | string    |                                       |









## references

| column name           | data type | details                   |
|-----------------------|-----------|---------------------------|
| id                    | integer   | not null, primary key     |
| author_id             | integer   | not null, foreign_key     |
| recommended           | boolean   | not null                  |
| body                  | text      | not null, primary key     |
| created_at            | datetime  | not null                  |
| updated_at            | datetime  | not null                  |

## requests

| column name           | data type | details                   |
|-----------------------|-----------|---------------------------|
| id                    | integer   | not null, primary key     |
| requestor_id          | integer   | not null, foreign_key     |
| arrival_date          | date      | not null                  |
| departure_date        | date      | not null                  |
| created_at            | datetime  | not null                  |
| updated_at            | datetime  | not null                  |
| guests_num            | integer   | not null                  |
| message_body          | text      | not null                  |
