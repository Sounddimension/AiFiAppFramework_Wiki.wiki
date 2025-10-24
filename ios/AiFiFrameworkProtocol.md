# AiFiFrameworkProtocol
An interface definition for the AiFiStreaming framework to inform of any changes that would effect any system or UX outside the framework


# Summary
| Public methods |  |
| -------------- | --------------- |
| Void | [aiFi_licenceInfo](#aiFi_licenceInfo)``(keyType: ``[`AiFiKeyType`](ios/AiFiKeyType)``, status: ``[`AiFiLicenceStatus`](AiFiLicenceStatus)``, expiryDate: Date?)`` <br> Called by the framework when done calculating the given API key. |
| Void | [aiFi_notAllowedAction](#aiFi_notAllowedAction)``(reason: ``[`ActionNotAllowedReason`](ActionNotAllowedReason)``)`` <br> Called when any action has been refused by the framework |
| Void | [`aiFi_internalGuiControlStatus(isControlling: Bool)`](#aiFi_internalGuiControlStatus) <br> Callback notifying whether the framework has internal GUI control. |
| Void | [`aiFi_jamStateChanged`](#aiFi_jamStateChanged)``(newState: ``[`JamState`](ios/JamState)``)`` <br>Called when the jam state changes. |
| Void | [`aiFi_startedNewJam(jamKey: String)`](#aiFi_startedNewJam) <br> Called when a jam session has been started. |
| Void | [`aiFi_failedConnectionToJam(because: String)`](#aiFi_failedConnectionToJam) <br> Called when communication or connection has failed between devices |
| Void | [`aiFi_membersOfHiveChanged(numberOfMembers: Int)`](#aiFi_membersOfHiveChanged)<br> Called when the number of members in the hive (jam) has changed |
| Void | [aiFi_newHiveInfo](#aiFi_newHiveInfo)``(participators: [``[`JamParticipatorInfo`](ios/JamParticipatorInfo)``], hostId: UUID)``<br> Provides updated hive information including participants and the host ID. |
| Void | [`aiFi_jamsFound(jams:[String:String])`](#aiFi_jamsFound)<br> Called when jams have been found while scanning for jams. |
| Void | [`aiFi_gotMessage(messageData: Data)`](#aiFi_gotMessage)<br> Called when a message has been recieved from another device in the jam |
| Void | [`aiFi_aiFiActiveChanged(isActive: Bool)`](#aiFi_aiFiActiveChanged)<br> Called when AiFi has been toggles. <br>Note: this is a demo function |
| Void | [`aiFi_playerError(description: String)`](#aiFi_playerError)<br> Called when the player inside AiFiStreaming has encountered an error |
| Void | [aiFi_playerStateChanged](#aiFi_playerStateChanged)``(newState: ``[`PlayerState`](Pios/layerState)``)`` <br> Called when the audio player state has changed |
| Void | [`aiFi_playerProgress(seconds: Double)`](#aiFi_playerProgress)<br> Called periodically to update player progress. |
| Void | [`aiFi_playerReachedEndOfSong(nextSongIsPrepared: Bool)`](#aiFi_playerReachedEndOfSong)<br> Called When the player has reached the end of the given source |
| Void | [`aiFi_playerStartTimeStamp(startTime: UInt64, sampleTime: Int64)`](#aiFi_playerStartTimeStamp)<br> Provides a timestamp for when playback started. This is used when playing an video source |
| Void | [`aiFi_connectionStatus(status: String)`](#aiFi_connectionStatus)<br> Provides connection status information. |
| Void | [`aiFi_newHiveFormation(formation: String)`](#aiFi_newHiveFormation)<br> Provides details about the new hive formation. |
| Void | [aiFi_connectionBouncingInfo](#aiFi_connectionBouncingInfo)``(connBouncing: ``[`ConnectionBouncingInfo_t`](ios/ConnectionBouncingInfo_t)``)`` <br> Provides connection bouncing information.  |
| Void | [`aiFi_noValidJamsFound()`](#aiFi_noValidJamsFound)<br> Called when no valid jams are found.|
| Void | [aiFi_frameworkWillAskForPermission](#aiFi_frameworkWillAskForPermission)``(forResources: [``[`PermissionResource`](ios/PermissionResource)])``<br> Notifies the host app that the framework is about to request system permissions. |
| Bool | [`aiFi_doIGotPermissionToUseMic()`](#aiFi_doIGotPermissionToUseMic)<br> Checks whether permission to use the microphone has been granted. |
| Void | [`aiFi_listenForJamLatencyStarted()`](#aiFi_listenForJamLatencyStarted)<br> Called when the framework starts listening for jam latency. |
| Void | [`aiFi_listenForJamLatencyDone()`](#aiFi_listenForJamLatencyDone)<br> Called when the framework has finished listening for jam latency.|
| Void | [`aiFi_weDontHavePermissionToRunLatencyCheck()`](#aiFi_weDontHavePermissionToRunLatencyCheck)<br> Called if permission to run the latency check is not granted.|
| Void | [`aiFi_listenForJamLatencyFailed()`](#aiFi_listenForJamLatencyFailed)<br>  Called when the latency check fails, indicating that playback may not be possible.|


# Public methods

### aiFi_licenceInfo
Callback providing license information on the given API key inside the AiFi.plist.
``` Swift
func aiFi_licenceInfo(keyType: AiFiKeyType, status: AiFiLicenceStatus, expiryDate: Date?)
```

| Parameters |  |
| -------------- | --------------- |
| [AiFiKeyType](ios/AiFiKeyType) | keyType: The type of key (test or production). |
| [AiFiLicenceStatus](ios/AiFiLicenceStatus) | status: The current license status.|
| Date? | expiryDate: The expiry date of the license, if applicable.|

### aiFi_notAllowedAction
Callback indicating that an action is not allowed.
``` Swift
func aiFi_notAllowedAction(reason: ActionNotAllowedReason)
```
| Parameters | |
| -------------- | --------------- |
| [ActionNotAllowedReason](ios/ActionNotAllowedReason) |  Parameter reason: The reason why the action was disallowed.|

### aiFi_internalGuiControlStatus
Callback notifying whether the framework has internal GUI control for the provided FAB.
``` Swift
func aiFi_internalGuiControlStatus(isControlling: Bool)
```

| Parameters | |
| -------------- | --------------- |
| Bool | Parameter isControlling: True if internal GUI control is active.|

## Jam Callbacks
### aiFi_jamStateChanged
Called when the jam state changes.
``` Swift
func aiFi_jamStateChanged(newState: JamState)
```

| Parameters | |
| -------------- | --------------- |
| [JamState](ios/JamState) | Parameter newState: The new state of the jam.|

### aiFi_startedNewJam
Called when a new jam session is started by us or when current device joined the jam.
```Swift
func aiFi_startedNewJam(jamKey: String)
```
| Parameters | |
| -------------- | --------------- |
| String | jamKey: The key of the new jam.|

### aiFi_failedConnectionToJam
Called when the connection to the jam fails with reason of error.
```Swift
func aiFi_failedConnectionToJam(because: String)
```
| Parameters | |
| -------------- | --------------- |
| String | Parameter because: A string describing the reason for failure.|

### aiFi_membersOfHiveChanged
Called when the number of members in the hive (jam) changes.
```Swift
func aiFi_membersOfHiveChanged(numberOfMembers: Int)
```

| Parameters | |
| -------------- | --------------- |
| Int | Parameter numberOfMembers: The updated number of members.|

### aiFi_newHiveInfo
Provides updated hive(jam) information including participants and the host ID.
```Swift
func aiFi_newHiveInfo(participators: [JamParticipatorInfo], hostId: UUID)
```
| Parameters | |
| -------------- | --------------- |
| [[JamParticipatorInfo](ios/JamParticipatorInfo) ]| participators: An array of [JamParticipatorInfo](ios/JamParticipatorInfo) structures.|
| UUID | hostId: The UUID of the host. |

## Quick Join Callback
### aiFi_jamsFound
Called by the framework when it has found a jam available to join
```Swift
func aiFi_jamsFound(jams:[String:String])
```
| Parameters | |
| -------------- | --------------- |
| [String:String] | jams: An an dict representing the found jam key and name|

## Messaging Callback
### aiFi_gotMessage
Called when a message is received that has been send by using [sendMessage](ios/AiFiFrameworkInterface#sendMessage)
```Swift
func aiFi_gotMessage(messageData: Data)
```
| Parameters | |
| -------------- | --------------- |
| Data | messageData: The data received in the message.|

## AiFi Intelligent Audio Improvement Callback
### aiFi_aiFiActiveChanged
Called when the AiFi feature active status changes. When False all guest will be silent and play no audio and when True all will be normal
```Swift
func aiFi_aiFiActiveChanged(isActive: Bool)
```
| Parameters | |
| -------------- | --------------- |
| Bool | isActive: True if AiFi is active, otherwise false.|

## Player Callbacks
### aiFi_playerError
Called when a player error occurs.
```Swift
func aiFi_playerError(description: String)
```
| Parameters | |
| -------------- | --------------- |
| String | description: A description of the error.|

### aiFi_playerStateChanged
Called when the player state changes.
```Swift
func aiFi_playerStateChanged(newState: PlayerState)
```
| Parameters | |
| -------------- | --------------- |
| [PlayerState](PlayerState) | newState: The new state of the player.|

### aiFi_playerProgress
Called periodically to update player progress.
```Swift
func aiFi_playerProgress(seconds: Double)
```
| Parameters | |
| -------------- | --------------- |
| Double | seconds: The current playback time in seconds.|

### aiFi_playerReachedEndOfSong
Called when the end of the song is reached.
```Swift
func aiFi_playerReachedEndOfSong(nextSongIsPrepared: Bool)
```
| Parameters | |
| -------------- | --------------- |
| Bool | nextSongIsPrepared: Indicates if the next song is already prepared.|

### aiFi_playerStartTimeStamp
Provides a timestamp for when playback started. This is used when syncing audio with it visual counterpart
```Swift
func aiFi_playerStartTimeStamp(startTime: UInt64, sampleTime: Int64)
```
| Parameters | |
| -------------- | --------------- |
| UInt64 | startTime: The start time stamp as UInt64.|
| Int64 | sampleTime: The sample time as Int64.|

## Information Callbacks
### aiFi_connectionStatus
Provides connection status information.
```Swift
func aiFi_connectionStatus(status: String)
```
| Parameters | |
| -------------- | --------------- |
| String | status: A string describing the connection status.|

### aiFi_newHiveFormation
Provides details about the new hive formation. Formation being the physical placement of each device in the jam
```Swift
func aiFi_newHiveFormation(formation: String)
```
| Parameters | |
| -------------- | --------------- |
| String | formation: A string describing the formation. |

### aiFi_connectionBouncingInfo
AiFiStreaming framework will deny any attempt of connection if the version of the other device is differing too much. It will otherwise warn if the versions differ enough.

```Swift
func aiFi_connectionBouncingInfo(connBouncing: ConnectionBouncingInfo_t)
```
| Parameters | |
| -------------- | --------------- |
| [ConnectionBouncingInfo_t](ConnectionBouncingInfo_t) | connBouncing: A value from the [ConnectionBouncingInfo_t](ConnectionBouncingInfo_t) enumeration.|

### aiFi_noValidJamsFound
Called when no valid jams are found.
```Swift
func aiFi_noValidJamsFound()
```

## Permissions Callbacks
### aiFi_frameworkWillAskForPermission
 Notifies the host app that the framework is about to request system permissions.

 This callback is invoked before the framework initiates any system-level permission prompts.
 It gives the app developer an opportunity to inform the user about why certain permissions
 will be requested, by presenting a custom explanation UI (e.g., a modal or onboarding screen).

 To proceed with the actual system permission request, the app must call
 `performCheckForPermission(resources:)` with the same [PermissionResource](PermissionResource) values passed here.
 - Note: If you do not wish to present any custom explanation to the user, you may
 immediately call `performCheckForPermission(resources:)` within this callback.

```Swift
func aiFi_frameworkWillAskForPermission(forResources: [PermissionResource])
```

| Parameters | |
| -------------- | --------------- |
| [PermissionResource] | forResources: An array of [PermissionResource](PermissionResource) values representing the permissions |

### aiFi_frameworkLacksNetworkPermission
Called when the framework lacks network permission.
```Swift
func aiFi_frameworkLacksNetworkPermission()
```

### aiFi_doIGotPermissionToUseMic
Checks whether permission to use the microphone has been granted.
```Swift
func aiFi_doIGotPermissionToUseMic() -> Bool
```
| Returns | |
| -------------- | --------------- |
| Bool | True if permission is granted; otherwise, false. |

## Latency Check Callbacks
### aiFi_listenForJamLatencyStarted
Called when the framework starts listening for jam latency.
```Swift
func aiFi_listenForJamLatencyStarted()
```
### aiFi_listenForJamLatencyDone
Called when the framework has finished listening for jam latency.
```Swift
func aiFi_listenForJamLatencyDone()
```
### aiFi_weDontHavePermissionToRunLatencyCheck
Called if permission to run the latency check is not granted.
```Swift
func aiFi_weDontHavePermissionToRunLatencyCheck()
```
### aiFi_listenForJamLatencyFailed
Called when the latency check fails, indicating that playback may not be possible.
```Swift
func aiFi_listenForJamLatencyFailed() // This means we don't play!
```


