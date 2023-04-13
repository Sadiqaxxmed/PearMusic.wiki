```js
store = {
  session: {},
  songs: {
    allSongs: {
      [songId]: {
        songData,
      },
    },
    singleSong: {
      songData,
      User: {
        userData
      }
    },
  },
  playlists: {
    allPlaylists: {
      [playlistId]: {
        playlistData,
    },
    singlePlaylist: {
      playlistData,
    }
  },
  albums: {
    allAlbums: {
      [albumId]: {
        albumData,
      },
    },
    singleAlbum: {
      albumData,
      songs: [albumsSongs]
    }
  },
  comments: {
    playlistComments: {
          [commentId]: {
            commentData  
  }
 }
};
```