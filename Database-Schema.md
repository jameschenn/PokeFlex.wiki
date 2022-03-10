![horrorhub2](https://user-images.githubusercontent.com/94093737/157567529-080f3258-e858-4bdc-baf2-26a6408e8db1.png)





## `users`
| column name | column type | constraints|
|-------------|-------------|------------|
| id | integer | not null, primary key |
| username | varchar | not null, unique |
| password | string | not null |
| emailAddress | varchar | not null, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `movies`
| column name | column type | constraints |
|-------------|-------------|-------------|
| id | integer | not null, primary key |
| title | varchar | not null |
| image | varchar | not null |
| year | integer | not null |
| cast | varchar | not null |
| plot | text | not null |


## `reviews`
| column name | column type | constraints |
|-------------|-------------|-------------|
| id | integer | not null, primary key |
| review | text | not null |
| rating | numeric |  |
| created_at | datetime | not null |
| updated_at | datetime | not null |
| user_Id | integer | not null |
| movie_Id | integer | not null |
* `user_Id` references `users` table
* `movie_Id` references `movies` table


## `watchlists`
| column name | column type | constraints |
|-------------|-------------|-------------|
| id | integer | not null, primary key |
| watchstatus | varchar | not null |
| user_Id | integer | not null |
* `user_Id` references `users` table


## `watchlistJoinMovies`
| column name | column type | constraints |
|-------------|-------------|-------------|
| id | integer | not null, primary key |
| movie_Id | integer | not null |
| watchlist_Id | integer | not null |
* `movie_Id` references `movies` table
* `watchlist_Id` references `watchlists` table

