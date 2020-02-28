# Database Schema

## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| username        | string    | not null                  |
| usertag         | integer   | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## `servers`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null, unique      |
| owner_id    | integer   | not null              |
| private     | boolean   |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

+ index on `name, unique: true`


## `server_keys`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| server_key  | string    | not null, unique      |
| server_id   | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

+ index on `server_key, unique: true`


## `subscribers`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null              |
| server_id   | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |


## `channels`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| description | string    |                       |
| server_id   | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

+ index on `[name, server_id], unique: true`


## `messages`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null              |
| channel_id  | integer   | not null              |
| content     | text      | not null              |
| edited      | boolean   |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |


## `mentions`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null              |
| message_id  | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |


## `friends`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null              |
| friend_id   | integer   | not null              |
| status      | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

