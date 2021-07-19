![DatabaseSchema](https://i.imgur.com/Wltq9ru.png)

# Users
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| username  | string | not null |
| hashed_password  | binary string | not null |
| email  | string  | not null, indexed, unique  |
| created_at  | datetime | not null  |
| updated_at  | datetime | not null  |

* index on `email, unique: true`

# Questions
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
|id|	integer|	not null, primary key|
|title|	string	|not null|
|content|	string	|not null|
|userId|	integer	|not null, foreign key|
|created_at|	datetime|	not null|
|updated-at|	datetime|	not null|

* `userId` references `users` table

# Answers
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
|id	|integer|	not null, primary key|
|content|	string|	not null|
|userId	|integer	|not null, foreign key|
|questionId|	integer	|not null, foreign key|
|created_at|	datetime|	not null|
|updated-at|	datetime|	not null|

* `userId` references `users` table
* `questionId` references `questions` table

# up/down Votes
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
|id	|integer	|not null, primary key|
|userId|	integer	|not null, indexed, foreign key|
|questionId|	integer	|indexed, foreign key|
|answerId|	integer|	indexed, foreign key, Unique|

* `userId` references `users` table
* `questionId` references `questions` table
* `answerId` references `answers` table
* Unique index on `[userId, questionId]`
* Unique index on `[userId, answerId]`
