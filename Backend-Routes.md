# Backend Routes

## Session Routes:

* GET    /session: Retrieve session data.
* POST   /session: Create a new session.
* PUT    /session: Update session data.
* DELETE /session: Delete session data.

## Songs Routes:

* GET    /songs/allSongs: Retrieve all songs data.
* GET    /songs/allSongs/:userId: Retrieve current user songs by userId.
* GET    /songs/playlistSongs/:playlistId: Retrieve songs in a single playlist by playlistId.
* POST   /songs/singleSong: Create a new single song.
* PUT    /songs/update/songId: Update single song by songId.
* DELETE /songs/delete/songId: Delete single song by songId.

## Playlists Routes:

* GET    /playlists/allPlaylists: Retrieve all playlists.
* GET    /playlists/allPlaylists/:userId: Retrieve user playlists by playlistId.
* GET    /playlists/singlePlaylist/:playlistId: Retrieve single playlist by playlistId.
* POST   /playlists/createPlaylist/:songId: Create a new playlist by songId.
* POST   /playlists/:playlistId/songs/:songId: Adds a song to a playlist by playlistId & songId.
* PUT    /playlists/update/:playlistId: Update specific playlist by playlistId.
* DELETE /playlists/singlePlaylist/:playlistId/delete: Delete specific playlist by playlistId.
* DELETE /playlists/:playlistId/songs/:songId: Removes a song from a playlist by playlistId & songId.

## Comments Routes: 

* GET    /playlists/singlePlaylist/:playlistId/comments: Retrieve comments for a playlist by playlistId.
* POST   /playlists/singlePlaylist/:playlistId/newComment/:userId: Add a comment to a single playlist by playlistId & userId.
* DELETE /playlists/singlePlaylist/deleteComment/:commentId: Remove a comment from a playlist by commentId.

## Likes Routes:

* GET  /songs/likedSongs/:userId: Retrieve likes for current user.
* POST /songs/likedSongs/:songId: Add likes for current user.
* PUT  /songs/likedSongs/:songId/:userId: Remove a user like from a single song by songId and userId.

