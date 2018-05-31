# Schema Information
## Users

| Column Name | DataType | Details |
|-------------|----------|---------|
| id          | Integer  | not null, Primary Key |
| name | String | not null |
| password digest | String | not null |
| session token | String | not null, indexed, unique |

## Groups


| Column Name | DataType | Details |
|-------------|----------|---------|
| id | Integer | not null, Primary Key |
| title | String | not null, indexed, unique |
|description | text | |
|profile_pic_address | text | |
| photos | Array | |

## Events


| Column Name | DataType | Details |
|-------------|----------|---------|
| id | Integer | not null, Primary Key |
| title | String | not null, indexed, unique |
|description | text | |
|profile_pic_address | text | |
| photos | Array | |
| address | Text | not null |
| start_date | Date | not null, indexed |
| end_date | Date | not null |
| start_time | Time | not null, indexed |
| end_time | Time | not null |

## event_group_index

| Column Name | DataType | Details |
|-------------|----------|---------|
|id|Integer|not null, Primary Key|
|event_id| Integer| not null, Foreign Key |
|group_id| Integer| not null, Foreign Key |

## event_user_index

| Column Name | DataType | Details |
|-------------|----------|---------|
|id|Integer|not null, Primary Key|
|user_id| Integer| not null, Foreign Key |
|event_id| Integer| not null, Foreign Key |

## group_index

| Column Name | DataType | Details |
|-------------|----------|---------|
|id|Integer|not null, Primary Key|
|user_id| Integer| not null, Foreign Key |
|group_id| Integer| not null, Foreign Key |