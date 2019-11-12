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
* has many `followedPages` through `follows`
* has many `ownedPages`

## posts
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null                  |
| title       | string    | not null, indexed, unique |
| body        | string    | not null                  |
| authorId    | integer   | not null                  |
* has many `likes`
* belongs to `user`
* belongs to `page`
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

## follows
| column name | data type | details  |
|-------------|-----------|----------|
| followerId  | integer   | not null |
| pageId      | integer   | not null |
* has many `followers`
* has many `pages`

## pages
| column name | data type | details  |
|-------------|-----------|----------|
| id          | integer   | not null |
| ownerId     | integer   | not null |
* has many `followers` through `follows`
* belong to `user`
* has many `posts`