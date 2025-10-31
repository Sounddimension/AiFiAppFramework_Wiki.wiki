# AiFiCustomAudioSource

# Summary
## Public variables
| Public variables | |
| -------------- | --------------- |
| [AiFiFormat](AiFiFormat) | format: The format assosiated with this source |
| Double | songLengthInSeconds: The current playback position of the source |

## Public functions
| Public functions | |
| -------------- | --------------- |
| ByteArray? | ``readPCMPacket(frames: Int)``<br/> This is the main function that will be called when AiFiStreaming framework needs more samples. |
| Unit | ``seekTo(frames: Int)`` <br/> This gets called when AiFiStreaming framework wants to seek inside the source. |
| Unit | ``close()`` <br/> This gets called when AiFiStreaming framework is done with this source and wants to release it. |
| Boolean | ``isAllDataRead()`` <br/> A Check to see if there is any more data inside the source |

# Public variables
### format
The format assosiated with this source
```Kotlin
var format: AiFiFormat
```

### songLengthInSeconds
The current playback position of the source 
```Kotlin
var songLengthInSeconds: Double
```

# Public functions
### readPCMPacket
This is the main function that will be called when AiFiStreaming framework needs more samples.
```Kotlin
fun readPCMPacket(frames: Int): ByteArray?
```

| Parameters | |
| -------------- | --------------- |
| Int | frames: The max amount of frames AiFiStreaming framework is requesting to read |

| Returns | |
| -------------- | --------------- |
| ByteArray? | The requested samples |


### seekTo
This gets called when AiFiStreaming framework wants to seek inside the source.
```Kotlin
fun seekTo(frames: Int)
```

| Parameters | |
| -------------- | --------------- |
| Int | frames: The new requested playbackposition in frames.  |

### close
This gets called when AiFiStreaming framework is done with this source and wants to release it.
```Kotlin
fun close()
```

### isAllDataRead
A Check to see if there is any more data inside the source
```Kotlin
fun isAllDataRead(): Boolean
```

| Returns | |
| -------------- | --------------- |
| Boolean | Indicates if all data has been read in current source. |

