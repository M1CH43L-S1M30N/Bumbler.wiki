## users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | null false                |
| username        | string    | not null, indexed, unique |
| email           | string    | not null                  |
| password digest | string    | not null                  |
| session token   | string    | not null                  |

## posts
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null                  |
| title       | string    | not null, indexed, unique |
| body        | string    | not null                  |
| authorId    | integer   | not null                  |

## likes
| column name | data type | details  |
|-------------|-----------|----------|
| id          | integer   | not null |
| userId      | integer   | not null |
| postId      | integer   | not null |

## comments
| column name | data type | details  |
|-------------|-----------|----------|
| id          | integer   | not null |
| userId      | integer   | not null |
| postId      | integer   | not null |
| body        | string    | not null |

