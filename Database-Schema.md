# Schema Information
## Users

| Column Name | DataType | Details |
|-------------|----------|---------|
| id          | Integer  | not null, Primary Key |
| username | String | not null, indexed, unique |
| email | String | not null |
| password digest | String | not null |
| session token | String | not null, indexed, unique |

## Groups

| Column Name | DataType | Details |
|-------------|----------|---------|
| id | Integer | not null, Primary Key |
| title | String | not null, indexed, unique |
|description | text | |
| organizer_id | Integer | not null, indexed, foreign key |

## Categories

| Column Name | DataType | Details |
|-------------|----------|---------|
| id | Integer | not null, Primary Key |
| title | String | not null, indexed, unique |
|description | text | |

## Events


| Column Name | DataType | Details |
|-------------|----------|---------|
| id | Integer | not null, Primary Key |
| title | String | not null, indexed, unique |
|description | text | |
| organizer_id | Integer | not null, indexed, foreign key |
| address | Text | not null |
| start_date | Date | not null, indexed |
| end_date | Date | not null |
| start_time | Time | not null, indexed |
| end_time | Time | not null |
| group_id | Integer | not null, Foreign Key, indexed |

## Groupimages

| Column Name | DataType | Details |
|-------------|----------|---------|
|id|Integer|not null, Primary Key|
| url | string | not null |
| group_id | integer | not null, Foreign Key, indexed |

## Eventimages

| Column Name | DataType | Details |
|-------------|----------|---------|
|id|Integer|not null, Primary Key|
| url | string | not null |
| event_id | integer | not null, Foreign Key, indexed |

## CategoryImages

| Column Name | DataType | Details |
|-------------|----------|---------|
|id|Integer|not null, Primary Key|
| url | string | not null |
| category_id | integer | not null, Foreign Key, indexed |

## UserImages

| Column Name | DataType | Details |
|-------------|----------|---------|
|id|Integer|not null, Primary Key|
| url | string | not null |
| user_id | integer | not null, Foreign Key, indexed |

## event_index for RSVPs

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