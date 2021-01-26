Schema for PostreSQL using SQLAlchemy ORM.

## `Users`
| Column Name    | Data Type | Details                        |
|----------------|:---------:|--------------------------------|
| id             | integer   | not null, primary key          |
| username       | string    | not null, indexed, foreign key |
| email          | string    | not null, indexed, foreign key |
| hashedPassword | string    | not null                       |
| createdAt      | datetime  | not null                       |
| updatedAt      | datetime  | not null                       |

* unique `username`
* unique `email`

## `Quizzes`
|    Column Name   | Data Type |        Details        |
|------------------|:---------:|-----------------------|
|        id        |  integer  | not null, primary key |
|      user_id     |  integer  | not null, foreign key |
|    category_id   |  integer  | not null, foreign key |
|       name       |   string  |        not null       |
| questionQuantity |  integer  |        not null       |
|     isPrivate    |  boolean  |        not null       |
|  hashedPassword  |   string  |                       |
