![Medium Difficulty](https://user-images.githubusercontent.com/77173456/116523308-f425c000-a88a-11eb-9656-90d389f94af9.png)

### SCHEMA


### users
|column name    | data type          | constraints  |
| ------------- |:-------------:| -----:|
| id    | int | primary key, auto increment|
| username     | varchar(20)    |   not null |
| hashedPassword | varbinary   |    not null |
|email | varchar(320) | not null, unique|
|profileImage| varchar(50)| |
|role| varchar(10)||
|created_at| datetime| now(), not null|
|updated_at| datetime| now(), not null|

### stories
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|title| varchar(30)| not null|
|story| text| not null|
|liked| int||
|views|int||
|author_id| int| not null|
|created_at| datetime| now(), not null|
|updated_at| datetime| now(), not null|

* author_id references `users.id`

### folowers
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
| follower_userid| int| not null|
| following_userid| int| not null|
| followedDate| datetime| not null|
| unfollowedDate| datetime| not null|
|created_at| datetime| now(), not null|
|updated_at| datetime| now(), not null|

* follower_userid references `users.id`
* folowing_userid references `users.id`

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
* story_idreferences `stories.id`

### likes
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|user_id| int| not null|
|stories_id| int| not null|
|created_at| datetime| now(), not null|
|updated_at| datetime| now(), not null|

* user_id references `users.id`
* story_idreferences `stories.id`

### tags
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|stories_id| int| not null|
|topics_id OR categories_id| int| not null|
|created_at| datetime| now(), not null|
|updated_at| datetime| now(), not null|

* stories_id references `stories.id`
* topics_id references `topics.id` OR categories_id references `categories.id`

### categories
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|category| varchar(30)||
|created_at| datetime| now(), not null|
|updated_at| datetime| now(), not null|


# Bonuses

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



# dbdiagram.io syntax
table users{
  id int [pk, increment]
  username varchar(20) [not null]
  hashedPassword varbinary [not null]
  email varchar(320) [not null, unique]
  profileImage varchar(50)
  role varchar(10)
  created_at datetime [default: `now()`, not null]
  updated_at datetime [default: `now()`, not null]
}

table stories{
  id int [pk, increment]
  title varchar(30) [not null]
  story text [not null]
  liked int
  views int
  author_id int [not null, ref: > users.id]
  created_at datetime [default: `now()`, not null]
  updated_at datetime [default: `now()`, not null]
}

table followers{
  id int [pk, increment]
  follower_userid int [not null, ref: < users.id]
  following_userid int [not null, ref: > users.id]
  followedDate datetime [default: `now()`, not null]
  unfollowedDate datetime [default: `now()`]
  created_at datetime [default: `now()`, not null]
  updated_at datetime [default: `now()`, not null]
}

table comments{
  id int [pk, increment]
  comment text
  edited boolean
  user_id int [not null, ref: > users.id]
  story_id int [not null, ref: > stories.id]
  created_at datetime [default: `now()`, not null]
  updated_at datetime [default: `now()`, not null]
}

table likes{
  id int [pk, increment]
  user_id int [not null, ref: > users.id]
  stories_id int [not null, ref: > stories.id]
  created_at datetime [default: `now()`, not null]
  updated_at datetime [default: `now()`, not null]
}

table tags{
  id int [pk, increment]
  stories_id int [not null, ref: > stories.id]
  topics_id int [not null, ref: > topics.id]
  created_at datetime [default: `now()`, not null]
  updated_at datetime [default: `now()`, not null]
}

table categories{
  id int [pk, increment]
  category varchar(30)
  created_at datetime [default: `now()`, not null]
  updated_at datetime [default: `now()`, not null]
}

table bookmarks{
  id int [pk, increment]
  user_id int [not null, ref: > users.id]
  stories_id int [not null, ref: > stories.id]
  created_at datetime [default: `now()`, not null]
  updated_at datetime [default: `now()`, not null]
}

table topics{
  id int [pk, increment]
  topic varchar(30) [not null]
  category_id int [not null, ref: > categories.id]
  created_at datetime [default: `now()`, not null]
  updated_at datetime [default: `now()`, not null]
}