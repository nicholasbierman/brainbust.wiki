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