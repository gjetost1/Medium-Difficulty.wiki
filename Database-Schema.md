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

* references 