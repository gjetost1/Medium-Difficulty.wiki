database template
### `users`

| column name   | data type     |     details       |
| ------------- |:-------------:|:-----------------:|
| id            | Serial        |  Primary Key      |
| username      | STRING(20)    |   unique          |
| hashedpassword| STRING.BINARY |                   |

* index on `email, unique: true`