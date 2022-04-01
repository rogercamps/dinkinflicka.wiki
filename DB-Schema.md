![flickr](https://user-images.githubusercontent.com/18482572/161336363-9592e766-ac69-45a7-bd12-a4c368c421ec.jpeg)

# **Database Schema**

## `Users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| userName    | string    | not null, unique          |
| email       | string    | not null, unique          |
| password    | string    | not null                  |