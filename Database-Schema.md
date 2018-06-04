# Schema Information
## ```users```

| Column Name | DataType | Details |
|-------------|----------|---------|
| id          | Integer  | not null, Primary Key |
| username | String | not null|
| email | String | not null, indexed, unique  |
| password digest | String | not null |
| session token | String | not null, indexed, unique |

## ```groups```

| Column Name | DataType | Details |
|-------------|----------|---------|
| id | Integer | not null, Primary Key |
| organizer_id | Integer | not null, indexed, foreign key |
| title | String | not null, indexed, unique |
|description | text | |

## ```categories```

| Column Name | DataType | Details |
|-------------|----------|---------|
| id | Integer | not null, Primary Key |
| title | String | not null, indexed, unique |
|description | text | |

## ```events```


| Column Name | DataType | Details |
|-------------|----------|---------|
| id | Integer | not null, Primary Key |
| organizer_id | Integer | not null, indexed, foreign key |
| title | String | not null, indexed, unique |
|description | text | |
| address | Text | not null |
| start_date | Date | not null, indexed |
| end_date | Date | not null |
| start_time | Time | not null, indexed |
| end_time | Time | not null |
| group_id | Integer | not null, Foreign Key, indexed |

## ```group_images```

| Column Name | DataType | Details |
|-------------|----------|---------|
|id|Integer|not null, Primary Key|
| url | string | not null |
| group_id | integer | not null, Foreign Key, indexed |

## ```event_images```

| Column Name | DataType | Details |
|-------------|----------|---------|
|id|Integer|not null, Primary Key|
| url | string | not null |
| event_id | integer | not null, Foreign Key, indexed |

## ```category_images```

| Column Name | DataType | Details |
|-------------|----------|---------|
|id|Integer|not null, Primary Key|
| url | string | not null |
| category_id | integer | not null, Foreign Key, indexed |

## ```user_images```

| Column Name | DataType | Details |
|-------------|----------|---------|
|id|Integer|not null, Primary Key|
| url | string | not null |
| user_id | integer | not null, Foreign Key, indexed |

## ```event_index``` for RSVPs

| Column Name | DataType | Details |
|-------------|----------|---------|
|id|Integer|not null, Primary Key|
|user_id| Integer| not null, Foreign Key |
|event_id| Integer| not null, Foreign Key |

## ```group_index```

| Column Name | DataType | Details |
|-------------|----------|---------|
|id|Integer|not null, Primary Key|
|user_id| Integer| not null, Foreign Key |
|group_id| Integer| not null, Foreign Key |