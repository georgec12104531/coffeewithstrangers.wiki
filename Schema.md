User

| column name  | data type | details | 
|--------------|-----------|---------|
|   id    |  integer|  not null, primary key |   
| username | string|not null, unique
|  password_digest | string  |  not null | 
|session_token	| string|    not null, unique|
|   location|  string	 |  | 
|created_at	|datetime|	not null|
updated_at|	datetime|	not null|


* index on username, unique: true
* index on session_token, unique: true

Coffeetime

| column name  | data type | details | 
|--------------|-----------|---------|
|id	|integer|	not null, primary key|
|body|	string	|not null|
|host_id|	integer	|not null, indexed, foreign key|
|location_id| integer| not null, indexed, foreign key|
|created_at	|datetime|	not null|
|updated_at|	datetime|	not null|