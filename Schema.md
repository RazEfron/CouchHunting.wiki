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
| profile_pic_url       | string    | not null                  |
| hosting_status        | string    | not null                  |
| location              | string    |                           |
| about_me              | text      |                           |
| created_at            | datetime  | not null                  |
| updated_at            | datetime  | not null                  |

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
