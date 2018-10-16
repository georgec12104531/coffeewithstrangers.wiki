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

## `coffee_times`

| column name  | data type | details | 
|--------------|-----------|---------------------------------------|
|id	       |integer    |not null, primary key                  |
|date          |date       |not null                               |
|address       |string     |not null                               |                               
|introduction  |string	   |not null                               |
|capacity      |integer    |not null                               |
|host_id       |integer	   |not null, indexed, foreign key, unique |
|location_id   |integer    |not null, indexed, foreign key, unique |
|created_at    |datetime   |not null                               |
|updated_at    |datetime   |not null                               |

* index on `host_id, unique: true`
* index on `location_id, unique: true`
* `host_id` references `users`
* `location_id` references `locations, unique: true`

## `coffee_time_attendances`
| column name  | data type | details              | 
|--------------|-----------|----------------------|
|id            |integer    |not null, primary key |
|user_id       |integer    |not null, foreign key |
|coffee_time_id|integer    |not null, foreign key |
|created_at    |datetime   |not null              |
|updated_at    |datetime   |not null              |

* `user_id` references `users`
* `coffee_time_id` references `coffee_times`

## `locations`

| column name  | data type | details                               |  
|--------------|-----------|---------------------------------------|
|id            |integer    |not null, primary key                  | 
|name          |string     |not null                               |
|created_at    |datetime   |not null                               |
|updated_at    |datetime   |not null                               |
