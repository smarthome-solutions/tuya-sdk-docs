# Multi-view Video Streaming

# Multi-view Video Streaming
Create an `IThingSmartCameraP2P` object and use `isSupportVideoSegmentation` to determine whether the video stream can be split. If video splitting is supported, the SDK will split the video stream according to the configuration protocol and render the video stream. Otherwise, standard live streaming is displayed.

## How it works

<img src="https://images.tuyacn.com/content-platform/hestia/1735813055d50a3a80e75.png" width="350" style="border: 0px">



## Important notes

- If the video stream is not split or an exception occurs, confirm whether the splitting protocol is configured correctly.
- When using multithreading, be aware of `IThingSmartCameraP2P` object management, and avoid frequently calling methods in `IThingSmartCameraP2P` across threads to prevent deadlocks.

## Core code

### Create an IThingSmartCameraP2P object

```java
IThingSmartCameraP2P createCameraP2P(String devId);
```

### Check support for video splitting

```java
ThingVideoSplitInfo getCameraVideoSegmentationModel();

boolean isSupportVideoSegmentation();
```

### Bind with a video rendering view

```java
// Bind with a video rendering view
void generateCameraView(T view);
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

### Example

You can refer to the complete process in the [SDK sample](https://github.com/tuya/tuya-home-android-sdk-sample-kotlin/blob/main/homesdk_sample/ipc/src/main/java/com/tuya/smart/android/demo/camera/CameraMultiCamActivity.kt).