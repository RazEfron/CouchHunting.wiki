# Database Schema


## users

| column name           | data type | details                            |
|-----------------------|-----------|------------------------------------|
| id                    | integer   | not null, primary key              |
| profile_id            | integer   | not null, foreign key, indexed     |
| home_id               | integer   | not null, foreign key, indexed     |
| location_id           | integer   | not null, foreign key, indexed     |
| first_name            | string    | not null                           |
| last_name             | string    | not null                           |
| email                 | string    | not null, unique                   |
| password_digest       | string    | not null                           |
| session_token         | string    | not null, indexed, unique          |
| date_of_birth         | date      | not null                           |
| Gender                | string    | not null                           |
| created_at            | datetime  | not null                           |
| updated_at            | datetime  | not null                           |

* profile_id references profiles
* home_id references homes
* location_id references locations


## profiles

| column name           | data type | details                               |
|-----------------------|-----------|---------------------------------------|
| id                    | integer   | not null, primary key                 |
| user_id               | integer   | not null, foreign key, indexed        |
| hosting status        | string    | not null default not accepting guests |
| home_town             | string    | not null                              |
| occupation            | string    | not null                              |
| about me              | string    | not null                              |
| profile_pic_url       | string    | not null                              |
| spoken_languages      | string    | not null                              |
| interests             | string    | not null                              |
| created_at            | datetime  | not null                              |
| updated_at            | datetime  | not null                              |

* user_id references users

## homes

| column name           | data type | details                   |
|-----------------------|-----------|---------------------------|
| id                    | integer   | not null, primary key     |
| owner_id              | integer   | not null, foreign_key     |
| max_guest_num         | integer   |                           |
| last_minute_ok        | boolean   | request preferences       |
| kid_friendly          | bollean   | children, pets, smoking   |
| pet_friendly          | bollean   | children, pets, smoking   |
| smoking_allowed       | bollean   | children, pets, smoking   |
| sleeping_arrangments  | string    | not null                  |
| availability_start    | date      | not null                  |
| availability_end      | date      | not null                  |                      
| created_at            | datetime  | not null                  |
| updated_at            | datetime  | not null                  |

* owner_id references users

## references

| column name           | data type | details                   |
|-----------------------|-----------|---------------------------|
| id                    | integer   | not null, primary key     |
| author_id             | integer   | not null, foreign_key     |
| profile_id            | integer   | not null, foreign_key     |
| recommended           | boolean   | not null                  |
| body                  | text      | not null, primary key     |
| created_at            | datetime  | not null                  |
| updated_at            | datetime  | not null                  |

* author_id references users
* profile_id references profiles

## requests

| column name           | data type | details                   |
|-----------------------|-----------|---------------------------|
| id                    | integer   | not null, primary key     |
| requestor_id          | integer   | not null, foreign_key     |
| home_id               | integer   | not null, foreign_key     |
| arrival_date          | date      | not null                  |
| departure_date        | date      | not null                  |
| created_at            | datetime  | not null                  |
| updated_at            | datetime  | not null                  |
| guests_num            | integer   | not null                  |
| message_body          | text      | not null                  |
| approved_declined     | string    | not null                  |

* requestor_id references profiles
* home_id references homes

## bookings

| column name           | data type | details                   |
|-----------------------|-----------|---------------------------|
| id                    | integer   | not null, primary key     |
| guest_id              | integer   | not null, foreign key     |
| home_id               | integer   | not null, foreign key     |
| start_date            | date      | not null                  |
| end_date              | date      | not null                  |


## locations

| column name           | data type | details                   |
|-----------------------|-----------|---------------------------|
| id                    | integer   | not null, primary key     |
| city                  | string    | not null                  |
| country               | string    | not null                  |


