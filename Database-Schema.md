![DatabaseSchema](https://i.imgur.com/pZApnLU.png)

# Users
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| username  | string | not null |
| email  | string  | not null, indexed, unique  |
| hashedPassword  | binary string | not null |
| createdAt  | datetime | not null  |
| updatedAt  | datetime | not null  |

* index on `email, unique: true`

# Photos
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
|id|	integer|	not null, primary key|
|userId|	integer	|not null, foreign key|
|title|	string	|not null|
|description|	string	|nullable|
|createdAt  |	datetime|	not null|
|updatedAt |	datetime|	not null|

* `userId` references `users` table

# Albums
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
|id	|integer|	not null, primary key|
|userId	|integer	|not null, foreign key|
|title|	string|	not null|
|description|	string|	nullable|
|createdAt  |	datetime|	not null|
|updatedAt  |	datetime|	not null|

* `userId` references `users` table

# AlbumPhotos
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
|photoId|integer|not null, foreign key|
|albumId	|integer|not null, foreign key|
|createdAt  |	datetime|	not null|
|updatedAt  |	datetime|	not null|

* `photoId` references `photos` table
* `userId` references `users` table
* Unique index on `[photoId, albumId]`

# Comments
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
|id	|integer	|not null, primary key|
|userId|	integer	|not null, indexed, foreign key|
|photoId|	integer	|indexed, foreign key|
|content|	string|not null|
|createdAt  |	datetime|	not null|
|updatedAt  |	datetime|	not null|

* `userId` references `users` table
* `photoId` references `photos` table

