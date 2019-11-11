## users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | null false                |
| username        | string    | not null, indexed, unique |
| email           | string    | not null                  |
| password digest | string    | not null                  |
| session token   | string    | not null                  |
* has many `posts`
* has many `comments`
* has many `likes`

## posts
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null                  |
| title       | string    | not null, indexed, unique |
| body        | string    | not null                  |
| authorId    | integer   | not null                  |
* has many `likes`
* belongs to `user`
* has many `comments` through `likes`

## likes
| column name | data type | details  |
|-------------|-----------|----------|
| id          | integer   | not null |
| userId      | integer   | not null |
| postId      | integer   | not null |
* belongs to `user`
* belongs to `post`

## comments
| column name | data type | details  |
|-------------|-----------|----------|
| id          | integer   | not null |
| userId      | integer   | not null |
| postId      | integer   | not null |
| body        | string    | not null |
| parentId    | integer   | optional |
* belongs to `user`
* belongs to `post`
* belongs to `comment`
