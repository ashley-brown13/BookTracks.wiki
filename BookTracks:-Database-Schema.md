![](<iframe width="560" height="315" src='https://dbdiagram.io/embed/6061467cecb54e10c33dae4a'> </iframe>)

## **Users**

|Column Name  | Data Type   | Details   |
| ----------- | ----------- | --------- |
| id          | integer         | not null, primary key |
| username    | string(30)      | not null, unique       |
| email       | string(256)     | not null, unique |
| hashedPassword | string.binary | not null
| createdAt   | datetime        | not null
| updatedAt   | datetime        | not null

## **Books**
|Column Name  | Data Type   | Details   |
| ----------- | ----------- | --------- |
| id          | integer     | not null, primary key |
| title       | string(200) | not null, unique      |
| author      | string(50)  | not null              |
| synopsis    | text        | not null              |
| genre       | string(30)  | not null              |
| imageURL    | string(256) | not null              |
| createdAt   | datetime    | not null              |
| updatedAt   | datetime    | not null              |

## **Playlists**
|Column Name  | Data Type   | Details   |
| ----------- | ----------- | --------- |
| id          | integer     | not null, primary key |
| title       | string(50)  | not null              |
| upVote      | integer     | not null              |
| downVote    | integer     | not null              |
| description | text        | not null              |
| spotifyLink | text        | not null              |
| bookId      | integer     | not null, foreign key |
| userId      | integer     | not null, foreign key |
| createdAt   | datetime    | not null              |
| updatedAt   | datetime    | not null              |

* userId references Users table
* bookId references Books table


## **BONUS: Comments**
|Column Name  | Data Type   | Details   |
| ----------- | ----------- | --------- |
| id          | integer     | not null, primary key |
| comment     | text        | not null              |
| playlistId  | integer     | not null, foreign key |
| userId      | integer     | not null, foreign key |
| createdAt   | datetime    | not null              |
| updatedAt   | datetime    | not null              |

* userId references Users table
* playlistId references Playlists table

