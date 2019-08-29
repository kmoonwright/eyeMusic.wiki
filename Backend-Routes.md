## HTML
- GET / StaticPagesController#root

## API Endpoints
**`users`**
- `GET /api/users` - return user information and playlists
- `POST /api/users` - sign up

**`session`**
- `POST /api/session` - login
- `DELETE /api/session` - logout

**`playlists`**
- `GET /api/playlists` - returns all playlists
- `GET /api/playlists/:id` - returns a single playlist
- `POST /api/playlists` - creates a new playlist
- `PATCH /api/playlists` - edit a playlist
- `DELETE /api/playlists/:id` - destroys a playlist
- `POST /api/playlists/:id/songs/:id` - add a song to playlist
- `DELETE /api/playlists/:id/songs/:id` - remove a song from playlist

**`playlist_songs`**
- `POST /api/playlist_songs` - add a song to a playlist
- `DELETE /api/playlist_songs/:id` - remove a song from a playlist

**`songs`**
- `GET /api/songs` - returns all song
- `GET /api/songs/:id` - returns a single song

**`artists`**
- `GET /api/artists` - returns all artists
- `GET /api/artists/:id` - returns a single artist

**`albums`**
- `GET /api/albums/:id` - returns a single album

**`genres`**
- `GET /api/genres` - returns all genres