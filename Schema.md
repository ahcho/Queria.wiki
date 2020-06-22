## ` users `

| column name     | data type       | details                       |
| --------------- |:---------------:| -----------------------------:|
| `id`           | integer         |   not null, primary key       |
| `username`        | string          |   not null, indexed, unique   |
| `email`           | string          |   not null, indexed, unique   |
| `password_digest` | string          |   not null                    |        
| `session_token`   | string          |   not null, indexed, unique   |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`


## ` questions `
| column name   | data type     | details|
| ------------- |:-------------:| ------:|
| `id`            | integer       |  not null, indexed, unique, primary key   |
| `title`      | string        |   not null     |
| `body`        | string        |  not null    |
| `tag` (tag_id)         |   string            |  not null   |
| `author_id`             |    integer           |  not null, foreign KEY      |
* index on `id, unique: true`
* `author_id` references `users`

## ` answers `
| column name     | data type     | details|
| -------------   |:-------------:| ------:|
| `id`             | integer       |   not null, indexed, unique, primary key       |
| `body`        | string        |   not null  |
| `question_id`           | integer        |   not null, indexed, foreign key  |
| `author_id` |  integer             |     not null, indexed, foreign key          |  
* index on `id, unique: true`
* `author_id` references `users`
* `question_id` references `questions`


