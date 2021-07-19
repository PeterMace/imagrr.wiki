![DatabaseSchema](https://i.imgur.com/LHKZIRT.png)

# Users
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| username  | string | not null |
| email  | string  | not null, indexed, unique  |
| hashed_password  | binary string | not null |
| created_at  | datetime | not null  |
| updated_at  | datetime | not null  |

* index on `email, unique: true`

# Photos
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
|id|	integer|	not null, primary key|
|userId|	integer	|not null, foreign key|
|title|	string	|not null|
|description|	string	|nullable|
|created_at|	datetime|	not null|
|updated-at|	datetime|	not null|

* `userId` references `users` table

# Albums
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
|id	|integer|	not null, primary key|
|userId	|integer	|not null, foreign key|
|description|	string|	nullable|
|created_at|	datetime|	not null|
|updated-at|	datetime|	not null|

* `userId` references `users` table

# AlbumPhotos
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
|photoId|integer|not null, foreign key|
|userId	|integer|not null, foreign key|
|created_at|	datetime|	not null|
|updated-at|	datetime|	not null|

* `photoId` references `photos` table
* `userId` references `users` table

# Comments
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
|id	|integer	|not null, primary key|
|userId|	integer	|not null, indexed, foreign key|
|photoId|	integer	|indexed, foreign key|
|content|	string|not null|
|created_at|	datetime|	not null|
|updated-at|	datetime|	not null|

* `userId` references `users` table
* `photoId` references `photos` table
* Unique index on `[userId, questionId]`
* Unique index on `[userId, answerId]`
