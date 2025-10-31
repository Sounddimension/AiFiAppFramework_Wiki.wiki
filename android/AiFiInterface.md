# AiFiInterface

# Summary
| Public functions| |
| -------------- | --------------- |
| Unit |  [`configure()`](#configure)<br/> Configures and starts the framework |
| Unit |  [`setAiFiDelegate(obj: AiFiInterfaceProtocol)`](#setAiFiDelegate)<br/> The function to recieve the frameworks delegate|
| Unit |  [`release()`](#release)<br/> This function will make the framework release all resources.|
| Unit |  [`setName(name: String)`](#setName)<br/> Sets the name of user|
| String |  [`getName()`](#getName)<br/> Gets the name of user|
| [JamState](JamState) |  [`getJamState()`](#getJamState)<br/> returns the current state of the jam|
| String |  [`getJamKey()`](#getJamKey)<br/> returns the key of the current jam|
| Int |  [`numberOfMembersInJam()`](#numberOfMembersInJam)<br/> Gets the count of members in the current jam|
| Unit |  [`actAsNormalPlayer()`](#actAsNormalPlayer)<br/> Sets the player to act as a normal (non-jam) player.|
| Unit |  [`startJamWithMeAsHost()`](#startJamWithMeAsHost)<br/> Initiates a new jam with this device as a host|
| Unit |  [`joinJam(key:String)`](#joinJam)<br/> Joins the jam with the given key|
| Unit |  [`canWeRejoin()`](#canWeRejoin)<br/> checks if we can rejoin the previous jam|
| Unit |  [`rejoinJam()`](#rejoinJam)<br/> rejoins the previous jam without having to provide the key|
| Unit |  [`scanForJams()`](#scanForJams)<br/> starts scanning for jams and will delegate when jams are found|
| Unit |  [`stopScanningForJam()`](#stopScanningForJam)<br/> Stops scanning for jams|
| Unit |  [`sendMessage(dataToSend: ByteArray)`](#sendMessage)<br/> This will send a message to all members of the current jam. will send to all if host and to the host if guest|
| Boolean |  [`isAiFiActive()`](#isAiFiActive)<br/> Checks if the AiFi Demo function is active.|
| Unit |  [`toggleAiFi()`](#toggleAiFi)<br/> This will toggle the AiFi Demo function.|
| [PlayerState](PlayerState_a) |  [`getPlayerState()`](#getPlayerState)<br/> Will return the current state of the player|
| Unit |  [`setRadioStreamSource(url:Uri)`](#setRadioStreamSource)<br/> Will set the source of a continous stream often times a radio stream|
| Unit |  [`setSourceLocalFile(url: Uri)`](#setSourceLocalFile)<br/> Will set the source of a local file|
| Unit |  [`setParcelFileDescriptorSource(audioSource: ParcelFileDescriptor)`](#setParcelFileDescriptorSource)<br/> Will set the source of a parcel file descriptor|
| Unit |  [`setCustomAudioSource(audioSource: AiFiCustomAudioSource)`](#setCustomAudioSource)<br/> Will set a custom audio source. |
| Unit |  [`prepareNextSource(url: Uri)`](#prepareNextSource)<br/> This will prepare the next given local source for a smooth transition|
| Unit |  [`prepareNextSource(audioSource: ParcelFileDescriptor)`](#prepareNextSource)<br/> This will prepare the next given parcel file descriptor for a smooth transition|
| Unit |  [`playPause()`](#playPause)<br/> Will toggle the play/pause |
| Unit |  [`play()`](#play)<br/> Will play the song|
| Unit |  [`pause()`](#pause)<br/> Will pause the song|
| Unit |  [`seek(toSecond: Double)`](#seek)<br/> Will seek to a specific position in the song|
| Unit |  [`jump(seconds: Double)`](#jump)<br/> Will jump forward / backward a specific time|
| Unit |  [`triggerLatencyCheck()`](#triggerLatencyCheck)<br/> This will trigger a latency check. only if the user is a guest|
| Unit |  [`enablePermissions(permissions: List<Permissions>)`](#enablePermissions)<br/> Call this when the user has enabled a permision so the framework knows it can start without crashing|
| Unit |  [`disablePermissions(permissions: List<Permissions>)`](#disablePermissions)<br/> Call this when the user has denied us a permission so the framework can disable affected parts.|
| Unit |  [`userFeedback(eval: Int = 9, feedbackText: String = "")`](#userFeedback)<br/> If Firestore is connected this will send the feedback to our database.|


# Public functions
## Setup
### configure
Configures and starts the framework
```Kotlin
fun configure()
```

### setAiFiDelegate
The function to recieve the frameworks delegate
```Kotlin
fun setAiFiDelegate(obj: AiFiInterfaceProtocol)
```

| Parameters | |
| -------------- | --------------- |
| [AiFiInterfaceProtocol](AiFiInterfaceProtocol) | obj: The object that will recieve all the callbacks from AiFiStreaming framework |

### release
This function will make the framework release all resources.
```Kotlin
fun release()
```

### setName
Sets the name of user
```Kotlin
fun setName(name: String)
```
| Parameters | |
| -------------- | --------------- |
| String | name: The new name for the user |

### getName
Gets the name of user
```Kotlin
fun getName(): String
```
| Returns | |
| -------------- | --------------- |
| String | The current set name for this use |

## Jam portion
### getJamState
returns the current state of the jam
```Kotlin
fun getJamState(): JamState
```
| Returns | |
| -------------- | --------------- |
| [JamState](JamState) | The current JamState |

### getJamKey
returns the key of the current jam
```Kotlin
fun getJamKey():String
```

| Returns | |
| -------------- | --------------- |
| String | The key for the current jam |

### numberOfMembersInJam
Gets the count of members in the current jam
```Kotlin
fun numberOfMembersInJam():Int
```

| Returns | |
| -------------- | --------------- |
| Int | The current count of the jam (host included) |

### actAsNormalPlayer
Sets the player to act as a normal (non-jam) player.
```Kotlin
fun actAsNormalPlayer()
```

### startJamWithMeAsHost
Initiates a new jam with this device as a host
```Kotlin
fun startJamWithMeAsHost()
```

| Parameters | |
| -------------- | --------------- |
| Item1.1 | key: A three didget code in string format. |

### joinJam
Joins the jam with the given key
```Kotlin
fun joinJam(key:String)
```

| Parameters | |
| -------------- | --------------- |
| String | key: The three didget key to be able to find and join the jam. from "000" -> "999"  |

## Rejoin functionality
### canWeRejoin
checks if we can rejoin the previous jam
```Kotlin
fun canWeRejoin():Boolean
```

| Returns | |
| -------------- | --------------- |
| Boolean | Indicates if we can rejoin or previous jam |

### rejoinJam
rejoins the previous jam without having to provide the key
```Kotlin
fun rejoinJam()
```

## Quick join functionality
### scanForJams
starts scanning for jams and will delegate when jams are found
```Kotlin
fun scanForJams()
```

### stopScanningForJam
Stops scanning for jams
```Kotlin
fun stopScanningForJam()
```


## Messaging. Only host can send messages
### sendMessage
This will send a message to all members of the current jam. will send to all if host and to the host if guest
```Kotlin
fun sendMessage(dataToSend: ByteArray)
```


| Parameters | |
| -------------- | --------------- |
| ByteArray | dataToSend: The data that will be send to the whole jam |


## AIFI Intelligent Audio improvement
### isAiFiActive
Checks if the AiFi Demo function is active.

True means framework is acting as normal
```Kotlin
fun isAiFiActive():Boolean
```

### toggleAiFi
This will toggle the AiFi Demo function.

The Demo function will mute all the guests so you can hear the difference
```Kotlin
fun toggleAiFi()
```

## Player portion
### getPlayerState
Will return the current state of the player
```Kotlin
fun getPlayerState(): PlayerState
```


| Returns | |
| -------------- | --------------- |
| [PlayerState](PlayerState_a) | The current PlayerState |

### setRadioStreamSource
Will set the source of a continous stream often times a radio stream
```Kotlin
fun setRadioStreamSource(url:Uri)
```

| Parameters | |
| -------------- | --------------- |
| Uri | url: The url to the streamed radio source |

### setSourceLocalFile
Will set the source of a local file
```Kotlin
fun setSourceLocalFile(url: Uri)
```

| Parameters | |
| -------------- | --------------- |
| Uri | url: the URL to the local source |

### setParcelFileDescriptorSource
Will set the source of a parcel file descriptor

```Kotlin
fun setParcelFileDescriptorSource(audioSource: ParcelFileDescriptor)
```

| Parameters | |
| -------------- | --------------- |
| ParcelFileDescriptor | audioSource: The referens to the source object |


### setCustomAudioSource
Will set the source of a [AiFiCustomAudioSource](AiFiCustomAudioSource_a)
```Kotlin
fun setCustomAudioSource(audioSource: AiFiCustomAudioSource)
```

| Parameters | |
| -------------- | --------------- |
| [AiFiCustomAudioSource](AiFiCustomAudioSource_a) | audioSource: A referens to the custom audio source |

### prepareNextSource
This will prepare the next given local source for a smooth transition
```Kotlin
fun prepareNextSource(url: Uri)
```

| Parameters | |
| -------------- | --------------- |
| Uri | url: The URL to the next source |

### prepareNextSource
This will prepare the next given parcel file descriptor for a smooth transition
```Kotlin
fun prepareNextSource(audioSource: ParcelFileDescriptor)
```

| Parameters | |
| -------------- | --------------- |
| ParcelFileDescriptor | audioSource: A referens to the next source |

### playPause
Will toggle the play/pause button
```Kotlin
fun playPause()
```

### play
Will play the song
```Kotlin
fun play()
```

### pause
Will pause the song
```Kotlin
fun pause()
```

### seek
Will seek to a specific position in the song
```Kotlin
fun seek(toSecond: Double)  // Seek to a specific position in the song
```

| Parameters | |
| -------------- | --------------- |
| Double | toSecond: the position in seconds where playback will start |

### jump
Will jump forward / backward a specific time
```Kotlin
fun jump(seconds: Double)  // Jump forward / backward a specific time
```

| Parameters | |
| -------------- | --------------- |
| Double | seconds: The amount of seconds that will be jumped |

### triggerLatencyCheck
This will trigger a latency check. only if the user is a guest
```Kotlin
fun triggerLatencyCheck()
```

### enablePermissions
Call this when the user has enabled a permission so the framework knows it can start without crashing
```Kotlin
fun enablePermissions(permissions: List<Permissions>)
```

| Parameters | |
| -------------- | --------------- |
| List\<[Permissions](Permissions)\> | A list of permissions that have been granted |

### disablePermissions
Call this when the user has denied us a permission so the framework can disable affected parts.

NOTE: currently if a permission is missing the framework will be highly limited and probely wont work
```Kotlin
fun disablePermissions(permissions: List<Permissions>)
```

| Parameters | |
| -------------- | --------------- |
| List\<[Permissions](Permissions)\> | permissions: A list with permissions that have been denied |

### userFeedback
If Firestore is connected this will send the feedback to our database. This is mostly used by internal apps but if given access to the Sounddimension FireStore this can be used to also send feedback to us.

```Kotlin
fun userFeedback(eval: Int = 9, feedbackText: String = "")
```

| Parameters | |
| -------------- | --------------- |
| Int | eval: On a scale from 0->9 where 9 is good and 0 bad |
| String | feedbackText: A short snippet of feedback  |

