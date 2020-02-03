# Database Schema

## **`users`**

| column name      | data type | details                   |
|------------------|:---------:|---------------------------|
| `id`             | integer   | not null, primary key     |
| `username`       | string    | not null, indexed, unique |
| `password_digest`| string    | not null                  |
| `session_token`  | string    | not null, indexed, unique |
| tracked_item     | integer   | not null                  |
| tracked_item     | integer   | not null                  |
| tracked_item     | integer   | not null                  |
| tracked_item     | integer   | not null                  |
| tracked_item     | integer   | not null                  |
| tracked_item     | integer   | not null                  |
| `created_at`     | datetime  | not null                  |
| `updated_at`     | datetime  | not null                  |

* index on `username, unique: true`
* index on `session_token, unique: true`
* `has_many` saved videos



Could run this multiple ways: have tracked items all be a row on users profiles
Or have each tracked item be its own table that then have references from one tracked_items row on the users table. I don't think this second option would be ideal --> it would be a lot more queries / table checkings than in I knew directly from the users' table what they wanted to track. Otherwise I'd have to check every table to see if the user's idea was saved there. 

