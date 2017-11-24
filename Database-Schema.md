# Database Schema

## users

|column         | data type | details |
|---------------|-----------|---------|
|id             | integer   | not null, primary key |
|username       | string    | not null, indexed, unique |
|password_digest| string    | not null |
|session_token  | string    | not null, indexed |
|created_at     | datetime  | not null |
|updated_at     | datetime  | not null |

`has_many` `:comments`
`has_many` `:projects`

## projects

|column         | data type | details |
|---------------|-----------|---------|
|id             | integer   | not null, primary key |
|title          | string    | not null |
|description    | text      | not null |
|category       | string    | not null |
|img_url        | string    | not null |
|creator_id     | integer   | not null, indexed, foreign key |
|created_at     | datetime  | not null |
|updated_at     | datetime  | not null |

* `creator_id` references `users`

`has_many` `:comments`
`belongs_to` `:user`

## comments

|column         | data type | details |
|---------------|-----------|---------|
|id             | integer   | not null, primary key |
|body           | string    | not null |
|author_id      | integer   | not null, indexed, foreign key |
|project_id     | integer   | not null, indexed, foreign key |
|created_at     | datetime  | not null |
|updated_at     | datetime  | not null |

* `author_id` references `users`
* `project_id` references `projects`

`belongs_to` `:user`  
`belongs_to` `:project`
