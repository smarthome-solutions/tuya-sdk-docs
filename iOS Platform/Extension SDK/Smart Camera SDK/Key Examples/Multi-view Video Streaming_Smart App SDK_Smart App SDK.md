# Multi-view Video Streaming

# Multi-view Video Streaming
Create a `ThingSmartCameraType` object and use `isSupportedVideoSplitting` to determine whether the video stream can be split. If video splitting is supported, the SDK will split the video stream according to the configuration protocol and render the video stream. Otherwise, ordinary live streaming is displayed.

## How it works

<img src="https://images.tuyacn.com/content-platform/hestia/1735265052104b2e74005.png" width="350" style="border: 0px">

## Core methods

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<table style="width: 100%; border-collapse: collapse; background-color: #fff;">
  <thead>
    <tr style="background-color: #ddd;">
      <th style="border: 1px solid #69696920; padding: 8px;">Demo</th>
      <th style="border: 1px solid #69696920; padding: 8px;">Class</th>
      <th style="border: 1px solid #69696920; padding: 8px;">Method</th>
      <th style="border: 1px solid #69696920; padding: 8px;">Description</th>
      <th style="border: 1px solid #69696920; padding: 8px;">Remarks</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="14" style="border: 1px solid #69696920; padding: 8px; min-width:280px;">
         <video width="350" controls loop>
               <source src="https://images.tuyacn.com/content-platform/hestia/17346638771521bc5d774.MP4" type="video/mp4" />
          </video>
      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:100px;">
      <code>ThingSmartCameraFactory</code>
      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:150;">
      <code>+(id<ThingSmartCameraType>)cameraWithP2PType:deviceId:delegate:</code>
      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
      Create a <code>ThingSmartCameraType</code> object.      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">One device ID matches one <code>ThingSmartCameraType</code> object.      </td>
    </tr>
      <tr>
        <td rowspan="8" style="border: 1px solid #69696920; padding: 8px; min-width:150px;">
        <code>ThingSmartCameraType</code>
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>advancedConfig.isSupportedVideoSplitting</code>
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Specifies whether to support video splitting.        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
If video splitting is not supported, please configure a specific protocol.        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>-(BOOL)registerVideoViewIndexPairs:        </code></td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Bind render view with camera ID        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        -        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>-(void)connectWithMode:</code>
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Connect        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
When error -3 or -105 occurs, try reconnection.        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (void)startPreviewWithDefinition:        </code>
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Start live streaming at the specified resolution.
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        Get the resolution from the reported device capability and invoke a callback through <code>- (void)cameraDidBeginPreview:</code> in <code>ThingSmartCameraDelegate</code> when live streaming starts.        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>-(BOOL)swapVideoIndex:forVideoIndex:        </code>
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Swap camera views        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
Before calling this method, make sure the player is bound.
        </td>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (int)stopPreview        </code>
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Stop live streaming 
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        Invoke a callback through <code>- (void)cameraDidStopPreview:</code> in <code>ThingSmartCameraDelegate</code> when live streaming is stopped.
        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>-(BOOL)uninstallVideoViewIndexPairs:        </code>
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Unbind render view from camera ID.        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        -
        </td>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>-(int)disConnect        </code>
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Disconnect. 
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        - 
        </td>
      </tr>
      <tr>
        <td rowspan="5" style="border: 1px solid #69696920; padding: 8px; min-width:150px;">
        <code>ThingSmartCameraDelegate</code>
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>-(void)cameraInitFailed:</code>
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Failed to create a <code>ThingSmartCameraType</code> object.
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        The P2P type is not supported. 
        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>-(void)cameraDidConnected:        </code>
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Connected successfully. 
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        -
        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (void)cameraDidBeginPreview: </code>
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Live streaming starts successfully. 
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        -</td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (void)cameraDidStopPreview:        </code>
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Live streaming is stopped successfully.
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">-       </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>-(void)camera:didOccurredErrorAtStep:specificErrorCode:        </code>
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Return the failed streaming action and error code.        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        Errors might occur when you connect, start, or stop live streaming.
        </td>
      </tr>
 </tbody>
</table>
</html>

## Important notes

- If the video stream is not split or an exception occurs, confirm whether the splitting protocol is configured correctly.
- When using multithreading, be aware of `ThingSmartCameraType` object management, and avoid frequently calling methods in `ThingSmartCameraType` across threads to prevent deadlocks.

## Core code

### Create a ThingSmartCameraType object

```objc
+ (id<ThingSmartCameraType>)cameraWithP2PType:(id)type deviceId:(NSString *)devId delegate:(id<ThingSmartCameraDelegate>)delegate;

- (void)cameraInitFailed:(ThingSmartCameraErrorCode)errorCode;
```

### Specifies whether to support video splitting

```objc
@property (nonatomic, strong, readonly) id <ThingSmartCameraAdvancedConfig> advancedConfig;

@property (nonatomic, assign, readonly) BOOL isSupportedVideoSplitting;
```

### Bind render view with camera ID

