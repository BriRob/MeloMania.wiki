## Users
|column name | data type | details  |
|------------|-----------|----------|
|id       | integer   | not null, primary key|
|username | string(20) | unique, not null|
|email|string|not null, unique, indexed|
|hashedPassword|string(30)|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* Index on email, unique: true

## Songs
|column name | data type | details  |
|------------|-----------|----------|
|id       | integer   | not null, primary key|
|userId | integer | not null, foreign key|
|url | string | not null|
|title|string(100)|not null|
|description | text | |
|votes| integer | not null, defaultValue = 0|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* `userId` references `Users` table

## Playlists
|column name | data type | details  |
|------------|-----------|----------|
|id       | integer   | not null, primary key|
|userId | integer | not null, foreign key|
|title|string(100)|not null, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* `userId` references `Users` table

## SongsPlaylists
|column name | data type | details  |
|------------|-----------|----------|
|id       | integer   | not null, primary key|
|songId | integer | not null, foreign key|
|playlistId|integer|not null, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* `songId` references `Songs` table
* `playlistId` references `Playlists` table


## Votes
|column name | data type | details  |
|------------|-----------|----------|
|id       | integer   | not null, primary key|
|userId | integer | not null, foreign key|
|songId | integer | not null, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* `userId` references `Users` table
* `songId` references `Songs` table


## Comments
|column name | data type | details  |
|------------|-----------|----------|
|id       | integer   | not null, primary key|
|userId | integer | not null, foreign key|
|songId | integer | not null, foreign key|
|comment | text | not null, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* `userId` references `Users` table
* `songId` references `Songs` table


***

## Relationships
* Users/Songs: One user has many songs
* Users/Playlists: One user has many playlists
* Users/Comments: One user has many comments
* Users/Votes: One user has many votes
* Songs/Comments: One song has many comments
* Songs/Votes: One song has many votes
* Songs/Playlists: one song belongs to many playlists, one playlist belongs to many songs