

## Users
| column name | datatype | details   |
| ----------- | -------- | -------   |
| id | integer | primary key, not null |
| username | varchar(30) | not null, unique |
| email | varchar(256) | not null, unique |
| hashedPassword | string.binary | not null |

## songs

| column name | datatype | details   |
| ----------- | -------- | -------   |
| id | integer| primary key, not null|
| userId | integer | not null |
| albumId | integer | not null |
| url | varchar | not null |
| title | varchar | not null |

## comments 
| column name | datatype | details   |
| ----------- | -------- | -------   |
| id | integer | primary key, not null |
| userId | integer | not null |
| songId | integer | not null |
| body | text | not null |

## albums
| column name | datatype | details   |
| ----------- | -------- | -------   |
| id | integer | primary key, not null |
| userId | integer | not null |
| title | varchar | not null |
| imageUrl | varchar | not null |
