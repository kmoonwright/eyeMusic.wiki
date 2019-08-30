Our components are organized as follows:

- `Root`
    - `App`
        - `NavBar`
        - `Main`
        - `Footer`

The following routes, defined in App, will render components between NavBar and Footer.
- `/`
    - `Splash`
- `/login`
    - `SessionForm`
- `/library`
    - `PlaylistIndex`
        - `PlaylistSong`
- `/users/:userId`
    - `Playlists`
    - `Profile`
- `/playlist/new`
    - `PlaylistForm`
- `/playlist/:playlistId`
    - `PlaylistShow`
- `/playlist/:playlistId/edit`
    - `PlaylistForm`