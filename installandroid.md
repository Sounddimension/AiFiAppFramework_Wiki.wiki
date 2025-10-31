# Android installation
This is the guide for the installation of AiFiStreaming framework for android

# Gradle
This guide is on how to implement AiFiStreaming framework using **gradle kotlin DSL**

## Installation
### Gradle build
Inside the ``build.gradle.kts`` file add the line:

NOTE; if you have been given a customer specific package by Sounddimension replace `eval` with the relevant replacement.
```kotlin
implementation("com.sounddimension.eval:aifistreaming:x.x.x")
```
where `x`'s are replaced with the desired version

### Gradle settings

Inside `settings.gradle.kts` you need to add this so gradle knows where to search for the SDK. You also need to replace `USERNAME` and `GITHUB_PAT` with a valid username and github pat that have acces to the repository. 

Again if you have been given a customer specific package you need to replace the `url` so it points to the right repository (just change the `aifi-dist-f8618f67` part)

```kotlin
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
        maven {
            url = uri("https://maven.pkg.github.com/Sounddimension/aifi-dist-f8618f67")
            credentials {
                username = USERNAME
                password = GITHUB_PAT
            }
        }
    }
}
```

### Manifest
The AiFiStreaming framework need some permissions to be able to deliver its full functionality. Though with android it does differ with different versions and sometimes brands so this is a mostly complete list of permissions the framework needs.

| Permission | Description |
| -------------- | --------------- |
| `android.permission.INTERNET` | This is needed to interface with the internet. |
| `android.permission.RECORD_AUDIO` | The framework can and will record audio to synchronize the jam. |
| `android.permission.BLUETOOTH` | this is a part of the BLE permission needed by AiFiStreaming framework. it is only needed by Android 12 (API 30 or lower) or lower. you can append `android:maxSdkVersion="30"` |
| `android.permission.BLUETOOTH_ADMIN` | Same as the point above this is for Android 12 (api 30 or lower) or lower and you can append `android:maxSdkVersion="30"` |
| `android.permission.ACCESS_FINE_LOCATION` | Again same but for the BLE scanning ability in API 29-30. Again can append `android:maxSdkVersion="30"` |
| `android.permission.BLUETOOTH_CONNECT` | This does the same for AiFiStreaming as some of the points above but for Android 12+ (API 31+) |
| `android.permission.BLUETOOTH_SCAN` | Same as the above but for the scanning part. AiFiStreaming does not use it for any location so you could append `android:usesPermissionFlags="neverForLocation"` |
| `android.permission.BLUETOOTH_ADVERTISE` | Again the same for Android 12+ (API 31+) |

### AiFi.xml
AiFiStreaming has some base configurable points that will allow you to choose how the framework will act at runtime.

This is done with an .xml file inside the `res/xml` folder, it is important for it to be inside this exact folder because in this way AiFiStreaming framework can be sure of its type and format.


| Key | Value |
| -------------- | --------------- |
| api_key | Fill this with the given API key provided by Sounddimension. Leave empty for evaluation framework |
| COMPRESSION | This determins the compression of audio between devices in the jam. Choose between `AAC` and `NONE`. NOTE: This has nothing todo with audio format of audio or video sources |
| COM | Short for communication and this chooses which communication layer is used by AiFiStreaming framework. Choose between `WIFI` and `P2P`. NOTE: `WIFI` is local only and wont work everywhere. |
| SIGNALING_SERVER | If you choose `P2P` on COM you will need to provide the server address here, this is either provided by SoundDimension or leave empty for limited evaluation server |

### Optional dependency
There are two extra optional dependencies that the framework has, WEBRTC and Firebase. Depending on the choices you have made WEBRTC will become required.
#### WEBRTC
If you choose `P2P` inside the AiFi.xml file AiFiStreaming framework will use WEBRTC as an dependency which mean that you have to add this line to `build.gradle.kts`
```Kotlin
implementation("io.github.webrtc-sdk:android:125.6422.02")
```
NOTE: set this line **before** implementing AiFiStreaming inside the `build.gradle.kts` file.

#### Firebase
AiFiStreaming framework uses Firebase for logging of some of the measured data if given access to by the Sounddimension tech team you will need to also add this to the `build.gradle.kts` file:
```Kotlin
implementation('com.google.firebase:firebase-firestore-ktx:24.10.1')
```

## Code
Now that we can start programming these are some of the important steps that must be done by you to allow AiFiStreaming framework to work normal.

First to get a refernse to the framework call it like this:
```kotlin
val aifi = AiFiFactory.create(applicationContext, R.xml.aificonfig)
```
It is important that the given `Context` is `applicationContext` to make sure no memory leaks happen or any undefined behaviour. The Second parameter is to the AiFi.xml file for more info see [AiFi.xml](#AiFi.xml).

Then you can set your self as delegate and configure the framework
```Kotlin
aifi.setAiFiDelegate(this)
aifi.configure()
```


More info on these interfaces here: [AiFiInterface](AiFiInterface) and [AiFiInterfaceProtocol](AiFiInterfaceProtocol)
