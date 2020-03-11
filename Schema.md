# Database Schema

## `users`
| `column_name`   |`data_type`| `details`                 |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| username        | string    | not null, indexed         |
| usertag         | integer   | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## `servers`
|`column_name`|`data_type`| `details`             |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null      |
| owner_id    | integer   | not null, foreign_key |
| private     | boolean   |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

+ index on `name, unique: true`


## `server_keys`
|`column_name`|`data_type`| `details`             |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| server_key  | string    | not null, unique      |
| server_id   | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

+ index on `server_key, unique: true`


## `subscriptions`
|`column_name`|`data_type`| `details`             |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| server_id   | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |


## `channels`
|`column_name`|`data_type`| `details`             |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| description | string    |                       |
| server_id   | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

+ index on `[name, server_id], unique: true`


## `messages`
|`column_name`|`data_type`| `details`             |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| channel_id  | integer   | not null, foreign key |
| content     | text      | not null              |
| content_type| string    | not null              |
| edited      | boolean   |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |


## `mentions`
|`column_name`|`data_type`| `details`             |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| message_id  | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |


## `friends`
|`column_name`|`data_type`| `details`             |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| friend_id   | integer   | not null, foreign key |
| status      | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

