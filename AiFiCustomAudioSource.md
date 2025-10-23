# AiFiCustomAudioSource
A protocol representing a custom audio source for AiFi that will allow you to handle the retrieving of audio packages independently, if the system implementing the framework cannot conform with any sources handled by the framework.

Conforming types provide audio format information and PCM audio data.

# Summary
## Variables
| Public Variables | |
| -------------- | --------------- |
| AVAudioFormat | [var format: AVAudioFormat { get }](#format)<br> The audio format of the custom source.|
| Double | [var songLengthInSeconds: Double { get }](#songLengthInSeconds)<br> The total length of the audio source in seconds.|

## Methods
| Public methods | |
| -------------- | --------------- |
| AVAudioPCMBuffer? | [readPCMPacket(numberOfFrames: Int) -> AVAudioPCMBuffer?](#readPCMPacket)<br> Reads a packet of PCM audio data.|
| Void | ````[readPCMPacket(numberOfFrames: Int) -> AVAudioPCMBuffer?](#readPCMPacket)<br> Reads a packet of PCM audio data.|
| Void | [`seekTo(frame: Int)`](#seekTo)<br> Seeks to a specific frame in the audio source.|
| Bool | ````[isAllDataRead() -> Bool](#isAllDataRead)<br> Indicates whether all audio data has been read.|
| Void | [`close()`](#close)<br> Closes the audio source and cleans up any resources.|

# Public variables
### format
The audio format of the custom source.
```swift
var format: AVAudioFormat { get }
```

### songLengthInSeconds
The total length of the audio source in seconds.
```swift
var songLengthInSeconds: Double { get }
```

# Public methods
### readPCMPacket
Reads a packet of PCM audio data.
```swift
func readPCMPacket(numberOfFrames: Int) -> AVAudioPCMBuffer?
```
| Parameter | |
| -------------- | --------------- |
| Int | numberOfFrames: The number of frames to read.|

| Returns | |
| -------------- | --------------- |
| AVAudioPCMBuffer? | An optional PCM buffer containing the audio data.|


### seekTo
Seeks to a specific frame in the audio source.
```swift
func seekTo(frame: Int)
```
| Parameter | |
| -------------- | --------------- |
| Int | frame: The frame number to seek to. |

### isAllDataRead
Indicates whether all audio data has been read.
```swift
func isAllDataRead() -> Bool
```
| Returns | |
| -------------- | --------------- |
| Bool | True if all data is read; otherwise, false. |

### close
Closes the audio source and cleans up any resources.
```swift
func close()
```
