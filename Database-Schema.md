# **Database Schema**

## `Users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| firstName    | string    | not null                 |
| lastName    | string    | not null                 |
| username    | string    | not null                 |
| email       | string    | not null, unique          |
| hashedPassword | string | not null                  |
| professionalUser | boolean | not null                  |
| createdAt  | datetime  | not null                  |
| updatedAt  | datetime  | not null                  |

## `Photos`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| userId      | integer   | not null         |
| title   | string    | not null                 |
| caption  | string    |             |
| photoURL  | string    | not null                 |
| createdAt  | datetime  | not null                  |
| updatedAt  | datetime  | not null                  |

## `Albums`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| userId  | string    | not null                 |
| title   | string    | not null                 |
| description  | string    |                 |
| createdAt  | datetime  | not null                  |
| updatedAt  | datetime  | not null                  |

## `AlbumPhotos`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| photoId   | integer    | not null                 |
| albumId   | integer    | not null                |
| createdAt  | datetime  | not null                  |
| updatedAt  | datetime  | not null                  |

## `Comments`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| userId  | int    | not null                 |
| photoId   | int    | not null                 |
| comment   | string    |                  |
| createdAt  | datetime  | not null                  |
| updatedAt  | datetime  | not null                  |

## `Favorite`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| userId  | integer    | not null                 |
| photoId   | integer    | not null                 |

## `Locations`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name   | string    |                  |
| city   | string    |                  |
| country   | string    |        not null          |
| latitude   | float    |       not null           |

## `PhotoLocations`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| photoId | integer    | not null                |
| locationId   | integer    | not null                |

## `Favorites`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| userId  | int    | not null                 |
| photoId   | int    | not null                |
