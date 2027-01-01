# Two-way Audio and Video Call

# Two-way Audio and Video Call
Two-way audio and video calls include two-way transmission and call capabilities extended based on the [**audio and video features**](https://developer.tuya.com/en/docs/app-development/avfunction?id=Ka6nuvucjujar). When the SDK sends a call request, it initiates live streaming and starts local audio and video capture. After the peer end answers the call and the P2P channel is connected, two-way audio and video data transmission is implemented.

## How it works

<img src="https://images.tuyacn.com/content-platform/hestia/1735813608e2c13ba40f9.png" width="350" style="border: 0px">


## Important notes

- Request system permissions in advance to collect audio and video data from the users' mobile phones.
- When initiating an audio and video call, a large number of atomic interfaces are called. To prevent lag when opening the page, please manage the sequence of interface requests.
- The device shall enable the two-way video advanced capability to send and receive device calls.

## Core code

### Create an IThingSmartCameraP2P object

```java
IThingSmartCameraP2P createCameraP2P(String devId);
```

### Connect

```java
void connect(String devId, OperationDelegateCallBack callBack);
```

### Start live streaming

```java
// Start live streaming
void startPreview(int definition, OperationDelegateCallBack callBack);
```

### Stop live streaming

```java
// Stop live streaming
void stopPreview(OperationDelegateCallBack callBack);
```

### Disconnect

```java
// Proactively disconnect
void disconnect(OperationDelegateCallBack callBack);
```

### Bind with a local video rendering view

```java
// Bind with a custom local video rendering view
void generateCameraView(T view);
```

### Audio talk

```java
// Start audio talk
void startAudioTalk(OperationDelegateCallBack callBack);

// Stop audio talk
void stopAudioTalk(OperationDelegateCallBack callBack);
```

### Video talk

```java
// Enable local camera
boolean startVideoCapture();

// Disable local camera
void stopVideoCapture();

// Switch between cameras
boolean switchCamera();

// Start video talk
void startVideoTalk(OperationDelegateCallBack callBack);

// Stop video talk
void stopVideoTalk(OperationDelegateCallBack callBack);

// Pause video talk
void pauseVideoTalk(OperationDelegateCallBack callback);

// Resume video talk
void resumeVideoTalk(OperationDelegateCallBack callback);
```

### Example

You can refer to the complete process in the [SDK sample](https://github.com/tuya/tuya-home-android-sdk-sample-kotlin/blob/main/homesdk_sample/ipc/src/main/java/com/tuya/smart/android/demo/camera/CameraVideoCallActivity.kt).