![](<iframe width="560" height="315" src='https://dbdiagram.io/embed/61fddab185022f4ee540c713'> </iframe>)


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
