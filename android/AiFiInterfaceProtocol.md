# AiFiInterfaceProtocol

# Summary
| Public function | |
| -------------- | --------------- |
| Unit |  [aiFi_licenceInfo](#aiFi_licenceInfo)``(keyType: ``[`AiFiKeyType`](AiFiKeyType)``, status: ``[`AiFiLicenceStatus`](AiFiLicenceStatus)<br/>  This gets called when the provided api key in the config.xml file has been validated|
| Unit |  [`aiFi_jamStateChanged(newState: JamState)`](#aiFi_jamStateChanged)<br/> This gets called when the provided api key in the config.xml file has been validated |
| Unit |  [`aiFi_startedNewJam(key:String)`](#aiFi_startedNewJam)<br/> This gets called when the state of the jam changes |
| Unit |  [`aiFi_failedConnectionToJam(because: String)`](#aiFi_failedConnectionToJam)<br/> if the connection to the jam is lost this gets called with an explenation|
| Unit |  [`aiFi_membersOfHiveChanged(numberOfMembers:Int)`](#aiFi_membersOfHiveChanged)<br/> This gets called when the number of members in the jam changes|
| Unit |  [`aiFi_newHiveInfo(participators: List<JamParticipatorInfo>, hostId: UUID)`](#aiFi_newHiveInfo)<br/> This gets called when there is a new member in the hive with all info we have about the whole hive|
| Unit |  [`aiFi_foundJams(jams: Map<String, String>)`](#aiFi_foundJams)<br/> Gets called when the framework has found jams|
| Unit |  [`aiFi_noJamsFound()`](#aiFi_noJamsFound)<br/> This gets called when the framework has done a scan loop and has not found any jams|
| Unit |  [`aiFi_gotMessage(messageData: ByteArray)`](#aiFi_gotMessage)<br/> This gets called when we recieve a message from the host if we are a guest or a guest if we are a host.|
| Unit |  [`aiFi_aiFiActiveChanged(isActive: Boolean)`](#aiFi_aiFiActiveChanged)<br/> Will get called with the updated current AiFi Demo state.|
| Unit |  [`aiFi_playerError(description:String)`](#aiFi_playerError)<br/> If the player gets to an error this gets called with the error message|
| Unit |  [`aiFi_playerStateChanged(newState: PlayerState)`](#aiFi_playerStateChanged)<br/> When the playerstate changes in any way this gets called|
| Unit |  [`aiFi_playerProgress(seconds:Double)`](#aiFi_playerProgress)<br/> Every 0,1 seconds this gets called with the current progress of the song|
| Unit |  [`aiFi_playerReachedEndOfSong(nextSongIsPrepared: Boolean)`](#aiFi_playerReachedEndOfSong)<br/> When the song has reached the end this gets called and if a song is prepared it will switch to the next song|
| Unit |  [`aiFi_connectionStatus(status:String)`](#aiFi_connectionStatus)<br/> This gets called when the connection status changes|
| Unit |  [`aiFi_newHiveFormation(formation:String)`](#aiFi_newHiveFormation)<br/> When the host has discovered the formation of the current have this gets called with a description of the formation|
| Boolean |  [`aiFi_requestPermission(permissions: Permissions)`](#aiFi_requestPermission)<br/> this will request permision before the framework will use the permission. it is expected that enablePermission is called when user enables and return true is it already was granted|
| Unit |  [`aiFi_connectionBouncingInfo(connBouncing: ConnectionBouncingInfo_t)`](#aiFi_connectionBouncingInfo)<br/> Bouncing happens when there is a version mismatch between the host and the guest this will notify in what way|
| Unit |  [`aiFi_listenForJamLatencyStarted()`](#aiFi_listenForJamLatencyStarted)<br/> Once the framework has started a latency check to determine hardware delay this gets called|
| Unit |  [`aiFi_listenForJamLatencyDone()`](#aiFi_listenForJamLatencyDone)<br/> Once the framework has finished a latency check to determine hardware delay this gets called|
| Unit |  [`aiFi_weDontHavePermissionToRunLatencyCheck()`](#aiFi_weDontHavePermissionToRunLatencyCheck)<br/> If the latency check detirmins that we dont have permission to run the latency check this gets called|
| Unit |  [`aiFi_listenForJamLatencyFailed()`](#aiFi_listenForJamLatencyFailed)<br/> If the latency check detirmins that we dont have permission to run the latency check this gets called|

# Public functions
### aiFi_LicenseInfo
This gets called when the provided api key in the config.xml file has been validated
```Kotlin
fun aiFi_LicenseInfo(keyType: AiFiKeyType, status:AiFiLicenseStatus, expiryDate: Date)
```
| Parameters | |
| -------------- | --------------- |
| [AiFiKeyType](AiFiKeyType ) | keyType: The type of key (test or production). |
| [AiFiLicenseStatus](AiFiLicenseStatus ) | status: The current license status.|
| Date| expiryDate: The expiry date of the license, if applicable.|

## Jam portion
### aiFi_jamStateChanged
This gets called when the state of the jam changes
```Kotlin
fun aiFi_jamStateChanged(newState: JamState)
```

| Parameters | |
| -------------- | --------------- |
| [JamState](JamState)| newState: The new updated internal jam state. |

### aiFi_startedNewJam
This gets called after the framework has succesfully started a new jam with provided key
```Kotlin
fun aiFi_startedNewJam(key:String)
```
| Parameters | |
| -------------- | --------------- |
| String | key: The 3 digit string key that the new jam will be started with. from "000" -> "999" |

### aiFi_failedConnectionToJam
if the connection to the jam is lost this gets called with an explenation
```Kotlin
fun aiFi_failedConnectionToJam(because: String)
```
| Parameters | |
| -------------- | --------------- |
| String | because: A string explaining the possible error |

### aiFi_membersOfHiveChanged
This gets called when the number of members in the jam changes
```Kotlin
fun aiFi_membersOfHiveChanged(numberOfMembers:Int)
```
| Parameters | |
| -------------- | --------------- |
| Int | numberOfMembers: The new amount of members in the jam (host inclusive) |


### aiFi_newHiveInfo
This gets called when there is a new member in the hive with all info we have about the whole hive
```Kotlin
fun aiFi_newHiveInfo(participators: List<JamParticipatorInfo>, hostId: UUID)
```

| Parameters | |
| -------------- | --------------- |
| List\<[JamParticipatorInfo](JamParticipatorInfo)\>| participators: All the devices in the current jam |
| UUID| hostId: The current UUID for the host of this jam |

## Quick join functionality
### aiFi_foundJams
Gets called when the framework has found jams after starting to search for jams
```Kotlin
fun aiFi_foundJams(jams: Map<String, String>)
```

| Parameters | |
| -------------- | --------------- |
| Map\<String, String\>| jams: A Map of the key and names of all the found jams |

### aiFi_noJamsFound
This gets called when the framework has done a scan loop and has not found any jams
```Kotlin
fun aiFi_noJamsFound()
```

## Messaging
### aiFi_gotMessage
This gets called when we recieve a message from the host if we are a guest or a guest if we are a host. TODO: link func here
```Kotlin
fun aiFi_gotMessage(messageData: ByteArray)
```
| Parameters | |
| -------------- | --------------- |
| ByteArray | messageData: The Data that has been recieved.  |

## AIFI Intelligent Audio improvement
### aiFi_aiFiActiveChanged
Will get called with the updated current AiFi Demo state. False meaning the main functionality of AiFiStreaming is turned off. This is for demo purpouses to show the difference.
```Kotlin
fun aiFi_aiFiActiveChanged(isActive: Boolean)
```
| Parameters | |
| -------------- | --------------- |
| Boolean| isActive: indicates if the main functionality is active or not |

## Player portion
### aiFi_playerError
If the player gets to an error this gets called with the error message
```Kotlin
fun aiFi_playerError(description:String)
```
| Parameters | |
| -------------- | --------------- |
| String | description: An error description |

### aiFi_playerStateChanged
When the playerstate changes in any way this gets called
```Kotlin
fun aiFi_playerStateChanged(newState: PlayerState)
```
| Parameters | |
| -------------- | --------------- |
| [PlayerState](PlayerState_a)| newState: The current updated state of the player.  |

### aiFi_playerProgress
Every 0,1 seconds this gets called with the current progress of the song
```Kotlin
fun aiFi_playerProgress(seconds:Double)
```
| Parameters | |
| -------------- | --------------- |
| Double | seconds: The current reading position in the given source |

### aiFi_playerReachedEndOfSong
When the song has reached the end this gets called and if a song is prepared it will switch to the next song
```Kotlin
fun aiFi_playerReachedEndOfSong(nextSongIsPrepared: Boolean)
```
| Parameters | |
| -------------- | --------------- |
| Boolean | nextSongIsPrepared: indicates if AiFiStreaming framework already has the next source ready to go. |

## Information
### aiFi_connectionStatus
This gets called when the connection status changes
```Kotlin
fun aiFi_connectionStatus(status:String)
```
| Parameters | |
| -------------- | --------------- |
| String | status: The current connection status |

### aiFi_newHiveFormation
When the host has discovered the formation of the current jam have this gets called with a description of the formation
```Kotlin
fun aiFi_newHiveFormation(formation:String)
```
| Parameters |  |
| -------------- | --------------- |
| String | formation: The determined audio formation of the current jam. |

### aiFi_requestPermission
this will request permision before the framework will use the permission. it is expected that enablePermission is called when user enables and return true is it already was granted
```Kotlin
fun aiFi_requestPermission(permissions: Permissions):Boolean
```
| Parameters |  |
| -------------- | --------------- |
| [Permission](Permission ) | permisions: The requested permission |

| Returns | |
| -------------- | --------------- |
| Boolean | If the permisions is granted or not |

### aiFi_connectionBouncingInfo
Bouncing happens when there is a version mismatch between the host and the guest this will notify in what way
```Kotlin
fun aiFi_connectionBouncingInfo(connBouncing: ConnectionBouncingInfo_t)
```
| Parameters |  |
| -------------- | --------------- |
| [ConnectionBouncingInfo_t](ConnectionBouncingInfo_t)| connBouncing: The bouncing info |

### aiFi_listenForJamLatencyStarted
Once the framework has started a latency check to determine hardware delay this gets called
```Kotlin
fun aiFi_listenForJamLatencyStarted()
```

### aiFi_listenForJamLatencyDone
Once the framework has finished a latency check to determine hardware delay this gets called
```Kotlin
fun aiFi_listenForJamLatencyDone()
```

### aiFi_weDontHavePermissionToRunLatencyCheck
If the latency check detirmins that we dont have permission to run the latency check this gets called
```Kotlin
fun aiFi_weDontHavePermissionToRunLatencyCheck()
```

### aiFi_listenForJamLatencyFailed
If the latency check detirmins that we dont have permission to run the latency check this gets called.

NOTE: the guest wont play any audio now until it tries again
```Kotlin
fun aiFi_listenForJamLatencyFailed() // This means we don't play!
```
