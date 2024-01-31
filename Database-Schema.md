# **Database Schema**

![Untitled (6)](https://github.com/Nifallu/HabitRealm/assets/138709205/64975f55-bd5a-4584-927c-8c77d9c75554)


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


## Rewards

* POST /api/rewards

    * Creates a new reward for the logged-in user (redeems a reward).

* GET /api/rewards

    * Retrieves a list of available rewards in the Rewards Shop.

* GET /api/user/rewards

    * Retrieves a list of rewards acquired by the logged-in user.

* PUT /api/user/rewards/:reward_id

    * Updates an existing acquired reward for the logged-in user.

* DELETE /api/user/rewards/:reward_id

    * Removes an acquired reward from the user's inventory.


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

## Avatar

* POST /api/avatar

    * Creates a new personalized avatar for the logged-in user.

* GET /api/avatar

    * Retrieves the current avatar configuration for the logged-in user.

* GET /api/avatar/elements

    * Retrieves a list of available pre-defined avatar elements.

* POST /api/avatar/purchase/:element_id

    * Purchases a special avatar element as a reward for the logged-in user.

* PUT /api/avatar

   * Updates the current avatar configuration for the logged-in user.

* GET /api/party/members

   * Retrieves a list of party members with their avatars.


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

| column name      | data type  | details                  |
|------------------|------------|--------------------------|
| id               | integer    | not null, primary key    |
| user_id          | integer    | not null, foreign key    |
| name             | string     | not null                 |
| description      | textarea   | not null                 |
| frequency        | float      | not null                 |
| count            | integer    | not null                 |
| quest_id         | integer    |                          |
| created_at       | datetime   | not null                 |
| updated_at       | datetime   |                          |

* `user_id` references `users.id` on `users` table
* `quest_id` references `quests.id` on `quests` table


## `quests`

| column name     | data type  | details                   |
|-----------------|------------|---------------------------|
| id              | integer    | not null, primary key     |
| name            | string     | not null                  |
| description     | textarea   | not null                  |
| progress        | integer    |                           |
| reward_points   | integer    |                           | 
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


## `rewards`
| column name     | data type   | details                  |
|-----------------|-------------|--------------------------|
| id              | integer     | not null, primary key    |
| name            | string      | not null                 |
| description     | textarea    | not null                 |
| cost            | integer     | not null                 |
| image_url       | URL         |                          |


## `users_rewards`
| column name     | data type   | details                  |
|-----------------|-------------|--------------------------|
| id              | integer     | not null, primary key    |
| user_id         | integer     | not null, foreign key    |
| reward_id       | integer     | not null, foreign key    |

* `user_id` references `users.id` on `users` table
* `reward_id` references `reward.id on `rewards` table


# `parties`

| column name     | data type  | details                   |
|-----------------|------------|---------------------------|
| id              | integer    | not null, primary key     |
| creator_id      | integer    | not null, foreign key     |
| name            | string     | not null                  |
| description     | textarea   | not null                  |
| created_at      | datetime   | not null                  |
| updated_at      | datetime   |                           |

* `creator_id` references `users.id` on `users` table

## `stats`

| column name      | data type  | details                     |
|------------------|------------|-----------------------------|
| id               | integer    | not null, primary key       |
| user_id          | integer    | not null                    |
| completion_rate  | float      | not null                    |
| date             |            | not null                    |

## `avatars` incomplete

| column name      | data type  | details                     |
|------------------|------------|-----------------------------|
| id               | integer    | not null, primary key       |
| user_id          | integer    | not null                    |
| accessories_id   | integer    | not null                    |

* `user_id` references `users.id` on `users` table


## `avatar_rewards` incomplete

| column name      | data type  | details                     |
|------------------|------------|-----------------------------|
| id               | integer    | not null, primary key       |
| avatar_id        | integer    | not null                    |
| reward_id        | integer    | not null                    |

* `avatar_id` references `avatar.id on `avatars` table
* `reward_id` references `reward.id on `rewards` table