```objc
- (BOOL)registerVideoViewIndexPairs:(NSArray<id<ThingSmartVideoViewIndexPair>> *)viewIndexPairs;
```

### Connect

```objc
- (void)connectWithMode:(ThingSmartCameraConnectMode)mode;

- (void)cameraDidConnected:(id<ThingSmartCameraType>)camera;
```

### Start live streaming

```objc
// Start live streaming
- (void)startPreviewWithDefinition:(ThingSmartCameraDefinition)definition;
// Live streaming is started successfully
- (void)cameraDidBeginPreview:(id<ThingSmartCameraType>)camera;
```

### Swap camera views

```objc
// Swap camera views
- (BOOL)swapVideoIndex:(ThingSmartVideoIndex)videoIndex forVideoIndex:(ThingSmartVideoIndex)forVideoIndex;
```

### Stop live streaming

You can refer to the complete process in [SDK sample](https://github.com/tuya/tuya-home-ios-sdk-sample-objc/tree/v5.x_ipc/TuyaAppSDKSample-iOS-ObjC/ViewController/CameraDevice/Call).

```objc
// Stop live streaming
- (void)stopPreview;
// Live streaming is stopped successfully
- (void)cameraDidStopPreview:(id<ThingSmartCameraType>)camera;
```

### Unbind render view from camera ID

```objc
// Unbind render view from camera ID
- (BOOL)uninstallVideoViewIndexPairs:(NSArray<id<ThingSmartVideoViewIndexPair>> *)viewIndexPairs;
```


### Disconnect

```objc
// Proactively disconnect
- (void)disConnect;
// Passively disconnect
- (void)cameraDisconnected:(id<ThingSmartCameraType>)camera specificErrorCode:(NSInteger)errorCode;
```

## Example

You can refer to the complete process in [SDK sample](https://github.com/tuya/tuya-home-ios-sdk-sample-objc/tree/v5.x_ipc/TuyaAppSDKSample-iOS-ObjC/ViewController/CameraDevice/Call).

```objc

// 1. Create a ThingSmartCameraType object
- (void)cameraInit {
    // Initialize the device
    self.device = [ThingSmartDevice deviceWithDeviceId:devId];
    // delegate: ThingSmartCameraDelegate, used to listen for the P2P connection status
    self.camera = [ThingSmartCameraFactory     cameraWithP2PType:@(self.device.deviceModel.p2pType)     deviceId:self.device.deviceModel.devId delegate:self];


    // Initialize the video preview page
        BOOL isSupportedVideoSplitting = self.camera.advancedConfig.isSupportedVideoSplitting;
    if (isSupportedVideoSplitting) {
        [self.camera registerVideoViewIndexPairs:viewIndexPairs]
    } else {
        self.videoView = self.camera.videoView;

// Add a rendered video view to a video screen
       [self.view addSubview:self.videoView];
    }
}
// 2. Connect
- (void)cameraConnect {
    [self.camera connectWithMode:ThingSmartCameraConnectAuto];
}
// Connection is successful
- (void)cameraDidConnected:(id<ThingSmartCameraType>)camera {
    self.connected = YES;
    [self startPreview];
}
// Connection failed
- (void)cameraDisconnected:(id<ThingSmartCameraType>)camera specificErrorCode:(NSInteger)errorCode {
    // A P2P connection is closed due to unstable network conditions.
    self.connected = NO;
}

// 3. Start live streaming
- (void)startPreview {
    [self.camera startPreviewWithDefinition:];
}
// Live streaming is started successfully
- (void)cameraDidBeginPreview:(id<ThingSmartCameraType>)camera {
   self.previewing = YES;
}

// 4. Stop live streaming
- (void)stopPreview {
    [self.camera stopPreview];
}
// Live streaming is stopped successfully
- (void)cameraDidStopPreview:(id<ThingSmartCameraType>)camera {
    self.previewing = NO;
}

// 5. Unbind the player
- (void)unbindVideoViews {
    [self.camera uninstallVideoViewIndexPairs:viewIndexPairs]
}

// 6. Disconnect
- (void)disconnect {
    [self.camera disConnect];
}

#pragma mark - ThingSmartCameraDelegate

- (void)camera:(id<ThingSmartCameraType>)camera thing_didReceiveVideoFrame:(CMSampleBufferRef)sampleBuffer frameInfo:(ThingSmartVideoFrameInfo)frameInfo {

}

// The failure callback
- (void)camera:(id<ThingSmartCameraType>)camera didOccurredErrorAtStep:(ThingCameraErrorCode)errStepCode specificErrorCode:(NSInteger)errorCode extErrorCodeInfo:(id<ThingSmartCameraExtErrorCodeInfo>)extErrorCodeInfo {
    if (errStepCode == Thing_ERROR_CONNECT_FAILED) {
         // Failed to create a P2P connection
        self.connected = NO;
    }
    else if (errStepCode == Thing_ERROR_START_PREVIEW_FAILED) {
        // Failed to start live streaming
        self.previewing = NO;
    }
}
```