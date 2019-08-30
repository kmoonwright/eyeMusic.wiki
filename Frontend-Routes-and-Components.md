Our components are organized as follows:

- `Root`
    - `App`
        - `MusicPlayer`
        - `NavBar` (Library, Browse, Radio)
        - `Main`
        - `SideNavbar` (Library, Playlists)
        - `Footer`

The following routes, defined in `App`, will render components below `MusicPlayer` and `NavBar`, adjacent to `SideNavBar`, and above `Footer`.
- `/`
    - `Splash`
- `/login`
    - `SessionForm`
- `/signup`
    - `SessionForm`

### Search
- `/search`
    - `SearchBar`
- `/search/results/:searchText`
    - `ResultIndex`

### User
- `/settings/:userId`
    - `Profile`

### Browse
- `/browse/featured`
    - `BrowseIndex`
- `/browse/genres`
    - `BrowseIndex`
- `/browse/discover`
    - `BrowseIndex`

### Library (SideNav)
- `/artist/:artistId`
    - `Artist`
- `/album/:albumId`
    - `Album`
- `/song/:songId`
    - `Song`
- `/playlist/:playlistId`
    - `Playlist`
- `/playlist/:playlistId/edit`
    - `PlaylistForm`
- `/playlist/new`
    - `CreatePlaylist` Plus Icon at bottom of SideNav