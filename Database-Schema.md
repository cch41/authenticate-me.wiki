# **Database Schema**

## `users`

| column name    | data type     | details                   |
|----------------|---------------|---------------------------|
| id             | integer       | not null, primary key     |
| username       | string(4,30)  | not null, unique          |
| email          | string(3, 256)| not null, unique          |
| hashedPassword | string        | not null, unique          |
| created_at     | datetime      | not null                  |
| updated_at     | datetime      | not null                  |

* index on `email, unique: true`

## `bookings`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| date          | dateonly  | not null              |
| userId        | integer   | not null, foreign key |
| locationId    | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `userId` references `users` table
* `locationId` references `locations` table

## `locations`

| column name   | data type        | details               |
|---------------|------------------|-----------------------|
| id            | integer          | not null, primary key |
| name          | string(4,50)     | not null              |
| cost          | integer          | not null              |
| address       | string           | not null              |
| unit          | string           |                       |
| city          | string           | not null              |
| state         | string           | not null              |
| country       | string           | not null              |
| zipcode       | integer          | not null              |
| description   | string(50, 1000) | not null              |
| userId        | integer          | not null, foreign key |
| created_at    | datetime         | not null              |
| updated_at    | datetime         | not null              |

* `userId` references `users` table and denotes the host

## `locationtags`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| locationId    | integer   | not null, foreign key |
| tagId         | integer   | not null, foreign key |

* `locationId` references `locations` table
* `tagId` references `tags` table

## `tags`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| name          | string(50)| not null              |

## `reviews`

| column name   | data type   | details               |
|---------------|-------------|-----------------------|
| id            | integer     | not null, primary key |
| content       | string(500) | not null              |
| userId        | integer     | not null, foreign key |
| locationId    | integer     | not null, foreign key |
| created_at    | datetime    | not null              |
| updated_at    | datetime    | not null              |

* `userId` references `users` table and denotes the guest
* `locationId` references `locations` table