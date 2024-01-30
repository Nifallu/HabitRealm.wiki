# **Database Schema**

![Untitled (2)](https://github.com/Nifallu/HabitRealm/assets/138709205/851c0456-3a1e-4234-bdc2-b182c36dc613)


## Users

* GET /api/users/

    * Returns the information for all users.

* GET /api/users/:id

    * Returns the information for one user.


## Sessions

* GET /api/auth/

    * Returns the information for the logged-in user.

* POST /api/auth/signup

    * Signs a new user up.

* POST /api/auth/login

    * Logs in a user.

* DELETE /api/auth/

    * Logs out a user.


## Habit Tracking

* POST /api/habits

    * Creates a new habit for the logged-in user.

* GET /api/habits

    * Retrieves a list of habits for the logged-in user.

* PUT /api/habits/:habit_id

    * Updates an existing habit for the logged-in user.

* DELETE /api/habits/:habit_id

    * Deletes an existing habit for the logged-in user.


## Quests

* POST /api/quests

    * Creates a new quest for the logged-in user.

* GET /api/quests

    * Retrieves a list of quests for the logged-in user.

* PUT /api/quests/:quest_id

    * Updates an existing quest for the logged-in user.

* DELETE /api/quests/:quest_id

    * Deletes an existing quest for the logged-in user.

## To-Do List

* POST /api/tasks

    * Creates a new task for the logged-in user.

* GET /api/tasks

    * Retrieves a list of tasks for the logged-in user.

* PUT /api/tasks/:task_id

    * Updates an existing task for the logged-in user.

* DELETE /api/tasks/:task_id

    * Deletes an existing task for the logged-in user.


## Parties/Groups

* POST /api/parties

    * Creates a new party/group for the logged-in user.

* GET /api/parties

    * Retrieves a list of parties/groups for the logged-in user.

* PUT /api/parties/:party_id

    * Updates an existing party/group for the logged-in user.

* DELETE /api/parties/:party_id

    * Deletes an existing party/group for the logged-in user.


## Statistical Analytics

* GET /api/analytics

    * Retrieves statistical analytics for the logged-in user.


## Increment Buttons

* POST /api/habits/:habit_id/increment

    * Increments the completion count of a habit for the logged-in user.

* POST /api/habits/:habit_id/decrement

    * Decrements the completion count of a habit for the logged-in user.




## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, unique          |
| email           | string    | not null, unique          |
| hashed_password | varchar   | not null                  |
| party_id        | integer   |                           |

* `party_id` references `parties.id` on parties table


## `habits`

| column name     | data type   | details                  |
|-----------------|-------------|--------------------------|
| habit_id         | integer    | not null, primary key    |
| user_id          | integer    | not null, foreign key    |
| name             | string     | not null                 |
| description      | textarea   | not null                 |
| frequency        | float      | not null                 |
| complete         | boolean    | not null                 |
| quest_id         | integer    |                          |
| created_at       | datetime   | not null                 |
| updated_at       | datetime   |                          |

* `user_id` references `users.id` on `users` table
* `quest_id` references `quests.id` on `quests` table


## `quests`

| column name     | data type   | details                  |
|-----------------|-------------|--------------------------|
| quest_id        | integer    | not null, primary key     |
| name            | string     | not null                  |
| description     | textarea   | not null                  |
| created_at      | datetime   | not null                  |
| updated_at      | datetime   |                           |


## `users_quests`

| column name     | data type   | details                  |
|-----------------|-------------|--------------------------|
| id              | integer     | not null, primary key    |
| user_id         | integer     | not null, foreign key    |
| quest_id        | integer     | not null, foreign key    |

* `user_id` references `users.id` on `users` table
* `quest_id` references `quests.id` on `quests` table


## `to_dos`

| column name     | data type   | details                  |
|-----------------|-------------|--------------------------|
| task_id         | integer    | not null, primary key     |
| user_id         | integer    | not null, foreign key     |
| title           | string     | not null                  |
| description     | textarea   | not null                  |
| due_date        | datetime   | not null                  |
| priority        | integer    | not null                  |
| created_at      | datetime   | not null                  |
| updated_at      | datetime   |                           |

* `user_id` references `users.id` on `users` table

# `parties`

| column name     | data type   | details                  |
|-----------------|-------------|--------------------------|
| party_id        | integer    | not null, primary key     |
| creator_id      | integer    | not null, foreign key     |
| name            | string     | not null                  |
| description     | textarea   | not null                  |
| created_at      | datetime   | not null                  |
| updated_at      | datetime   |                           |

* `creator_id` references `users.id` on `users` table

## `stats`

| column name      | data type  | details                     |
|------------------|------------|-----------------------------|
| stat_id          | integer    | not null, primary key       |
| user_id          | integer    | not null                    |
| completion_rate  | float      | not null                    |
| date             |            | not null                    |
