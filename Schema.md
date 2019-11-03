## **`Users`**
|  **column name**  | **date type** |        **details**        |
|:-----------------:|:-------------:|:-------------------------:|
|        `id`       |    integer    |   not null, primary key   |
|     `first_name`    |     string    | not null  |
|      `last_name`      |     string    | not null |
|      `sex`      |     string    | not null |
|      `date_of_birth`      |     date    | not null |
|      `email`      |     string    | not null, indexed, unique |
|      `work`      |     string    |                |
|      `education`      |     string    |            |
|      `about_me`      |     string    |               |
| `password_digest` |    string     |          not null         |
|  `session_token`  |     string    | not null, indexed, unique |
|    `created_at`   |    datetime   |          not null         |
|    `updated_at`   |    datetime   |          not null         |
######       • index on `email, unique: true`
######       • index on `session_token, unique: true`


## **`Posts`**
| **column name** | **date type** |           **details**           |
|:---------------:|:-------------:|:-------------------------------:|
|       `id`      |    integer    |      not null, primary key      |
|      `body`     |     string    |                         |
|   `author_id`   |    integer    | not null, indexed, foreign key  |
|   `profile_id`   |    integer    | not null, indexed, foreign key  |
|   `created_at`  |    datetime   |             not null            |
|   `updated_at`  |    datetime   |             not null            |
######             • `author_id` references `users`
######             • index on `author_id`
######             • index on `profile_id` references `users` referring to timeline or friends wall post 

## **`Friends`**
| **column name** | **date type** |           **details**           |
|:---------------:|:-------------:|:-------------------------------:|
|       `id`      |    integer    |      not null, primary key      |
|      `friend_id`     |     integer    |             not null, index, foreign key            |
|   `user_id`  |    integer  |             not null, index            |
|   `created_at`  |    datetime   |             not null            |
|   `updated_at`  |    datetime   |             not null            |
######             • `friend_id` references `users`
######             • `user_id` references `users`
######             • index on `[:user_id, :friend_id], unique: true`


## **`Comments`**
| **column name** | **date type** |           **details**          |
|:---------------:|:-------------:|:------------------------------:|
|       `id`      |    integer    |      not null, primary key     |
|      `body`     |     string    |            not null            |
|    `post_id`    |    integer    | not null, indexed, foreign key |
|   `author_id`   |    integer    | not null, indexed, foreign key |
|   `created_at`  |    datetime   |            not null            |
|   `updated_at`  |    datetime   |            not null            |
######             • `author_id` references `users`
######             • `post_id` references `posts`
######             • index on `post_id`
######             • index on `author_id`

## **`BONUS`**

## **`Likes`**
| **column name** | **date type** |           **details**          |
|:---------------:|:-------------:|:------------------------------:|
|       `id`      |    integer    |      not null, primary key     |
|      `likeable_type`     |     string    |            not null            |
|    `likeable_id`    |    integer    | not null, foreign key |
|   `user`   |    reference    | not null, indexed, foreign key |
|   `created_at`  |    datetime   |            not null            |
|   `updated_at`  |    datetime   |            not null            |
######             • `likeable_type` references `posts` or `comments`
######             • `likeable_id` references `post_id` or `comment_id`
######             • Polymorphic association