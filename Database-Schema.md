## Database Schema
<img width="840" alt="DatabaseSchema" src="https://user-images.githubusercontent.com/92548825/160266513-0fb38ae8-920d-4223-805e-813e561d24e2.png">

## Users

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| username | string(50)  | not null, unique |
| email | string | not null, unique |
| hashPassword| string | not null|
| profile_img_src | text | not null |


## Games

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| name | string | not null |
| description | text | not null |
| img_src | string | not null |
| createdAt | datetime | not null |

## Shelves

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| name | string | not null |
| user_id | integer | not null, foreign key references Users |


## GamesShelves

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| game_id | integer | not null, foreign key references Games |
| shelf_id | integer | not null, foreign key references Shelves |


## Reviews

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| user_id | integer | not null, foreign key references Users |
| game_id | integer | not null, foreign key references Games |
| content | text | not null |
| rating | integer | nullable |
