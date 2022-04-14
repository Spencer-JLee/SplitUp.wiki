# `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, unique, indexed |
| `email`           | string    | not null, unique, indexed |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, unique, indexed |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

# `friends`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null              |
| `friend_id`  | integer   | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

# `expenses`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `owner_id`     | integer   | not null, indexed     |
| `amount`       | integer   | not null              |
| `description`  | string    | not null              |
| `split_option` | string    | not null              |
| `created_at`   | datetime  | not null              |
| `updated_at`   | datetime  | not null              |

# `users_in_expenses`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null              |
| `expense_id` | integer   | not null              |
| `balance`    | string    | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

# `groups`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `name`       | string    | not null              |
| `type`       | string    | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

# `group_members`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | string    | not null              |
| `group_id`   | string    | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

