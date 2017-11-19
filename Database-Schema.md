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

## dishes

|column         | data type | details |
|---------------|-----------|---------|
|id             | integer   | not null, primary key |
|name           | string    | not null |
|img_url        | string    | not null |
|price          | integer   | not null |
|description    | text      | not null |
|creator_id     | integer   | not null, indexed, foreign key |
|store_id       | integer   | not null, indexed, foreign key |
|created_at     | datetime  | not null |
|updated_at     | datetime  | not null |

* creator_id references users
* store_id references the store it belongs to

## stores

|column         | data type | details |
|---------------|-----------|---------|
|id             | integer   | not null, primary key |
|name           | string    | not null |
|info           | text      | not null |
|rating         | integer   | not null, inclusion (1..5) |
|created_at     | datetime  | not null |
|updated_at     | datetime  | not null |

* info contains information such as address, business hours, and description

## reviews

|column         | data type | details |
|---------------|-----------|---------|
|id             | integer   | not null, primary key |
|body           | string    | not null |
|author_id      | integer   | not null, indexed, foreign key |
|store_id       | integer   | not null, indexed, foreign key |
|created_at     | datetime  | not null |
|updated_at     | datetime  | not null |

* author_id references users
* store_id references the store it belongs to
