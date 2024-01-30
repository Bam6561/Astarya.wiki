<a name="top"></a>

<p align="center"><a href="https://github.com/Bam6561/Astarya/wiki"> Home </a></p>

## Commands
| Command | Aliases | Description | Arguments | Examples |
|:--------|:--------|:------------|:----------|:---------|
| ClearQueue | clearqueue, clear | Clears the track queue. | [0]ClearQueue | clearqueue |
| Join | join, j | Joins the same voice channel as the user. | [0]Join | join |
| Leave | leave, l, disconnect, dc | Leaves the voice channel it's in. | [0]Leave | leave |
| Loop | loop, repeat | Loops the current track. | [0]Loop | loop |
| Lyrics | lyrics | Finds lyrics of a song using Genius. | [1 ++]SongName | lyrics duck song |
| NowPlaying | nowplaying, np | Shows what track is currently playing. | [0]NowPlaying | nowplaying |
| Pause | pause, stop | Pauses the audio player. Astarya's activity changes may be rate limited if done rapidly. | [0]Pause | pause |
| Play | play, p | Adds a track to the track queue. Spotify playlists are limited to the most recent 100 songs added. Spotify albums are limited to 50 songs at a time. <br>**Sources** <br>- YouTube: links/playlists <br>- Discord: media links <br>- Spotify: songs/playlists/albums <br>**File Types** <br>MP3, FLAC, WAV, Matroska/WebM, MP4/M4A, OGG streams, AAC streams | [1]URL [2 ++]YouTube Query | play https://www.youtube.com/watch?v=dQw4w9WgXcQ, play Cleverly Disguised Rickrolls |
| PlayNext | playnext, after | Sets the next track to be played in the track queue. | [1]QueueNumber | playnext 3 |
| Queue | queue, q | Provides a list of tracks queued. | [0]Queue [1]PageNumber | queue, queue 1 |
| Remove | remove, r | Removes track(s) from the track queue. | [1]QueueNumber [1 ++]QueueNumbers | remove 1, remove 2 4 5 |
| Return | return, ret | Returns a recently skipped track to the track queue. | [1]SkippedTrackNumber | return, return 1 |
| SearchTrack | searchtrack, search, st | Searches for a track to be added to the track queue. | [1 ++]YouTubeQuery -> [1]SearchResultNumber | search towa pallete |
| SetPosition | setposition, setpos | Sets the position of the currently playing track. `:` separates the time types from hours:minutes:seconds. | [1]TimeString | setposition 15-, setposition 2:30 |
| Shuffle | shuffle, mix | Shuffles the track queue. | [0]Shuffle | shuffle |
| Skip | skip, s, next | Skips the currently playing track. | [0]Skip | skip |
| Swap | swap, switch | Swaps the position of a track in queue with another. | [1]QueueNumber [2]QueueNumber | swap 2 4 |

<p align="right"><a href="#top">Back to Top</a></p>

<p align="center"><a href="https://github.com/Bam6561/Astarya/wiki"> Home </a></p>