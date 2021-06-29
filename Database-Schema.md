## Tables

### Users

| ColumnName      | DataType      | Details                   |
| --------------- | ------------- | ------------------------- |
| id              | integer       | not null, primary key     |
| username        | string(40)    | not null                  |
| email           | string(255)   | unique, not null          |
| hashed_password | string(255)   | not null                  |
| createdAt       | timestamp     | not null                  |
| updatedAt       | timestamp     | not null                  |

### Lists

| ColumnName  | DataType     | Details               |
| ----------- | ------------ | --------------------- |
| id          | integer      | not null, primary key |
| listName    | string(100)  | not null              |
| user_id     | integer      | foreign key           |
| createdAt   | timestamp    | not null              |
| updatedAt   | timestamp    | not null              |
 
- user_id references user.id

### List_movie_join

| ColumnName | DataType | Details               |
| ---------- | -------- | --------------------- |
| id         | integer  | not null, primary key |
| list_id    | integer  | foreign key           |
| movie_id   | integer  | foreign key           |

- list_id references list.id
- movie_id references movie.id

### Movies

| ColumnName | DataType     | Details               |
| ---------- | ------------ | --------------------- |
| id         | integer      | not null, primary key |
| title      | string(100)  | not null              |
| description| text         |                       |
| platform   | string(100)  | not null              |
| created_at | timestamp    | not null              |
| updated_at | timestamp    | not null              |


### Reviews

| ColumnName | DataType | Details               |
| ---------- | -------- | --------------------- |
| id         | integer  | not null, primary key |
| content    | text     |                       |
| user_id    | integer  | foreign key           |
| movie_id   | integer  | foreign key           |
| createdAt  | timestamp| not null              |
| updatedAt  | timestamp| not null              |

- user_id references user.id
- movie_id references movie.id

### Friends

| ColumnName | DataType    | Details               |
| ---------- | ----------- | --------------------- |
| id         | integer     | not null, primary key |
| user_id1   | integer     | foreign key           |
| user_id2   | integer     | foreign key           |

- user_id1 references user.id
- user_id2 references user.id
