# PlayerState
A data class to hold any information about the player

# Summary
| Public variables |  |
| -------------- | --------------- |
| Boolean |  playButtonEnabled: Indicates if the player is in a valid state and is ready to play. |
| [PlayButtonIcon](PlayButtonIcon) |playButtonIcon: Indicates player play/pause state. |
| Double |songLengthSeconds: The length of the current song length. |
| Double |playPositionSeconds: The current playback possition in seconds in the source |
| Boolean | buffering: indicates if the player is buffering audio data before playback. |
| Double | latency: The current precieved network latency. |
|| streamBuffering: Indicates if the given online source is buffering data. |
