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
      songs: [playlistSongs],
      comments: [commentsList],
      likes: [likesList]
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
};
```