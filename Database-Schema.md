![Screenshot (187)](https://user-images.githubusercontent.com/73143747/184712322-7bbf58b3-40e7-4e6d-b125-70d6528ab6e4.png)

##  `users`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| username | string(40) | not null |
| email | string(100) | not null, unique |
| hashed_password | string(20) | not null, BINARY |
| created_at | date | not null |
| updated_at | date | not null |

* index on `email, unique: true`

## `movies`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| name | string(100) | not null |
| description | float | not null |
| img_one | string(2000) | not null |
| img_one | string(2000) |
| img_one | string(2000) |
| img_one | string(2000) |
| created_at | date | not null |
| updated_at | date | not null |

## `categories`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| name | string(100) | not null |
| created_at | date | not null |
| updated_at | date | not null |

## `movie_categories`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| movie_id | integer | foreign key |
| category_id | integer | foreign key |

* `movie_id` references `Movies` table
* `category_id` references `Categories` table

## `watchlists`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| user_id | integer | foreign key |
| movie_id | integer | foreign key |
| created_at | date | not null |
| updated_at | date | not null |

* `user_id` references `Users` table
* `movie_id` references `Movies` table


