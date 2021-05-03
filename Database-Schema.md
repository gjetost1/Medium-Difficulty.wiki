![Medium Difficulty (5)](https://user-images.githubusercontent.com/73906585/116932626-2129f800-ac28-11eb-92f5-451e3c292d15.png)



### SCHEMA
### Notes
* profileImage varchar limit is a placeholder not final.

--### Update:
  5/3/2021
  * added column property storyImage text to stories table.

### users
|column name    | data type          | constraints  |
| ------------- |:-------------:| -----:|
| id    | int | primary key, auto increment|
| username     | varchar(20)    |   not null |
| hashedPassword | varbinary   |    not null |
|email | varchar(320) | not null, unique|
|profileImage| varchar(200)| |
|created_at| datetime| now(), not null|
|updated_at| datetime| now(), not null|

### stories
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|title| varchar(30)| not null|
|story| text| not null|
|liked| int||
|storyImage| text||
|views|int||
|author_id| int| not null|
|created_at| datetime| now(), not null|
|updated_at| datetime| now(), not null|

* author_id references `users.id`

### followers
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
| follower_user_id| int| not null|
| following_user_id| int| not null|
|created_at| datetime| now(), not null|
|updated_at| datetime| now(), not null|

* follower_user_id references `users.id`
* folowing_user_id references `users.id`

### comments
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|comment| text||
|edited| boolean||
|user_id| int| not null|
|story_id|int| not null|
|created_at| datetime| now(), not null|
|updated_at| datetime| now(), not null|

* user_id references `users.id`
* story_id references `stories.id`

### storylikes
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|user_id| int| not null|
|story_id| int| not null |
|created_at| datetime| now(), not null|
|updated_at| datetime| now(), not null|

* user_id references `users.id`
* story_id references `stories.id`


### commentlikes
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|user_id| int| not null|
|comment_id| int| not null |
|created_at| datetime| now(), not null|
|updated_at| datetime| now(), not null|
* user_id references `users.id`
* comment_id references `comments.id`

# Bonuses

![Medium Difficulty](https://user-images.githubusercontent.com/77173456/116726472-2cff8b00-a998-11eb-96f8-29d311ee4c45.png)

### tags
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|stories_id| int| not null|
|topics_id| int| not null|
|created_at| datetime| now(), not null|
|updated_at| datetime| now(), not null|

* stories_id references `stories.id`
* topics_id references `topics.id`

### categories
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|category| varchar(30)||
|created_at| datetime| now(), not null|
|updated_at| datetime| now(), not null|

### bookmarks
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|user_id| int| not null|
|stories_id| int| not null|
|created_at| datetime| now(), not null|
|updated_at| datetime| now(), not null|

* user_id references `user.id`
* stories_id references `stories.id`

### topics
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|topic| varchar(30||
|category_id| int||
|created_at| datetime| now(), not null|
|updated_at| datetime| now(), not null|

* category_id references `categories.id`

