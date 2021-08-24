## `users`

| Column Name     | Data Type   | Details          |
|-----------------|-------------|------------------|
| id              | integer     | primary key      |
| username        | string(40)  | not null, unique |
| email           | string(255) | not null, unique |
| hashed_password | string(255) | not null         |
| profile_img     | string(255  | not null         |
| created_at      | timestamp   | not null         |
| updated_at      | timestamp   | not null         |

## `images`

| Column Name | Data Type   | Details               |
|-------------|-------------|-----------------------|
| id          | integer     | primary key           |
| img         | string(255) | not null              |
| user_id     | integer     | not null, foreign key |
| mimetype    | string(255) |                       |
| caption     | string(200) |                       |
| created_at  | timestamp   | not null              |
| updated_at  | timestamp   | not null              |

## `comments` 

| Column Name | Data Type   | Details               |
|-------------|-------------|-----------------------|
| id          | integer     | primary key           |
| img         | string(255) | not null              |
| user_id     | integer     | not null, foreign key |
| mimetype    | string(255) |                       |
| caption     | string(200) |                       |
| created_at  | timestamp   | not null              |
| updated_at  | timestamp   | not null              |

## `likes`

| Column Name | Data Type | Details     |
|-------------|-----------|-------------|
| id          | integer   | primary key |
| user_id     | integer   | foreign key |
| image_id    | integer   | foreign key |

## `followers`

| Column Name  | Data Type | Details     |
|--------------|-----------|-------------|
| id           | integer   | primary key |
| follower_id  | integer   | foreign key |
| following_id | integer   | foreign key |

## `Schema Visual`
![](https://github.com/Mark-Vasquez/food-lewd/blob/main/wiki_images/Screen%20Shot%202021-08-24%20at%2011.30.40%20AM.png)