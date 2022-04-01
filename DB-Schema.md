![flickr](https://user-images.githubusercontent.com/18482572/161336363-9592e766-ac69-45a7-bd12-a4c368c421ec.jpeg)

# **Database Schema**

## `Users`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| userName       | varchar   | not null, unique          |
| email          | varchar   | not null, unique          |
| hashedassword  | varchar   | not null                  |

## `Comments`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| userId      | integer   | not null, foreign key     |
| imageId     | integer   | not null, unique          |
| comment     | text      | not null                  |

## `Albums`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| userId      | integer   | not null, foreign key     |
| title       | varchar   | not null                  |

## `Images`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| userId      | integer   | not null, foreign key     |
| albumId     | integer   | not null                  |
| imageUrl    | varchar   | not null                  |


