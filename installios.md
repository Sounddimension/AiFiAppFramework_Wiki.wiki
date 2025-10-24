# IOS Installation
This guide assumes that you have the custom customer framework link and Auth

# XCode 
This is a guide on how to add and implement AiFiStreaming framework to XCode using its SPM. 

## AiFiFrameworks
AiFiStreaming framework has two different versions ``AiFiFrameworkWIFI`` and ``AiFiFrameworkP2P`` These indicate different communication layers that the framework will be using.
There are some steps in this guide that are only needed for one or the other and those will be noted as such.

## Installation
1. Go to: File -> File -> Add Package Dependency
2. Input given framework link 
3. Click ``Add Package`` button
4. Wait for the package to finish loading.
5. Choose either P2P or WIFI
6. Click Add Package again.
 
> If you choose P2P you will need to repeat this process with the following link
> ```https://github.com/stasel/WebRTC.git``` (MUST BE VERSION 130.0.0)

## Optional database
If you choose to connect to our firestore database you would have to follow these steps. Do note that this is optional

1. Go to: File -> File -> Add Package Dependency
2. Search for “https://github.com/firebase/firebase-ios-sdk”
3. select "**firebase-ios-sdk**"
4. Click ``Add Package`` button
5. Wait for the package to finish loading.
6. In the subsequent options, locate and select FirebaseFirestore for your project.
7. Click Add Package again.

# Adding to project
Here we will go through on how to add the neccesery steps to make sure we can properly use the framework

## AiFi.Plist
For general configuration of the framework we use a AiFi.plist file with some static variables in it.
Just add the AiFi.plist file to the root of the project and the framework will find it.
<br>
<br>

| Name | Type | Values |
| --------------- | --------------- | --------------- |
| API_KEY | String | This is the API key given to you or leave empty for evaluation framework |
| COMPRESSION | String | The used audio compression method for the distribution of the framework. Can be either "NONE" or "AAC" |
| SIGNALING_SERVER | String | If running on ``P2P`` framework fill this with the given server link or leave blank for evaluation server (Which Sounddimension will provide. Contact Sounddimension). |


## Permissions
The framework will ask for permissions through [aiFi_frameworkWillAskForPermission](AiFiFrameworkProtocol#aiFi_frameworkWillAskForPermission)

| Permission | Description |
| -------------- | --------------- |
| Privacy - Motion Usage Description | The framework uses motion to detect when it need to recalibrate its dynamic formation |
| Privacy - Bluetooth Always Usage Description | The framework has several usages for BLE. |
| Privacy - Bluetooth Peripheral Usage Description | This is another part of the permission above |
| Privacy - Microphone Usage Description | AiFiStreaming framework will use the microphone to keep devices in sync |
| Privacy - Local Network Usage Description | This is only needed when you use the ``WIFI`` AiFiStreaming framework. AiFiStreaming framework uses local network permissions to communicate between devices |
| Privacy - Camera Usage Description | This is only needed when you use the ``P2P`` AiFiStreaming framework and not actualy used by the framework. This is due to how IOS and WebRTC works |

## Additional configuration
As a last point for configuration if you use the ``WIFI`` version of AiFiStreaming framework you will need to add the *bonjour* name.

![Bonjour in info plist](bonjour.png)
"_AiFiTogether._tcp" can be changed to anything that would fit you but note that the placement of the _ is important so the formatting has to look liket this ``_*YourTCPNameHere*._tcp``


## Code
Now we can start programming and importing the framework inside the code.
``` swift
import AiFiAppFramework
```

<br>
Now for some boilerplate code to connect to the framework

``` swift
AiFiFramework.shared.delegate = self
AiFiFramework.shared.cloudDelegate = self
AiFiFramework.shared.configure()
```

More info on the delegates are found here [AiFiFrameworkProtocol](ios/AiFiFrameworkProtocol) and [AiFiCloudProtocol](AiFiCloudProtocol), though note that the *cloudDelegate* is optional

