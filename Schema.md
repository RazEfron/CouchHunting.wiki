# Database Schema

| column name           | data type | details                   |
|-----------------------|-----------|---------------------------|
| id                    | integer   | not null, primary key     |
| first_name            | string    | not null                  |
| last_name             | string    | not null                  |
| email                 | string    | not null, unique          |
| password_digest       | string    | not null                  |
| session_token         | string    | not null, indexed, unique |
| created_at            | datetime  | not null                  |
| updated_at            | datetime  | not null                  |
| first name, last_name | index     | not null, indexed, unique |