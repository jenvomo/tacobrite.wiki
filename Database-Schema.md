### Users Table

|   column name   | data type |          details          |
|:---------------:|:---------:|:-------------------------:|
|        `id`       |  integer  | not null, unique, indexed, primary key |
|      `email`      |   string  | not null, unique, indexed |
| `first_name` |   string  |          not null         |
| `last_name` |   string  |          not null         |
| `password_digest` |   string  |          not null         |
| `img_url` |   string  |          -         |
|  `session_token`  |   string  | not null, unique, indexed |
|   `home_loc_ln_one`  |   string  |   -  |
|   `home_loc_ln_two`  |   string  |   -  |
|   `home_loc_city`  |   string  |   -  |
|   `home_loc_state`  |   string  |   -  |
|   `home_loc_zip`  |   string  |   -  |
|   `home_loc_lat`  |   float  |   -  |
|   `home_loc_long`  |   float  |  -  |

### Events Table

| column name | data type |   details   |
|:-----------:|:---------:|:-----------:|
|    `id`    |   integer  |   not null, unique, indexed, primary key  |
|    `title`    |   string  |   not null  |
| `description` |    text   |   not null  |
|     `date`    |    date   |   not null  |
|     `time`    |    time   |   not null  |
|     `end_date`    |    date   |   not null  |
|     `end_time`    |    time   |   not null  |
|     `organizer_id`    |    integer   |   not null, indexed  |
|     `organizer_name`    |    string   |   -  |
|     `organizer_description`    |    text   |   -  |
|     `img_url`    |    string   |   -  |
|   `loc_line_one`  |   string  |   not null  |
|   `loc_line_two`  |   string  |   not null  |
|   `loc_city`  |   string  |   not null  |
|   `loc_state`  |   string  |   not null  |
|   `loc_zip`  |   string  |   not null  |
|   `loc_lat`  |   float  |   not null  |
|   `loc_long`  |   float  |   not null  |

* `organizer_id` will correspond to the user(`user_id`) that created the event

### Categories Table

| column name | data type |   details   |
|:-----------:|:---------:|:-----------:|
|    `id`    |   integer  |   not null, unique, indexed, primary key  |
|    `title`    |   string  |   not null, unique, indexed  |
| `description` |    text   |   not null  |

## Joins Tables

### Tickets Joins Table

|  column name  | data type |   details   |
|:-------------:|:---------:|:-----------:|
|    `id`   |  integer  |   not null, unique, indexed, primary key  |
|    `event_id`   |  integer  |   not null, indexed, foreign key  |
|    `user_id`   |  integer  |   not null, indexed, foreign key  |
|     `price`     |   float   |   not null  |
|      `qty`      |   integer   |   not null  |
| `sale_end_date` |  date |   not null  |

* `event_id` will correspond to the event the ticket is for
* `user_id` will correspond to the user who purchased the ticket

### Categories Joins Table

| column name | data type |   details   |
|:-----------:|:---------:|:-----------:|
|   `id`  |  integer  |   not null, indexed, primary key  |
|   `event_id`  |  integer  |   not null, indexed, foreign key  |
| `category_id` |  integer  |   not null, indexed, foreign key  |

* `event_id` will point to the event that is in the category (`category_id`)

### Bookmarks Joins Table

| column name | data type |   details   |
|:-----------:|:---------:|:-----------:|
|   `id`  |  integer  |   not null, indexed, primary key  |
|   `event_id`  |  integer  |   not null, indexed, foreign key  |
| `user_id` |  integer  |   not null, indexed, foreign key  |

* `event_id` will point to the event that the user (`user_id`) has bookmarked