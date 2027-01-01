# Live Streaming

# Live Streaming

Create a `ThingSmartCameraType` object to establish a peer-to-peer (P2P) connection. Then, you can access features such as live streaming, video screenshots, recording, and live talk.

## How it works

<img src="https://images.tuyacn.com/content-platform/hestia/1719473290ce7e99b5be3.png"  style="zoom: 30%;" />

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
      <th style="border: 1px solid #69696920; padding: 8px;">Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="10" style="border: 1px solid #69696920; padding: 8px; min-width:280px;">
         <video width="350" controls loop>
               <source src="https://images.tuyacn.com/content-platform/hestia/171712255986e3db578a5.MP4" type="video/mp4" />
          </video>
      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:100px;">      ThingSmartCameraFactory      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:150;">      +(id<ThingSmartCameraType>)cameraWithP2PType:deviceId:delegate:;      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">      Create a ThingSmartCameraType object.      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">      One device ID matches one ThingSmartCameraType object.      </td>
    </tr>
      <tr>
        <td rowspan="4" style="border: 1px solid #69696920; padding: 8px; min-width:150px;">        ThingSmartCameraType        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        -(void)connectWithMode:        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Connect.        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        When error -3 or -105 occurs, try reconnection.        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        - (void)startPreviewWithDefinition:        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Start live streaming at the specified resolution.        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        Get the resolution from the reported device capability and invoke a callback through - (void)cameraDidBeginPreview: in ThingSmartCameraDelegate when live streaming starts.        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        - (int)stopPreview        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Stop live streaming.        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        Invoke a callback through - (void)cameraDidStopPreview: in ThingSmartCameraDelegate when live streaming is stopped.        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        -(int)disConnect        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Disconnect.        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        -</td>
      </tr>
      <tr>
        <td rowspan="5" style="border: 1px solid #69696920; padding: 8px; min-width:150px;">        ThingSmartCameraDelegate        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        -(void)cameraInitFailed:        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Failed to create a ThingSmartCameraType object.        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        The P2P type is not supported.        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        -(void)cameraDidConnected:        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Connected successfully.        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        -</td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        - (void)cameraDidBeginPreview:        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Live streaming starts successfully.        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        -</td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        - (void)cameraDidStopPreview:        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Live streaming is stopped successfully.        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">-       </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        -(void)camera:didOccurredErrorAtStep:specificErrorCode:        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Return the failed streaming action and error code.        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        Errors might occur when you connect, start, or stop live streaming.        </td>
      </tr>
 </tbody>
</table>
</html>

## Important notes

- When using multithreading, avoid frequently calling methods in `ThingSmartCameraType` across threads to prevent deadlocks.
- When switching from playback to live streaming, make sure the playback is stopped successfully, and vice versa.

## Core code

### Create a ThingSmartCameraType object

```objc
+ (id<ThingSmartCameraType>)cameraWithP2PType:(id)type deviceId:(NSString *)devId delegate:(id<ThingSmartCameraDelegate>)delegate;

- (void)cameraInitFailed:(ThingSmartCameraErrorCode)errorCode;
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
//Live streaming started successfully
- (void)cameraDidBeginPreview:(id<ThingSmartCameraType>)camera;
```

### Stop live streaming

```objc
//Stop live streaming
- (void)stopPreview;
//Live streaming stopped successfully
- (void)cameraDidStopPreview:(id<ThingSmartCameraType>)camera;
```

### Disconnect

```objc
//Proactively disconnect
- (void)disConnect;
//Passively disconnect
- (void)cameraDisconnected:(id<ThingSmartCameraType>)camera specificErrorCode:(NSInteger)errorCode;
```

### Example

```objc
//1. Create ThingSmartCameraType object
- (void)cameraInit {
    //Initialize the device
    self.device = [ThingSmartDevice deviceWithDeviceId:devId];

    // delegate: ThingSmartCameraDelegate  Used to monitor the connection status of P2P channels
    self.camera = [ThingSmartCameraFactory     cameraWithP2PType:@(self.device.deviceModel.p2pType)     deviceId:self.device.deviceModel.devId delegate:self];

    // Initialize video preview page
    self.videoView = self.camera.videoView;

    // Add the video rendering view to the screen
   [self.view addSubview:self.videoView];
}

//2. Connect
- (void)cameraConnect {
    [self.camera connectWithMode:ThingSmartCameraConnectAuto];
}
// Connection successful
- (void)cameraDidConnected:(id<ThingSmartCameraType>)camera {
    self.connected = YES;
    [self startPreview];
}
// Connection failed
- (void)cameraDisconnected:(id<ThingSmartCameraType>)camera specificErrorCode:(NSInteger)errorCode {
    // P2P is passively disconnected, usually caused by network jitter.
    self.connected = NO;
}

//3. Start live streaming
- (void)startPreview {
    [self.camera startPreviewWithDefinition:];
}
// Success callback 
- (void)cameraDidBeginPreview:(id<ThingSmartCameraType>)camera {
   self.previewing = YES;
}

//4. Stop live streaming
- (void)stopPreview {
    [self.camera stopPreview];
}
// Success callback 
- (void)cameraDidStopPreview:(id<ThingSmartCameraType>)camera {
    self.previewing = NO;
}

//5. Disconnect
- (void)disconnect {
    [self.camera disConnect];
}

#pragma mark - ThingSmartCameraDelegate

- (void)camera:(id<ThingSmartCameraType>)camera thing_didReceiveVideoFrame:(CMSampleBufferRef)sampleBuffer frameInfo:(ThingSmartVideoFrameInfo)frameInfo {

}

// Error callback
- (void)camera:(id<ThingSmartCameraType>)camera didOccurredErrorAtStep:(ThingCameraErrorCode)errStepCode specificErrorCode:(NSInteger)errorCode extErrorCodeInfo:(id<ThingSmartCameraExtErrorCodeInfo>)extErrorCodeInfo {
    if (errStepCode == Thing_ERROR_CONNECT_FAILED) {
         // P2P connection failed
        self.connected = NO;
    }
    else if (errStepCode == Thing_ERROR_START_PREVIEW_FAILED) {
        // Live streaming failed
        self.previewing = NO;
    }
}
```