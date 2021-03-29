## **Users**

|Column Name  | Data Type   | Details   |
| ----------- | ----------- | --------- |
| id          | integer         | not null, primary key |
| username   | string(30)      | not null, unique       |
| email      | string(256)     | not null, unique |
| hashedPassword | string.binary | not null
| createdAt | datetime | not null
| updatedAt | datetime | not null

## **Books**
|Column Name  | Data Type   | Details   |
| ----------- | ----------- | --------- |
| id          | integer     | not null, primary key |
| title   | string(200)      | not null, unique          |
| author   | string(200)      | not null          |
| synopsis      | text     | not null |
| genre      | string(30)    | not null |
| imageURL   | string(256)    | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |