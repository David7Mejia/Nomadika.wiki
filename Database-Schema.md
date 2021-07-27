# Database Scheme

![nomadika schema](https://github.com/David7Mejia/Nomadika/blob/master/Nomadika.png)

### `user`
|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| username       | string    | not null, unique          |
| avatar         | string    |                           |
| email          | string    | not null, unique          |
| hashedPassword | string    | not null                  |
| created_at     | timestamp | not null                  |
| updated-at     | timestamp | not null                  |

### `location`
|  column name   | data type  |  details                   |
|----------------|------------|---------------------------|
| id             | integer    | not null, primary key     |
| feed_id        | integer    | not null, foreign key     |
| image_url      | string     |                           |
| description    | string(255)|                           |
| created_at     | timestamp  | not null                  |
| updated-at     | timestamp  | not null                  |

### `feed_post`
|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, foreign key     |
| location_id    | integer   | not null                  |
| comment_id     | integer   |                           |
| body           | string    |                           |
| created_at     | timestamp | not null                  |
| updated-at     | timestamp | not null                  |

### `comment`
|  column name   | data type  | details                   |
|----------------|----------- |---------------------------|
| id             | integer    | not null, primary key     |
| user_id        | integer    | not null, foreign key     |
| feed_id        | integer    | not null, foreign key     |
| comment        | string(255)|                           |
| created_at     | timestamp  | not null                  |
| updated-at     | timestamp  | not null                  |

### `review`
|  column name   | data type  | details                   |
|----------------|----------- |---------------------------|
| id             | integer    | not null, primary key     |
| user_id        | integer    | not null, foreign key     |
| feed_id        | integer    | not null, foreign key     |
| review         | string(255)|                           |
| created_at     | timestamp  | not null                  |
| updated-at     | timestamp  | not null                  |