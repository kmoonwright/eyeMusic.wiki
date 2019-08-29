## `users`

| column name     | data type | details
|-----------------|-----------|-----------------------|
| `id `            | integer   | not null, primary key
| `username  `     | string    | not null, indexed, unique
| `email  `        | string    | not null, indexed, unique
| `password_digest`| string    | not null
| `session_token`  | string    | not null, indexed, unique
| `created_at`     | datetime  | not null
| `updated_at`     | datetime  | not null

- index on ​username, unique: true
- index on email, unique: true
- index on session_token, unique: true


## `songs`

 column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`title  `      | string    | not null, indexed, unique
`length` | integer    | not null
`genre` | string    | not null
`artist_id  `      | integer    | not null, indexed, unique
`album_id  `      | string    | not null, indexed, unique
`created_at`   | datetime    | not null
`updated_at`   | datetime    | not null

- index on artist_id, unique: true
- artist_id references artists
- index on album_id, unique: true
- album_id references albums

## `artists`

 column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name  `      | string    | not null, indexed, unique
`hometown` | string    | not null
`years_active` | string    | not null
`created_at`   | datetime    | not null
`updated_at`   | datetime    | not null


## `albums`

 column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name  `      | string    | not null, indexed, unique
`artist_id  `      | integer    | not null, indexed, unique
`created_at`   | datetime    | not null
`updated_at`   | datetime    | not null

- index on artist_id, unique: true
- artist_id references artists

## `playlists`

 column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`title  `      | string    | not null, indexed, unique
`author_id` | integer    | not null
`created_at`   | datetime    | not null
`updated_at`   | datetime    | not null

- author_id references users
- index on playlist_id




## `playlist_songs`

 column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`song_id  `      | integer    | not null, indexed, unique
`playlist_id  `      | integer    | not null, indexed, unique
`created_at`   | datetime    | not null
`updated_at`   | datetime    | not null

- song_id references songs
- index on song_id
- playlist_id references playlist
- index on playlist_id
