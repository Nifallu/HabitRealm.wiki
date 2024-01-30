# **Database Schema**

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, unique          |
| email           | string    | not null, unique          |
| hashed_password | varchar   | not null                  |


## 'Habits'

| column name     | data type   | details                  |
|-----------------|-------------|--------------------------|
| habit_id         | integer    | not null, primary key    |
| user_id          | integer    | not null, foreign key    |
| name             | string     | not null                 |
| description      | textarea   | not null                 |
| frequency        | float      | not null                 |
| created_at       | datetime   | not null                 |
| updated_at       | datetime   |                          |

* `user_id` references `users.id` on `users` table


## 'Quests'

| column name     | data type   | details                  |
|-----------------|-------------|--------------------------|
| quest_id        | integer    | not null, primary key     |
| user_id         | integer    | not null, foreign key     |
| name            | string     | not null                  |
| description     | textarea   | not null                  |
| created_at      | datetime   | not null                  |
| updated_at      | datetime   |                           |

* `user_id` references `users.id` on `users` table


## 'To_Do'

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

# 'Parties'

| column name     | data type   | details                  |
|-----------------|-------------|--------------------------|
| party_id        | integer    | not null, primary key     |
| creator_id      | integer    | not null, foreign key     |
| name            | string     | not null                  |
| description     | textarea   | not null                  |
| created_at      | datetime   | not null                  |
| updated_at      | datetime   |                           |

* `creator_id` references `users.id` on `users` table


## 'Party_Members'

| column name   | data type   | details                   |
|---------------|-------------|---------------------------|
| user_id       | integer     | foreign key               |
| party_id      | integer     | foreign key               |

* `user_id` references `users.id` on `users` table
* 'party_it references  'party.id on 'parties' table

## 'Stats' 

| column name      | data type  | details                     |
|------------------|------------|-----------------------------|
| stat_id          | integer    | not null, primary key       |
| user_id          | integer    | not null                    |
| completion_rate  | float      | not null                    |
| date             |            | not null                    |
