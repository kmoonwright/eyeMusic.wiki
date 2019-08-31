```js
{
  entities: {
    users: {
      3: {
        id: 3,
        username: 'Kyle',
        email: 'email@email.com',
        password_digest: 'password',
        session_token: 'tokentoken',
        }
    },
    playlists: {
      1: {
        id: 1,
        title: 'Funkicide',
        author_id: 3,
        },
      2: {
        id: 2,
        title: 'Funk You',
        author_id: 3,
        }
    },
    albums: {
      1: {
        id: 1,
        title: 'Too Hot',
        artist_id: 3,
        },
      2: {
        id: 2,
        title: 'Traveling Without Moving',
        artist_id: 3,
        }
    },
    artists: {
      1: {
        id: 9,
        name: 'Jamiroquai',
        },
      2: {
        id: 5,
        name: 'Carl Carlton',
        }
    },
    songs: {
      4: {
        id: 1,
        title: "She's a Bad Mama Jama",
        artist: 'Carl Carlton',
        album: 'Too Hot'
        }
      8: {
        id: 8,
        title: 'Virtual Insanity',
        artist: 'Jamiroquai',
        album: 'Traveling Without Moving'
        }
      12: {
        id: 12,
        title: 'You Sexy Thing',
        artist: 'Hot Chocolate',
        album: 'Hot Chocolate'
        }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { 
    currentUserId: 808 
  }
}

```