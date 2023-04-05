#  Session Routes:

* GET /session: Retrieve session data
* POST /session: Create a new session
* PUT /session: Update session data
* DELETE /session: Delete session data

# Songs Routes:

* GET /songs/allSongs: Retrieve all songs data
* GET /songs/singleSong: Retrieve single song data
* POST /songs/singleSong: Create a new single song
* PUT /songs/singleSong: Update single song data
* DELETE /songs/singleSong: Delete single song data

# Playlists Routes:

* GET /playlists/allPlaylists: Retrieve all playlists data
* PUT /playlists/allPlaylists/:playlistId: Update specific playlist data by playlistId
* DELETE /playlists/allPlaylists/:playlistId: Delete specific playlist data by playlistId

* GET /playlists/singlePlaylist: Retrieve single playlist data
* POST /playlists/singlePlaylist: Create a new single playlist
* PUT /playlists/singlePlaylist: Update single playlist data
* DELETE /playlists/singlePlaylist: Delete single playlist data
* GET /playlists/singlePlaylist/:playlistId/songs: Retrieve songs in a single playlist by playlistId
* POST /playlists/singlePlaylist/:playlistId/songs: Add a song to a single playlist by playlistId
* DELETE /playlists/singlePlaylist/:playlistId/songs/:songId: Remove a song from a single playlist by playlistId and songId

# Comments Routes: 

* GET /playlists/singlePlaylist/:playlistId/comments: Retrieve comments for a single playlist by playlistId
* POST /playlists/singlePlaylist/:playlistId/comments: Add a comment to a single playlist by playlistId
* DELETE /playlists/singlePlaylist/:playlistId/comments/:commentId: Remove a comment from a single playlist by playlistId and commentId


# Likes Routes:

* GET /songs/singleSong/:singleSongId/likes: Retrieve likes for a single song by singleSongId
* POST /songs/singleSong/:singleSongId/likes: Add a like to a single song by singleSongId
* DELETE /songs/singleSong/:singleSongId/likes: Remove a like from a single song by singleSongId and likeId

* GET /playlists/singlePlaylist/:playlistId/likes: Retrieve likes for a single playlist by playlistId
* POST /playlists/singlePlaylist/:playlistId/likes: Add a like to a single playlist by playlistId
* DELETE /playlists/singlePlaylist/:playlistId/likes/:likeId: Remove a like from a single playlist by playlistId and likeId
