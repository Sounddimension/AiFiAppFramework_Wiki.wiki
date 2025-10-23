# PlayerState
A structure that represents the current state of an audio player.

# Summary
| Public variables   | |
|--------------- | --------------- |
| Bool   | playButtonEnabled: Indicates whether the play button is enabled or disabled.|
| [PlayButtonIcon](PlayButtonIcon.md)   | playButtonIcon: The icon to be displayed on the play button.|
| Double   | songLengthSeconds: The total length of the song in seconds (used as the max value for a progress bar).|
| Double   | playPositionSeconds: The current playback position in seconds (used to update the progress bar).|
| Bool | buffering: Indicates whether the audio is buffering before playback.|
| Bool |  streamBuffering: Indicates whether the stream is buffering, e.g., waiting for data.|
