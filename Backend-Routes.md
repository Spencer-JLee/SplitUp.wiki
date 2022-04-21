# HTML

* `GET / StaticPageController#root`

# API Endpoints

## `users`

* `GET /api/users`: return user's information for dashboard
* `POST /api/users`: signs up a user

## `session`

* `POST /api/session`: logs in a user
* `DELETE /api/session`: logs out a user

## `expenses`

* `GET /api/expenses`: returns all expenses that the logged in user is a part of
* `GET /api/expenses/:id`: returns a specific expense
* `POST /api/expenses`: creates a new expense
* `UPDATE /api/expenses/:id`: updates an expense
* `DELETE /api/expenses/:id`: deletes an expense

## `groups`

* `GET /api/groups`: returns all groups that the logged in user is a part of
* `GET /api/groups/:id`: returns a specific group
* `POST /api/groups`: creates a new group
* `UPDATE /api/groups/:id`: updates a group
* `DELETE /api/groups/:id`: deletes a group

## `friends`

* `POST /api/friends`: add a friend to the logged in user's friend list
* `DELETE /api/friends`: deletes the friend from the logged in user's friend list
