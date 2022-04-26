![Screen Shot 2022-04-01 at 20 53 30](https://user-images.githubusercontent.com/18482572/161365194-de556fa3-7b1d-4d05-b3f8-119b604718cd.png)


# **Database Schema**

## `Users`
***
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| userName       | string    | not null, unique          |
| email          | string    | not null, unique          |
| hashedpassword  | string    | not null                  |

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

## `Favorites`
***
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| userId      | integer   | not null, foreign key     |
| imageId     | integer   | not null, foreign key     |
| favorited   | boolean   | not null                  |
* `userId` references `Users` table
* `imageId` references `Images` table
