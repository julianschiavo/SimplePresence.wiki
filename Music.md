[![Example](https://github.com/justdotJS/EasyRPC/blob/master/example-music.png)]()

SimplePresence now has integrations with many music apps! Find each of their features/limitations, as well as a general setup guide, below!
Please note Apple Music only supports macOS, Spotify supports any platform's desktop app.

# Setup

1. Follow everything on the [Setup](setup) page
2. Make sure iTunes or Spotify is running, with a song playing
3. Run `npm run apple` or `npm run spotify` based on what service you want to use
4. Skip to the next song to initialise EasyRPC

# Feature/Limitation List
## Apple Music
### Supports
- Song name and artist name
- Album art in local app
- Timestamps (time left in song)
- Paused songs
- Loved songs
<br><br><br>
## Spotify
### Supports
- Song name and artist name
- Timestamps (time left in song)
- Paused songs

### Does Not Support
- Album art in local app
- Loved songs (doesn't exist in Spotify)
<br><br><br>
## lastFM (*Coming Soon*)
### Supports
- Song name and artist name

### Does Not Support
- Album art in local app
- Timestamps (time left in song)
- Loved songs
- Paused songs
<br><br><br>
## Google Play Music (*Coming Soon*)
### Supports
- Song name and artist name
- Album art in local app
- Timestamps (time left in song)
- Paused songs
- Loved songs