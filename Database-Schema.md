## `users`

| Column Name     | Data Type   | Details          |
|-----------------|-------------|------------------|
| id              | integer     | primary key      |
| username        | string(40)  | not null, unique |
| email           | string(255) | not null, unique |
| hashed_password | string(255) | not null         |
| profile_img     | text        | not null         |
| created_at      | timestamp   | not null         |
| updated_at      | timestamp   | not null         |





## `Schema`
![](https://github.com/Mark-Vasquez/food-lewd/blob/main/wiki_images/Screen%20Shot%202021-08-24%20at%2011.30.40%20AM.png)