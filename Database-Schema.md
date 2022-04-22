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

* indexed on `name` when querying for users to add to group
* indexed on `email` when logging in
* indexed on `session_token`

# `friends`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null, indexed     |
| `friend_id`  | integer   | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

* joins table between users when creating a friend relationship
* each `user_id` and `friend_id` pair will be constrained to being unique
* When looking for friends of a given user, the database will search based upon the id of the user matching either `user_id` or `friend_id`
  * Upon finding the id that matches the given user's, to list all of the friends, a list of the other users in the friends relationship will be returned

# `expenses`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `owner_id`     | integer   | not null, indexed     |
| `amount`       | float     | not null              |
| `description`  | text      | not null              |
| `split_option` | string    | not null              |
| `created_at`   | datetime  | not null              |
| `updated_at`   | datetime  | not null              |

* `owner_id` is a foreign key linking to a user, the person whom everyone owes money
* `split_option` is based upon a list of options that determine how the money is split and its default is "equally"

# `users_in_expenses`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null, indexed     |
| `expense_id` | integer   | not null, indexed     |
| `balance`    | float     | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

* joins table between the users that owe money and the expense to which the users are paying to
* `user_id` is a foreign key to the users that owe money
* `expense_id` is a foreign key to the expense that the users are paying towards
* `balance` will update as the user associated with the `user_id` pays towards the expense

# `groups`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `name`       | string    | not null              |
| `type`       | string    | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

* `name` would be indexed only if this was the Pro version, since searching for group is only available in the Pro version
* `type` refers to what the group is for and defaults to "Home"

# `group_members`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null, indexed     |
| `group_id`   | integer   | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

* joins table that connects users to all of the groups that they are associated with
* `user_id` is the foreign key to a user that is a part of a group
* `group_id` is a foreign key to a group that was created 

