Schema for PostgresQL using Sequelize ORM

## `Users`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key, increment   |
| `username`        | string(50)    | not null, unique |
| `email`           | string(50)    | not null, unique |
| `hashedPassword`  | string.binary    | not null                  |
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
| `streetAddress`     | string(50)  | not null |
| `city`            | string(20)  | not null |
| `state`            | string(2)  | not null |
| `zipCode`            | string(5)  | not null |
| `categoryId`         | integer  | not null, foreign key                |
| `createdAt`          | timestamp  | not null                       |
| `updatedAt`          | timestamp  | not null                       |

- `categoryId` references `Categories` table
- Sequelize `belongsTo` `Category` association

  
## `Categories`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string(30)  | not null |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- Sequelize `hasMany` `Restaurants` association


## `visitedRestaurants`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `usersId`         | integer   | not null, foreign key |
| `restaurantId`    | integer   | not null, foreign key|
| `createdAt`       | timestamp  | not null                  |
| `updatedAt`       | timestamp  | not null                  |

- Sequelize `belongsToMany` `Users` through `visitedRestaurants`
- Sequelize `belongsToMany` `Restaurants` through `visitedRestaurants`

## `wantToVisit`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `usersId`         | integer   | not null, foreign key |
| `restaurantId`    | integer   | not null, foreign key|
| `createdAt`       | timestamp  | not null                  |
| `updatedAt`       | timestamp  | not null                  |

- Sequelize `belongsToMany` `Users` through `wantToVisit`
- Sequelize `belongsToMany` `Restaurants` through `wantToVisit`

## `Comments`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `comment`          | string(280)   | not null         |
| `usersId`         | integer   | not null, foreign key |
| `restaurantId`    | integer   | not null, foreign key|
| `createdAt`       | timestamp  | not null                  |
| `updatedAt`       | timestamp  | not null                  |

- Sequelize `belongsTo` `Users`
- Sequelize `belongsTo` `Restaurants`

## `Ratings`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `rating`              | integer  | not null        |
| `usersId`         | integer   | not null, foreign key |
| `restaurantId`    | integer   | not null, foreign key|
| `createdAt`       | timestamp  | not null                  |
| `updatedAt`       | timestamp  | not null                  |

- Sequelize `belongsTo` `Users`
- Sequelize `belongsTo` `Restaurants`
