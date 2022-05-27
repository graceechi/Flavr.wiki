![Flavr-db](https://user-images.githubusercontent.com/90019010/170790092-dcc88f2e-7c28-4af7-b9a9-4253f39eb777.png)

### `Users`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| username | string | not null, unique |
| email | string | not null, unique |
| hashedPassword | string | not null, BINARY |
| created_at | timestamp | not null |
| updatedAt | timestamp | not null |

### `Photos`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| userId | integer | not null, fk |
| imageUrl | text | not null |
| caption | string | |
| favesCount | integer | not null, default 0 |
| created_at | timestamp | not null |
| updatedAt | timestamp | not null |

* `userId` references `Users` table

### `Comments`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| userId | integer | not null, fk |
| photoId | integer | not null, fk |
| comment | string | not null |
| created_at | timestamp | not null |
| updatedAt | timestamp | not null |

* `userId` references `Users` table
* `photoId` references `Photos` table

### `Faves`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| userId | integer | not null, fk |
| photoId | integer | not null, fk |

* `userId` references `Users` table
* `photoId` references `Photos` table