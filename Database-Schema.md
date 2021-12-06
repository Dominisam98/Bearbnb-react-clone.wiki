# Database Schema
## `users`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| username    | string    | not null, unique      |
| role        | string    | not null              |
| email       | string    | not null, unique      |
| password    | string    | not null              |

## `caves`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| name        | string    | not null, unique      |
| description | text      | not null              |
| user_id     | integer   | foreign key, not null |
| type_id     | integer   | foreign key, not null |

## `cave types`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| name        | string    | not null, unique      |

## `reviews`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| comment     | text      | not null              |
| user_id     | integer   | foreign key, not null |
| cave_id   | integer   | foreign key, not null |


## `Upvotes`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| user_id     | integer   | foreign key, not null |
| cave_id   | integer   | foreign key, not null |
***
