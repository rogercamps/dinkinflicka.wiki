![Screen Shot 2022-04-01 at 20 17 10](https://user-images.githubusercontent.com/18482572/161363829-b222f221-f2aa-4762-b8bf-b6914dd9f850.png)

# **Database Schema**

## `Users`
***
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| userName       | string    | not null, unique          |
| email          | string    | not null, unique          |
| hashedassword  | string    | not null                  |

## `Comments`
***
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| userId      | integer   | not null, foreign key     |
| imageId     | integer   | not null                  |
| comment     | string    | not null                  |
* `userId` references `Users` table

## `Images`
***
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| userId      | integer   | not null, foreign key     |
| imageUrl    | text      | not null                  |
| title       | string    | not null                  |
* `userId` references `Users` table

## `Likes`
***
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| userId      | integer   | not null, primary key     |
| imageId     | integer   | not null, foreign key     |
| liked       | boolean   | not null                  |
* `userId` references `Users` table
* `imageId` references `Images` table
