# Schema Information
## Users

| Column Name | DataType | Details |
|-------------|----------|---------|
| id          | Integer  | not null, Primary Key |
| name | String | not null |
| password digest | String | not null |
| session token | String | not null, indexed, unique |
| group_index_id | Integer | Foreign Key, indexed, unique |
| event_user_index_id | Integer | Foreign Key, indexed, unique |

## Groups


| Column Name | DataType | Details |
|-------------|----------|---------|
| id | Integer | not null, Primary Key |
| title | String | not null, indexed, unique |
|description | text | |
|profile_pic_address | text | |
|group_index_id| Integer | Foreign Key, indexed, unique|
|event_group_index_id| Integer | Foreign Key, indexed, unique|
| photos | Array | |
## Events


| Column Name | DataType | Details |
|-------------|----------|---------|
| id | Integer | not null, Primary Key |
| title | String | not null, indexed, unique |
|description | text | |
|profile_pic_address | text | |
|event_group_index_id| Integer | Foreign Key, indexed, unique|
|event_user_index_id| Integer | Foreign Key, indexed, unique|
| photos | Array | |
| address | Text | not null |
| start_date | Date | not null, indexed |
| end_date | Date | not null |
| start_time | Time | not null, indexed |
| end_time | Time | not null |