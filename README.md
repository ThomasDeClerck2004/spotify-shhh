# Shushify (windows only)
### You can run this script in the background while using Spotify to automatically mute ads.

## Installation
Download the latest .zip from the Releases on Github.

Extract the zip anywhere on your computer.

## Spotify Developer account + updating the .env
1. Create a Spotify Developer account on this url https://developer.spotify.com/dashboard and set up an application to get your `CLIENT_ID` and `CLIENT_SECRET`, use http://127.0.0.1:8000/callback for your "Redirect URIs" during setup.
2. Update the already existing .env-example file in the project directory with your `CLIENT_ID` and `CLIENT_SECRET` and rename it to `.env` it should look like this:
```
CLIENT_ID=your_spotify_client_id
CLIENT_SECRET=your_spotify_client_secret
SPOTIPY_REDIRECT_URI=http://127.0.0.1:8000/callback
```
Note: Replace `your_spotify_client_id` and `your_spotify_client_secret` with the values from your Spotify Developer application.

## Finally
Right-click the .bat file, select "Create shortcut," move the shortcut to your desktop, then optionally right-click the shortcut, choose "Properties," click "Change Icon," select an icon, and apply the changes.
