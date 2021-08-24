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
* `user` has many `images`
* `user` has many `comments`
* `user` has many `likes`
* `user` has many `follows`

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
* `image` has many `likes`
* `image` has many `comments`
* `image` belongs to one `user_id` 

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
* `comment` belongs to one `user_id`
* `comment` belongs to one `image_id`

## `likes`

| Column Name | Data Type | Details     |
|-------------|-----------|-------------|
| id          | integer   | primary key |
| user_id     | integer   | foreign key |
| image_id    | integer   | foreign key |
* `like` belongs to one `user_id`
* `like` belongs to one `image_id`

## `follows`

| Column Name  | Data Type | Details     |
|--------------|-----------|-------------|
| id           | integer   | primary key |
| follower_id  | integer   | foreign key |
| following_id | integer   | foreign key |
* `follower_id` belongs to one `user` making a follow
* `following_id` belongs to one `user` who id being followed

## `Schema Visual`
![](https://github.com/Mark-Vasquez/food-lewd/blob/main/wiki_images/Screen%20Shot%202021-08-24%20at%201.53.46%20PM.png)