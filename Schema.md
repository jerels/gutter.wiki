## User

| column name  | data type  | details  |
|:-:|:-:|:-:|
|  id | integer  | primary key, not null  |
| username  | string  | not null, unique  |
| email  | string  | not null, unique  |
| hashedPassword  | binary  | not null  |

## Review

| column name  | data type  | details  |
|:-:|:-:|:-:|
|  id | integer  | primary key, not null  |
| content  | string  | not null  |
| starRating  | integer  | nullable  |
| userId  | integer  | not null, foreign key  |
| issueId  | integer  | not null, foreign key  |

## Issue

| column name  | data type  | details  |
|:-:|:-:|:-:|
|  id | integer  | primary key, not null  |
| comicVineId  | integer  | not null, unique  |


## Join Tables

### UserIssue

| column name  | data type  | details  |
|:-:|:-:|:-:|
|  id | integer  | primary key, not null  |
| userId  | integer  | not null, foreign key  |
| issueId  | integer  | not null, foreign key  |

### FollowTable

| column name  | data type  | details  |
|:-:|:-:|:-:|
|  id | integer  | primary key, not null  |
| followingId  | integer  | not null, foreign key  |
| followedId  | integer  | not null, foreign key  |