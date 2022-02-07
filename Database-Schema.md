

## Users
| column name | datatype | details   |
| ----------- | -------- | -------   |
| id | integer | primary key, not null |
| username | varchar(30) | not null, unique |
| email | varchar(256) | not null, unique |
| hashedPassword | string.binary | not null |

## Songs

| column name | datatype | details   |
| ----------- | -------- | -------   |
| id | integer| primary key, not null|
| userId | integer | not null |
| songUrl | varchar | not null |
| imageUrl | varchar | not null |
| title | varchar | not null |

* `userId` references Users table.

## Profile
| column name | datatype | details   |
| ----------- | -------- | -------   |
| id | integer | primary key, not null |
| userId | integer | not null |
| profilePicUrl | varchar | not null |
| name | varchar | not null |
| location | varchar | not null
| bio | text | not null |

* `userId` references Users table.

## Comments 
| column name | datatype | details   |
| ----------- | -------- | -------   |
| id | integer | primary key, not null |
| userId | integer | not null |
| songId | integer | not null |
| body | text | not null |

* `userId` references Users table.
* `songId` references Songs table.

