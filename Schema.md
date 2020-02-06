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


## profiles

| column name           | data type | details                               |
|-----------------------|-----------|---------------------------------------|
| id                    | integer   | not null, primary key                 |
| user_id               | integer   | not null, foreign key, indexed        |
| hosting status        | string    | not null default not accepting guests |
| home_town             | string    |                                       |
| occupation            | string    |                                       |
| education             | string    |                                       |
| about me              | string    |                                       |
| why_on_couchsurfing   | text      |                                       |
| favorite_things       | text      |                                       |
| amazing_thing         | text      | one amazing thing i've done           |
| teach_learn_share     | text      |                                       |
| profile_pic_url       | string    | not null                              |
| spoken_languages      | string    |                                       |
| learning_languages    | string    |                                       |
| visited_places        | string    |                                       |
| lived_places          | string    |                                       |
| interests             | string    |                                       |
| created_at            | datetime  | not null                              |
| updated_at            | datetime  | not null                              |

## homes

| column name           | data type | details                   |
|-----------------------|-----------|---------------------------|
| id                    | integer   | not null, primary key     |
| owner_id              | integer   | not null, foreign_key     |
| sunday                | boolean   | available weekdays to host|
| monday                | boolean   | available weekdays to host|
| tuesday               | boolean   | available weekdays to host|
| wednesday             | boolean   | available weekdays to host|
| thursday              | boolean   | available weekdays to host|
| friday                | boolean   | available weekdays to host|
| saturday              | boolean   | available weekdays to host|
| max_guest_num         | integer   |                           |
| last_minute_ok        | boolean   | request preferences       |
| multiple_groups_ok    | boolean   | request preferences       |
| preferred_gender_guest| string    |                           |
| kid_friendly          | bollean   |children, pets, smoking    |
| pet_friendly          | bollean   |children, pets, smoking    |
| smoking_allowed       | bollean   |children, pets, smoking    |
| sleeping_arrangments  | string    |                           |
| arrangment_descript   | text      |                           |
| roomate_situation     | text      |                           |
| created_at            | datetime  | not null                  |
| updated_at            | datetime  | not null                  |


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

## requests

| column name           | data type | details                   |
|-----------------------|-----------|---------------------------|
| id                    | integer   | not null, primary key     |
| requestor_id          | integer   | not null, foreign_key     |
| profile_id            | integer   | not null, foreign_key     |
| arrival_date          | date      | not null                  |
| departure_date        | date      | not null                  |
| created_at            | datetime  | not null                  |
| updated_at            | datetime  | not null                  |
| guests_num            | integer   | not null                  |
| message_body          | text      | not null                  |
| approved_declined     | string    | not null                  |

## locations

| column name           | data type | details                   |
|-----------------------|-----------|---------------------------|
| id                    | integer   | not null, primary key     |
| requestor_id          | integer   | not null, foreign_key     |
| profile_id            | integer   | not null, foreign_key     |
| arrival_date          | date      | not null                  |
| departure_date        | date      | not null                  |
| created_at            | datetime  | not null                  |
| updated_at            | datetime  | not null                  |
| guests_num            | integer   | not null                  |
| message_body          | text      | not null                  |

