## `users` 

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

## `events`

| column name | data type |   details   |
|:-----------:|:---------:|:-----------:|
|    `id`    |   integer  |   not null, unique, indexed, primary key  |
|    `title`    |   string  |   not null  |
| `description` |    text   |   not null  |
|     `date`    |    date   |   not null  |
|     `time`    |    time   |   not null  |
|     `end_date`    |    date   |   -  |
|     `end_time`    |    time   |   -  |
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
|   `tix_title`  |   float  |   not null  |
| `tix_desc` |  text |     |
|   `tix_qty`  |   integer  |   not null  |
|   `tix_price`  |   float  |   not null  |
| `sale_start_date` |  date |     |
| `sale_start_time` |  time |     |
| `sale_end_date` |  date |     |
| `sale_end_time` |  time |     |
| `tix_qty_per_min` |  integer |     |
| `tix_qty_per_max` |  integer |     |

* `organizer_id` will correspond to the user(`user_id`) that created the event

## `categories`

| column name | data type |   details   |
|:-----------:|:---------:|:-----------:|
|    `id`    |   integer  |   not null, unique, indexed, primary key  |
|    `title`    |   string  |   not null, unique, indexed  |
| `description` |    text   |   not null  |

## Joins Tables

## `tickets`

|  column name  | data type |   details   |
|:-------------:|:---------:|:-----------:|
|    `id`   |  integer  |   not null, unique, indexed, primary key  |
|    `event_id`   |  integer  |   not null, indexed, foreign key  |
|    `user_id`   |  integer  |   not null, indexed, foreign key  |
|      `qty`      |   integer   |   not null  |

* `event_id` will correspond to the event the ticket is for
* `user_id` will correspond to the user who purchased the ticket

## `event_categories`

| column name | data type |   details   |
|:-----------:|:---------:|:-----------:|
|   `id`  |  integer  |   not null, indexed, primary key  |
|   `event_id`  |  integer  |   not null, indexed, foreign key  |
| `category_id` |  integer  |   not null, indexed, foreign key  |

* `event_id` will point to the event that is in the category (`category_id`)

## `bookmarks`

| column name | data type |   details   |
|:-----------:|:---------:|:-----------:|
|   `id`  |  integer  |   not null, indexed, primary key  |
|   `event_id`  |  integer  |   not null, indexed, foreign key  |
| `user_id` |  integer  |   not null, indexed, foreign key  |

* `event_id` will point to the event that the user (`user_id`) has bookmarked