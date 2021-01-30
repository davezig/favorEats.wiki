Schema for PostgresQL using Sequelize ORM

## `Users`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key, increment   |
| `username`        | string(20)    | not null, unique |
| `email`           | string(50)    | not null, unique |
| `hashedPassword`  | string(10)    | not null                  |
| `createdAt`       | timestamp  | not null                  |
| `updatedAt`       | timestamp  | not null                  |

- unique index on `username`
- unique index on `email`
- Sequelize `hasMany` `Restaurants` association
- Sequelize `hasMany` `Comments` association
- Sequelize `hasMany` `Ratings` association

## `Restaurants`

| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string(100)    | not null                       |
| `description`        | string(300)    | not null                       |
| `locationId`         | integer   | not null, foreign key |
| `categoryId`         | integer  | not null, foreign key                |
| `createdAt`          | timestamp  | not null                       |
| `updatedAt`          | timestamp  | not null                       |

- `locationId` references `Locations` table
- `categoryId` references `Categories` table
- Sequelize `belongsTo` `Category` association
- Sequelize `belongsTo` `Location` association

  
## `Categories`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string(30)  | not null |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- Sequelize `hasMany` `Restaurants` association

## `Locations`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `streetAddress`     | string(50)  | not null |
| `city`            | string(20)  | not null |
| `state`            | string(2)  | not null |
| `zipCode`            | string(5)  | not null |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- Sequelize `hasMany` `Restaurants` association

## `visitedRestaurants`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `usersId`         | integer   | not null, foreign key |
| `restaurantId`    | integer   | not null, foreign key|

- Sequelize `belongsToMany` `Users` through `visitedRestaurants`
- Sequelize `belongsToMany` `Restaurants` through `visitedRestaurants`

## `wantToVisit`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `usersId`         | integer   | not null, foreign key |
| `restaurantId`    | integer   | not null, foreign key|

- Sequelize `belongsToMany` `Users` through `wantToVisit`
- Sequelize `belongsToMany` `Restaurants` through `wantToVisit`

## `Comments`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `comment`          | string(280)   | not null         |
| `usersId`         | integer   | not null, foreign key |
| `restaurantId`    | integer   | not null, foreign key|

- Sequelize `belongsTo` `Users`
- Sequelize `belongsTo` `Restaurants`

## `Ratings`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `rating`              | integer  | not null        |
| `usersId`         | integer   | not null, foreign key |
| `restaurantId`    | integer   | not null, foreign key|

- Sequelize `belongsTo` `Users`
- Sequelize `belongsTo` `Restaurants`
