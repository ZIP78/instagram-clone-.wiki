
## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `first_name`      | string    | not null, indexed         |
| `last_name`       | string    | not null, indexed         |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `first_name`
+ index on `last_name`
+ index on `session_token, unique: true`
  
## `photos`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `image_url`          | string    | not null                       |
| `user_id`            | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`
+ index on `user_id`

## `likes`
| column name       | data type | details                                |
|:------------------|:---------:|:---------------------------------------|
| `id`              | integer   | not null, primary key                  |
| `user_id`         | integer   | not null, indexed, foreign key, unique |
| `photo_id`        | integer   | not null, indexed, foreign key, unique |      
| `created_at`      | datetime  | not null                               |
| `updated_at`      | datetime  | not null                               |

+ `user_id` references `users`  
+ `photo_id` references `photos`
+ index on `[:photo_id, :user_id], unique: true`

## `comments`
| column name       | data type | details                                |
|:------------------|:---------:|:---------------------------------------|
| `id`              | integer   | not null, primary key                  |
| `user_id`         | integer   | not null, indexed, foreign key         |
| `comment`         | body      | not null                               |
| `photo_id`        | integer   | not null, indexed, foreign key         |      
| `created_at`      | datetime  | not null                               |
| `updated_at`      | datetime  | not null                               |

+ `user_id` references `users`  
+ `photo_id` references `photos`
+ index on `[:photo_id, :user_id]`

## `following`
| column name       | data type | details                                |
|:------------------|:---------:|:---------------------------------------|
| `id`              | integer   | not null, primary key                  |
| `followee_Id`     | integer   | not null, indexed, foreign key, unique |
| `follower_id`     | integer   | not null, indexed, foreign key, unique |    
| `created_at`      | datetime  | not null                               |
| `updated_at`      | datetime  | not null                               |

+ `followee_Id` references `users`  
+ `photo_id` references `photos`
+ index on `[:followee_Id, :follower_id], unique: true`
