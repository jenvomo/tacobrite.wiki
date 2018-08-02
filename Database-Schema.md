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
|   `location`  |   string  |   not null  |
|     `tags`    |   string  |      -      |

### Registration / Tickets Table

|  column name  | data type |   details   |
|:-------------:|:---------:|:-----------:|
|    `event_id`   |  integer  |   not null  |
|     `price`     |   float   |   not null  |
|      `fee`      |   float   |   not null  |
|      `info`     |    text   |      -      |
| `sale_end_date` |  datetime |   not null  |

### Categories Table

| column name | data type |   details   |
|:-----------:|:---------:|:-----------:|
|    `title`    |   string  |   not null  |
| `description` |    text   |   not null  |

## Joins Tables

### My Tickets Joins Table

| column name | data type |   details   |
|:-----------:|:---------:|:-----------:|
|   `event_id`  |  integer  |   not null  |
|   `user_id`   |  integer  |   not null  |

### Categories Joins Table

| column name | data type |   details   |
|:-----------:|:---------:|:-----------:|
|   `event_id`  |  integer  |   not null  |
| `category_id` |  integer  |   not null  |
