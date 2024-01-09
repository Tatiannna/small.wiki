### `users`
| column name | data type | 
| ----------- | ----------- |
| `id`        |    bigint         |          
| `username`      | string       |           
| `email`   | string        |     
| `about`   |  text     |   
| `password_digest`  | string        |           
| `session_token`   | string        |           
| `created_at`  | datetime        |           
| `updated_at`  | datetime        |           

- index on username, email, session_token
- unique: true on username, email, session_token
- has_many :stories, :claps, :responses

### `stories`
| column name | data type |
| ----------- | ----------- |
| `id`      | bigint       |
| `title`      | string       |           
| `author_id`   | bigint        |           
|  `body`  | text        |          
| `topic_id`  | bigint        |           
|`created_at`  | datetime        |           
| `updated_at`  | datetime        |           

- belongs_to :user, :topic
- has_many :claps, :responses


### `follows`
| column name      | data type |
| ----------- | ----------- |
| `id`      | bigint       |
| `follower_id`     | bigint       |
|  `followed_id`   | bigint        |
|  `followed_type`   | string        |
|`created_at`  | datetime        |           
| `updated_at`  | datetime        |          

- belongs_to :follower
- belongs_to :followed

### `claps`
| column name      | data type |
| ----------- | ----------- |
| `id`      | bigint       |
| `clapper_id`     | bigint       |
|  `receiver_id`   | bigint        |
|  `receiver_type`   | string        |
|`created_at`  | datetime        |           
| `updated_at`  | datetime        |           

- belongs_to :user, :story

### `responses`
| column name      | date type |
| ----------- | ----------- |
| `id`      | bigint       |
| `story_id`   | bigint        |
| `user_id`   | bigint        |
| `parent_id`   | bigint        |
| `body`   | text        |
| `created_at`   | datetime        |           
| `updated_at`   | datetime        |           


### `topics`
| column name | data type |
| ----------- | ----------- |
| `id`    | bigint       |           
| `name`     | string       |           
| `created_at`   | datetime        |           
| `updated_at`   | datetime        |           

- index and uniqueness on name
- has_many :stories, :followers
- belongs_to :story_id, :user, :parent_response