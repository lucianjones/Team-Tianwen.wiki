![My Database Schema](https://dbdiagram.io/d/605e3705ecb54e10c33d79a3)

# Users

| __Column Name__ | __Data type__ | __Details__ |
|-------------|------------|------------|
|     id      | integer    | not null, primary key     |
|    username | string     | not null, unique  |
| hashedPassword | string.binary | not null, unique
| email |  string | not null, indexed, unique|
| created_at | datetime | not null|
| updated_at | datetime | not null|

# Questions

| __Column Name__ | __Data type__ | __Details__ |
|-------------|------------|------------|
|     id      |  integer   | not null, primary key     |
|   title     |  string    | not null |
| description |  string    | not null|
| userId      |  integer   | not null, foreign Key |
| created_at | datetime | not null|
| updated_at | datetime | not null|


# Answers

| __Column Name__ | __Data type__ | __Details__ |
|-------------|------------|------------|
|     id      |  integer   | not null, primary key     |
| description |  string    | not null|
| userId      |  integer   | not null, foreign Key |
| questionId | integer | not null, foreign Key |
| created_at | datetime | not null|
| updated_at | datetime | not null|

# Votes

| __Column Name__ | __Data type__ | __Details__ |
|-------------|------------|------------|
|     id      |  integer   | not null, primary key     |
| answerId |  integer | not null, foreign key|
| userId | integer | not null, foreign Key |
| created_at | datetime | not null|
| updated_at | datetime | not null|

