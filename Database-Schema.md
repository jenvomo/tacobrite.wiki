### Users Table

|   column name   | data type |          details          |
|:---------------:|:---------:|:-------------------------:|
|        `id`       |  integer  | not null, unique, indexed, primary key |
|      `email`      |   string  | not null, unique, indexed |
| `password_digest` |   string  |          not null         |
|  `session_token`  |   string  | not null, unique, indexed |

### Events Table

| column name | data type |   details   |
|:-----------:|:---------:|:-----------:|
|    `id`    |   integer  |   not null, unique, indexed, primary key  |
|    `title`    |   string  |   not null  |
| `description` |    text   |   not null  |
|     `date`    |    date   |   not null  |
|     `time`    |    time   |   not null  |
|   `loc_line_one`  |   string  |   not null  |
|   `loc_line_two`  |   string  |   not null  |
|   `loc_city`  |   string  |   not null  |
|   `loc_state`  |   string  |   not null  |
|   `loc_zip`  |   string  |   not null  |
|   `loc_lat`  |   string  |   not null  |
|   `loc_long`  |   string  |   not null  |

### Registration / Tickets Table

|  column name  | data type |   details   |
|:-------------:|:---------:|:-----------:|
|    `id`   |  integer  |   not null, unique, indexed, primary key  |
|    `event_id`   |  integer  |   not null, indexed, foreign key  |
|     `price`     |   float   |   not null  |
|      `fee`      |   float   |   not null  |
|      `info`     |    text   |      -      |
| `sale_end_date` |  datetime |   not null  |

* `event_id` will correspond to the event the ticket is for

### Categories Table

| column name | data type |   details   |
|:-----------:|:---------:|:-----------:|
|    `id`    |   integer  |   not null, unique, indexed, primary key  |
|    `title`    |   string  |   not null, unique, indexed  |
| `description` |    text   |   not null  |

## Joins Tables

### My Tickets Joins Table

| column name | data type |   details   |
|:-----------:|:---------:|:-----------:|
|   `id`  |  integer  |   not null, indexed, primary key  |
|   `event_id`  |  integer  |   not null, indexed, foreign key  |
|   `user_id`   |  integer  |   not null, indexed, foreign key  |

* `event_id` will point to the event that the user (`user_id`) is attending

### Categories Joins Table

| column name | data type |   details   |
|:-----------:|:---------:|:-----------:|
|   `id`  |  integer  |   not null, indexed, primary key  |
|   `event_id`  |  integer  |   not null, indexed, foreign key  |
| `category_id` |  integer  |   not null, indexed, foreign key  |

* `event_id` will point to the event that is in the category (`category_id`)