This is the interface of the AiFiStreaming framework the main object used to interact and use the AiFiStreaming system

AiFiFrameworkInterface

# Summary
## Variables
| Public variables | |
| -------------- | --------------- |
| [AiFiFrameworkProtocol](AiFiFrameworkProtocol)? | [var delegate](#delegate)``: ``[`AiFiFrameworkProtocol`](AiFiFrameworkProtocol)``? { get set }``<br> he delegate that conforms to [AiFiFrameworkProtocol](AiFiFrameworkProtocol) to receive framework callbacks.|
| String | [var name: String { get set }](#name)<br> The name assigned to this framework instance.|
| Bool | [var isFrameworkConfigured: Bool { get }](#isFrameworkConfigured)<br> Indicates whether the framework has been configured.|

## Methods
| Public methods | |
| -------------- | --------------- |
| String | [`getFrameworkVersion()`](#getFrameworkVersion)<br> Retrieves the current version of the framework.|
| Void | [`configure()`](#configure)<br> Configures the AiFi framework.|
| [JamState](JamState) | [`getJamState()`](#getJamState)<br> Retrieves the current jam state.|
| String | [`getJamKey()`](#getJamKey)<br> Retrievesthe jam key. |
| Int | [`numberOfMembersInJam()`](#numberOfMembersInJam)<br> Retrieves the count of devices in the current jam |
| Void | [`actAsNormalPlayer()`](#actAsNormalPlayer)<br> Sets the player to act as a normal (non-jam) player.|
| Void | [`startJamWithMeAsHost()`](#startJamWithMeAsHost)<br> Initiates a new jam session with the current device as the host.|
| Void | [`joinJam(key: String)`](#joinJam)<br> Joins a jam using the provided key.|
| Void | [`rejoinJam()`](#rejoinJam)<br> Rejoins the jam using the last used ID and key.|
| Bool | [`canWeRejoin()`](#canWeRejoin)<br> Indicates whether rejoining the last jam is allowed.|
| Void | [`lookForJams(scanTime: Double)`](#lookForJams)<br> Initiates a scan for nearby jams.|
| Void | [`cancelLookForJams()`](#cancelLookForJams)<br> Cancels the ongoing scan for jams.|
| Void | [`sendMessage(dataToSend: Data)`](#sendMessage)<br> Sends a message to other participants in the jam.|
| Bool | [`isAiFiActive()`](#isAiFiActive)<br> Checks if the AiFi feature is active.|
| Void | [`toggleAiFi()`](#toggleAiFi)<br> Toggles the state of the AiFi feature.|
| [PlayerState](PlayerState) | [`getPlayerState()`](#getPlayerState)<br> Retrieves the current state of the player.|
| Void | [`setSourceLocalFile(_ url: URL)`](#setSourceLocalFile)<br> Sets the audio source from a local file URL. (Depricated)|
| Void | [`setSourceLocalFile(_ file: AVAudioFile)`](#setSourceLocalFile)<br> Sets the audio source from an AVAudioFile. (Depricated)|
| Void | [`setSourceCustomSource`](#setSourceCustomSource)``(_ src: ``[`AiFiCustomAudioSource`](AiFiCustomAudioSource)``)``<br> Sets a custom audio source.|
| Void | [`setSourceStream(_ url: URL, _ radioStreamFileTypeHint: AudioFileTypeID)`](#setSourceStream)<br> Sets the audio source as a stream.|
| Void | [`setSource(_ url:URL)`](#setSource) <br/> Sets the source from the URL. |
| Void | [`setSource(_ request:URLRequest)`](#setSource) <br/> Sets the source from the URLRequest. |
| Void | [`setSourceHLS(_ url: URL)`](#setSourceHLS) <br/> Used when AiFi acts as audio player for video content in HLS-format.|
| AVAsset? | [`setVideoSource(_ url: URL)`](#setVideoSource) <br/> Used to set the source and still get a AVAsset to send to a videoplayer while making sure that there only is one stream.|
| AVAsset? | [`setVideoSource(_ request: URLRequest)`](#setVideoSource) <br/> Used to set the source and still get a AVAsset to send to a videoplayer while making sure that there only is one stream.|
| Void | [`setSourceCloudFile(_ url: URLRequest, _ fileTypeHint: AudioFileTypeID)`](#setSourceCloudFile)<br> Sets the audio source from a cloud file. (Depricated)|
| Void | [`setNoSource()`](#setNoSource)<br> Clears the current audio source.|
| Void | [`prepareNextSource(_ url: URL)`](#prepareNextSource)<br> Prepares the next audio source from a URL.|
| Void | [`prepareNextSource(_ request: URLRequest)`](#prepareNextSource)<br> Prepares the next audio source from a URLRequest.|
| Void | [`prepareNextSource(_ url: URLRequest, _ fileTypeHint: AudioFileTypeID)`](#prepareNextSource)<br> Prepares the next audio source from a cloud file.(Depricated)|
| Void | [`prepareNextSource(_ file: AVAudioFile)`](#prepareNextSource)<br> Prepares the next audio source from an AVAudioFile.(Depricated)|
| Void | [`clearPreparedSource()`](#clearPreparedSource)<br> Clears any prepared audio source.|
| Void | [`playPause()`](#playPause)<br> Toggles between play and pause states.|
| Void | [`pause()`](#pause)<br> Pauses the audio playback.|
| Void | [`play()`](#play)<br> Starts or resumes the audio playback.|
| Void | [`seek(toSecond: Double)`](#seek)<br> Seeks to a specific position in the current audio source.|
| Void | [`jump(seconds: Double)`](#jump)<br> Jumps forward or backward by a specified number of seconds.|
| Void | [`setVolumne(volume: Float, forUnit: UUID)`](#setVolumne)<br> Sets the volume for a given unit.|
| Void | [`triggerLatencyCheck()`](#triggerLatencyCheck)<br> This will trigger a latency check to improve the jam audio|
| Void | [`performCheckForPermission(resources: [PermissionResource])`](#performCheckForPermission)<br> Triggers the system's permission prompt for the specified resources.|
| [String] | [`getJamMap()`](#getJamMap())<br> Retrieves a map (or list) of jam sessions.|



# Public variables
### delegate
The delegate that conforms to [AiFiFrameworkProtocol](AiFiFrameworkProtocol) to receive framework callbacks.
```Swift
var delegate: AiFiFrameworkProtocol? { get set }
```


### name
The name assigned to this framework instance.
```Swift
var name: String { get set }
```
### isFrameworkConfigured
Indicates whether the framework has been configured.
```swift
var isFrameworkConfigured: Bool { get }
```

# Public methods
### getFrameworkVersion
Retrieves the current version of the framework.
```swift
func getFrameworkVersion() -> String
```
| Returns | |
| -------------- | --------------- |
| String | Returns: A string representing the framework version.|


## Setup and Configuration
### configure
Configures the AiFi framework.
```swift
func configure()
```

## Jam Information
### getJamState
Retrieves the current jam state.
```swift
func getJamState() -> JamState
```

| Returns | |
| -------------- | --------------- |
| [JamState](JamState) | A [JamState](JamState) enumeration value. |

### getJamKey
Retrieves the jam key.
```swift
func getJamKey() -> String
```
| return | |
| -------------- | --------------- |
| String | A String with the jam Key inside |

### numberOfMembersInJam
Retrieves the count of devices in the current jam (host included)
```swift
func numberOfMembersInJam() -> Int
```
| Returns |  |
| -------------- | --------------- |
| Int | The device count of the current jam |

## Changing Player States
### actAsNormalPlayer
Sets the player to act as a normal (non-jam) player.
```swift
func actAsNormalPlayer()
```

### startJamWithMeAsHost
Initiates a new jam session with the current device as the host.
```swift
func startJamWithMeAsHost()
```

## Joining a Jam as a Guest
### joinJam
/// Joins a jam using the provided key.
```swift
func joinJam(key: String)
```
| Parameters | |
| -------------- | --------------- |
| String | key: The jam key.|


### rejoinJam
Rejoins the jam using the last used ID and key.
```swift
func rejoinJam()
```

### canWeRejoin
Indicates whether rejoining the last jam is allowed.
```swift
func canWeRejoin() -> Bool
```
| Returns | |
| -------------- | --------------- |
| Bool | True if rejoining is allowed; otherwise, false.|

### lookForJams
Initiates a scan for nearby jams.
```swift
func lookForJams(scanTime: Double)
```
| Parameters | |
| -------------- | --------------- |
| Double | scanTime: The duration of the scan in seconds. |

### cancelLookForJams
Cancels the ongoing scan for jams.
```swift
func cancelLookForJams()
```

## Messaging
### sendMessage
Sends a message to other participants in the jam.
```swift
func sendMessage(dataToSend: Data)
```
| Parameters | |
| -------------- | --------------- |
| Data | dataToSend: The message data. |


## AiFi Intelligent Audio Improvement
### isAiFiActive
Checks if the AiFi feature is active.
```swift
func isAiFiActive() -> Bool
```
| Returns | |
| -------------- | --------------- |
| Bool | True if AiFi is active; otherwise, false.|

### toggleAiFi
Toggles the state of the AiFi feature.
```swift
func toggleAiFi()
```


## Player Controls
Retrieves the current state of the player.
```swift
func getPlayerState() -> PlayerState
```
| Returns | |
| -------------- | --------------- |
| [PlayerState](PlayerState) |A [PlayerState](PlayerState) structure. |

## Source Setting and Management
### setSourceLocalFile
![Deprecated](https://img.shields.io/badge/status-deprecated-red) <br/>
Sets the audio source from a local file URL.
```swift
func setSourceLocalFile(_ url: URL)
```
| Parameter | |
| -------------- | --------------- |
| Url | The file URL.|


### setSourceLocalFile
![Deprecated](https://img.shields.io/badge/status-deprecated-red) <br/>
Sets the audio source from an AVAudioFile.
```swift
func setSourceLocalFile(_ file: AVAudioFile)
```
| Parameters | |
| -------------- | --------------- |
| AVAudioFile | file: The AVAudioFile instance.|


### setSourceCustomSource
Sets a custom audio source.
```swift
func setSourceCustomSource(_ src: AiFiCustomAudioSource)
```
| Parameters | |
| -------------- | --------------- |
| [AiFiCustomAudioSource](AiFiCustomAudioSource) | src: An object conforming to [AiFiCustomAudioSource](AiFiCustomAudioSource).|

<!--
### setSource
 Sets the source from the url
```Swift
func setSource(_ url:URL)
```

| Parameter | |
| -------------- | --------------- |
| URL | url: The URL to the content.|


### setSource
 Sets the source from the url request. This gives the implementor a chance to add any cookies or the like to pass auth of the server
```Swift
func setSource(_ request:URLRequest)
```

| Parameter | |
| -------------- | --------------- |
| URLRequest | request: The URLRequest to the content. |
-->

### setSourceStream
Note: file type hints defaults to mp3 if nothing is set. Suggestion for common formats:
- mp3    : kAudioFileMP3Type
- aac    : kAudioFileAAC_ADTSType
- flac   : kAudioFileFLACType
- wav    : kAudioFileWAVEType - NOT YET SUPPORTED!!!

For more type hints, see AudioToolbox.AudioFile.


Sets the audio source as a stream.
```swift
func setSourceStream(_ url: URL, _ radioStreamFileTypeHint: AudioFileTypeID)
```
| Parameters | |
| -------------- | --------------- |
| URL | url: The URL of the stream.|
| AudioFileTypeID | radioStreamFileTypeHint: A hint for the file type (defaults to mp3, kAudioFileMP3Type).|


### setSourceHLS
 Used when AiFi acts as audio player for video content in HLS-format.
```Swift
func setSourceHLS(_ url: URL)
```

| Parameter | |
| -------------- | --------------- |
| URL | url: URL to m3u8 file. |


### setVideoSource
 Used to set the source and still get a AVAsset to send to a videoplayer while making sure that there only is one stream.

```Swift
func setVideoSource(_ url: URL) -> AVAsset?
```

| Parameter |  |
| -------------- | --------------- |
| URL | url: url to the source (local or online) |

| Returns | |
| -------------- | --------------- |
| AVAsset? | to feed into a video player or use in any other way.|

### setVideoSource
 Used to set the source and still get a AVAsset to send to a videoplayer while making sure that there only is one stream.

```Swift
func setVideoSource(_ url: URL) -> AVAsset?
```

| Parameter |  |
| -------------- | --------------- |
| URLRequest | request: URLRequest to the source. |

| Returns | |
| -------------- | --------------- |
| AVAsset? | to feed into a video player or use in any other way.|

### setSourceCloudFile
![Deprecated](https://img.shields.io/badge/status-deprecated-red) <br/>
Note: file type hints defaults to mp3 if nothing is set. Suggestion for common formats:
- mp3    : kAudioFileMP3Type
- aac    : kAudioFileAAC_ADTSType
- flac   : kAudioFileFLACType
- wav    : kAudioFileWAVEType - NOT YET SUPPORTED!!!

For more type hints, see AudioToolbox.AudioFile.

Sets the audio source from a cloud file.
```swift
func setSourceCloudFile(_ url: URLRequest, _ fileTypeHint: AudioFileTypeID)
```
| Parameters | |
| -------------- | --------------- |
| URLRequest | url: The URLRequest for the cloud file.|
| AudioFileTypeID | fileTypeHint: A hint for the file type (defaults to mp3, kAudioFileMP3Type).|

### setNoSource
Clears the current audio source.
```swift
func setNoSource()
```

### prepareNextSource
Prepares the next audio source from a URL.
```swift
func prepareNextSource(_ url: URL)
```
| Parameters | |
| -------------- | --------------- |
| URL | url: The URL of the next audio source.|


### prepareNextSource
Prepares the next audio source from a URL.
```swift
func prepareNextSource(_ url: URL)
```
| Parameters | |
| -------------- | --------------- |
| URLRequest | request: The URLRequest of the next audio source.|

### prepareNextSource
![Deprecated](https://img.shields.io/badge/status-deprecated-red) <br/>
Prepares the next audio source from a cloud file.
```swift
func prepareNextSource(_ url: URLRequest, _ fileTypeHint: AudioFileTypeID)
```
| Parameters | |
| -------------- | --------------- |
| URLRequest | url: The URLRequest for the cloud file.|
| AudioFileTypeID | fileTypeHint: A hint for the file type.|

### prepareNextSource
![Deprecated](https://img.shields.io/badge/status-deprecated-red) <br/>
Prepares the next audio source from an AVAudioFile.
```swift
func prepareNextSource(_ file: AVAudioFile)
```
| Parameters | |
| -------------- | --------------- |
| AVAudioFile | file: The AVAudioFile instance.|

### clearPreparedSource
Clears any prepared audio source.
```swift
func clearPreparedSource()
```

### playPause
Toggles between play and pause states.
```swift
func playPause()
```

### pause
Pauses the audio playback.
```swift
func pause()
```

### play
Starts or resumes the audio playback.
```swift
func play()
```

Seeks to a specific position in the current audio source.
```swift
func seek(toSecond: Double)
```
| Parameters | |
| -------------- | --------------- |
| Double | toSecond: The target position in seconds.|


### jump
Jumps forward or backward by a specified number of seconds.
```swift
func jump(seconds: Double)
```
| Parameters | |
| -------------- | --------------- |
| Double | seconds: The number of seconds to jump.|

### setVolumne
Sets the volume for a given unit.
```swift
func setVolumne(volume: Float, forUnit: UUID)
```
| Parameters | |
| -------------- | --------------- |
| Float | volume: The volume level as a Float.|
| UUID | forUnit: The UUID of the unit.|


### triggerLatencyCheck
his will trigger a latency check to improve the jam audio
```swift
func triggerLatencyCheck()
```

## Permissions
### performCheckForPermission
Triggers the system's permission prompt for the specified resources.

This method must be called after the framework invokes `aiFi_frameworkWillAskForPermission(forResources:)`.
It gives the app developer an opportunity to display a custom UI (e.g., an explanatory view or alert)
to inform the user why the permissions are needed *before* the system's permission dialog appears.

- Important: If you want to present a pre-permission explanation to the user, you should do so before
calling this method. Once this is called, the system's permission prompt will appear.

If you choose not to show any custom UI, you can call this method immediately from within
the `aiFi_frameworkWillAskForPermission(forResources:)` callback.


```swift
func performCheckForPermission(resources: [PermissionResource])
```

| Parameter | |
| -------------- | --------------- |
| [[PermissionResource](PermissionResource)] | resources: An array of [`PermissionResource`](PermissionResource) values indicating which permissions will be requested. These values are provided via the `aiFi_frameworkWillAskForPermission` callback.|

## Jam Map
### getJamMap
Retrieves a map (or list) of jam sessions.
```swift
func getJamMap() -> [String]
```
| Returns | |
| -------------- | --------------- |
| [String] | An array of strings representing the jam sessions.|
