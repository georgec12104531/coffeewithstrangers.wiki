## `users`

| column name  | data type | details | 
|--------------|-----------|---------|
|   id    |  integer|  not null, primary key |   
| username | string|not null, unique
|  password_digest | string  |  not null | 
|session_token	| string|    not null, unique|
|created_at	|datetime|	not null|
updated_at|	datetime|	not null|


* index on `username, unique: true`
* index on `session_token, unique: true`

## `coffee-times`

| column name  | data type | details | 
|--------------|-----------|---------------------------------------|
|id	       |integer    |not null, primary key                  |
|body          |string	   |not null                               |
|host_id       |integer	   |not null, indexed, foreign key         |
|guest_id      |integer    |not null, indexed, foreign key         |
|location_id   |integer    |not null, indexed, foreign key, unique |
|created_at    |datetime   |not null                               |
|updated_at    |datetime   |not null                               |

* index on `host_id, unique: true`
* index on `location_id, unique: true`
* `host_id` references `users`
* `guest_id references `users`
* `location_id` references `locations, unique: true`
