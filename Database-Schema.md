**Users**

| Columns     | Data Types | Details    |
|-------------|-----------|------------|
| id          | integer   | PK not null|
| username    | string(30)    | not null , unique  |
| email       | string(256)    | not null, unique   |
| hashed password    | string    | not null|
| biography   | string      |            |
|city | string |            |
| profilePhotoURL  | string    | |

**Cars**

| Columns       | Data Types | Details    |
|-------------|-----------|------------|
| id          | integer   | PK not null|
| userId    | integer   | not null FK  |
| name       | string    | not null, unique   |
| model   | string    | not null|
| numberOfSeats   | integer      |  not null |
|features | string | not null         |
| rules  | string    | not null |
|fuelType | string | not null       |
| licensePlateNumber  | string    | not null |
|price | numeric(7,2) | not null |

* userId references Users table

**Images**

| Columns       | Data Types | Details    |
|-------------|-----------|------------|
| id          | integer   | PK not null|
| carId    | integer   | not null FK  |
| imageURL  | string    | not null   |

* carId references Cars table

**Reviews**

| Columns       | Data Types | Details    |
|-------------|-----------|------------|
| id          | integer   | PK not null|
| userId    | integer   | not null FK  |
| carId  | integer    | not null FK |
| content  | text    | not null   |

* userId references Users table
* carId references Cars table
