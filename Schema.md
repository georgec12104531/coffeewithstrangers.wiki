## `users`

| column name     | data type | details                | 
|-----------------|-----------|------------------------|
|id               |integer    |not null, primary key   |   
|username         |string     |not null, unique        |
|email            |string     |not null, unique        |
|password_digest  |string     |not null                | 
|session_token	  |string     |not null, unique        |
|created_at	  |datetime   |not null                |
|updated_at       |datetime   |not null                |


* index on `username, unique: true`
* index on `session_token, unique: true`

## `events`

| column name  | data type | details | 
|--------------|-----------|---------------------------------------|
|id	       |integer    |not null, primary key                  |
|description   |string	   |not null                               |
|host_id       |integer	   |not null, indexed, foreign key, unique |
|location_id   |integer    |not null, indexed, foreign key, unique |
|created_at    |datetime   |not null                               |
|updated_at    |datetime   |not null                               |

* index on `host_id, unique: true`
* index on `location_id, unique: true`
* `host_id` references `users`
* `location_id` references `locations, unique: true`

## `event_attendence`
| column name  | data type | details              | 
|--------------|-----------|----------------------|
|id            |integer    |not null, primary key |
|user_id       |integer    |not null, foreign key |
|event_id      |integer    |not null, foreign key |
|created_at    |datetime   |not null              |
|updated_at    |datetime   |not null              |

* `user_id` references `users`
* `event_id` references `events`

## `locations`

| column name  | data type | details                               |  
|--------------|-----------|---------------------------------------|
|id            |integer    |not null, primary key                  | 
|location      |string     |name                                   |
|created_at    |datetime   |not null                               |
|updated_at    |datetime   |not null                               |

* index on `host_id`
* index on `guest_id`
* index on `event_id`
* `host_id` references `users`
* `guest_id` references `users`
* `event_id` references `events`
