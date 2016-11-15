1. Upon signup:

https://api.spotify.com/v1/me?OATHTOKEN

	"display_name": "Greg Katchmar"
	"id": "1164499821"      [USERID]  (can be used in place of 'me' below)
	"href": "https://api.spotify.com/v1/users/1164499821"
	NO EMAIL; REMOVE FROM SCHEMA?

2. Then https://api.spotify.com/v1/me/playlists?OATHTOKEN

	"total": 2   [number of "Items" below to iterate through, are output in reverse order of creation]
	
		items."name": "Test Playlist"
		items."public": true    [CHECK THIS FOR EXCLUSION?]
		items.tracks."href": "https://api.spotify.com/v1/users/1164499821/playlists/5PrOrdupSgp9KN2FtaljtU/tracks" [each one of these is called below]

3.  https://api.spotify.com/v1/users/1164499821/playlists/5PrOrdupSgp9KN2FtaljtU/tracks?OATHTOKEN

	"total": 5  [number of "Items" below to iterate through, are output in order of creation]

		items.track.artists."name": "MC5"
		items.track.album."name": "Kick Out The Jams (Live)"
		items.track."name": "Kick Out the Jams"