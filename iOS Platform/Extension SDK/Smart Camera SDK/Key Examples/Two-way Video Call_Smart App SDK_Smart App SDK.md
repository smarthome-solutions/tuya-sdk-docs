# Two-way Audio and Video Call

# Two-way Audio and Video Call
Two-way audio and video calls include two-way transmission and call capabilities extended based on the [audio and video features](https://developer.tuya.com/en/docs/app-development/ios-ipc-av?id=Kalet6j5jfrjy). When the SDK sends a call request, it initiates live streaming and starts local audio and video capture. After the peer end answers the call and the P2P channel is connected, two-way audio and video data transmission is implemented.

## How it works

<img src="https://images.tuyacn.com/content-platform/hestia/1735543130cd1cc8b1d29.png" width="350" style="border: 0px">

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
      <td rowspan="40" style="border: 1px solid #69696920; padding: 8px; min-width:280px;">
         <video width="350" controls loop>
               <source src="https://images.tuyacn.com/content-platform/hestia/17346640931229348439a.MP4" type="video/mp4" />
          </video>
      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:100px;">
      <code>ThingSmartCameraFactory</code>
      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:150;">
      <code>+(id<ThingSmartCameraType>)cameraWithP2PType:deviceId:delegate:</code>
      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
      Create a <code>ThingSmartCameraType</code> object      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">      One device ID matches one <code>ThingSmartCameraType</code> object.      </td>
    </tr>
      <tr>
        <td rowspan="7" style="border: 1px solid #69696920; padding: 8px; min-width:150px;">
        <code>ThingSmartCallChannel</code>
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>-(void)fetchDeviceCallAbilityByDevId:completion:</code>
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Check if the device supports two-way video calls        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        -        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (void)launch        </code>
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Start the call service        
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        -
        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (BOOL)registerCallInterfaceManager:        </code>
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Register call UI management 
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
Handle generating, presenting, and closing a call page.        
        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (BOOL)addDelegate:        </code>
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Add a delegate        
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
For more information about <code>ThingSmartCallChannelDelegate</code>, see the rest of this table.        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (BOOL)isOnCalling        </code></td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Specifies whether a call is in progress        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        -        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (void)startCallWithTargetId:timeout:extra:success:failure:        </code></td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Initiate a call        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
The error message is returned in <code>failure</code>.        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (void)handlePushMessage:        </code></td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Handle call push messages        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        -        </td>
      </tr>
      <tr>
        <td rowspan="3" style="border: 1px solid #69696920; padding: 8px; min-width:150px;">
        <code>ThingSmartCallChannelDelegate</code>
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (void)callChannel:didReceiveInvalidCall:</code>
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Invalid call        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
Invalid parameter.        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (void)callChannel:didReceiveInvalidPushCall:        </code></td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Invalid call push message        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
Invalid parameter or expired call session.        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (void)callChannel:didReceiveCallEventsMessage:        </code></td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Intercept all call event messages        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
Not recommended. Use this interface if you want to customize the call flow.        </td>
      </tr>
      <tr>
        <td rowspan="17" style="border: 1px solid #69696920; padding: 8px; min-width:150px;">
        <code>ThingSmartCameraType</code>
        </td>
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
        <code>- (void)bindLocalVideoView:        </code></td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Bind with a local video rendering view        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        -        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (void)unbindLocalVideoView        </code></td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Unbind from a local video rendering view        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        -        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>-(int)startLocalVideoCaptureWithVideoInfo:        </code></td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Start local video capture        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
Request permission for the phone camera: <code>NSCameraUsageDescription</code>.        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>-(int)stopLocalVideoCapture        </code></td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Stop local video capture        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        -        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>-(int)switchLocalCameraPosition        </code></td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Switch the direction of the phone camera        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        -        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (void)startTalk</code>
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Start audio talk        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        -        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (void)stopTalk</code>
       </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Stop audio talk        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        -        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (int)startVideoTalk</code>
       </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Start video talk        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        -        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>-(int)stopVideoTalk        </code></td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Stop video talk        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        -        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (int)pauseVideoTalk</code>
       </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Pause video talk        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        -        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (int)resumeVideoTalk</code>
       </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Resume video talk        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        -        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
       <code>-(int)startAudioRecordWithAudioInfo:</code>
       </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Start audio capture        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
Request permission for the phone microphone: <code>NSMicrophoneUsageDescription</code>.        </td>
      </tr>
            <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
       <code>-(int)stopAudioRecord</code>
       </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Stop audio capture        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        -        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (void)startPreviewWithDefinition:        </code></td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Start live streaming at the specified resolution        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        Get the resolution from the reported device capability and invoke a callback through <code>- (void)cameraDidBeginPreview:</code> in <code>ThingSmartCameraDelegate</code> when live streaming starts.        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (int)stopPreview        </code></td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Stop live streaming        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        Invoke a callback through <code>- (void)cameraDidStopPreview:</code> in <code>ThingSmartCameraDelegate</code> when live streaming is stopped.        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>-(int)disConnect        </code></td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Disconnect.        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        -</td>
      </tr>
      <tr>
        <td rowspan="12" style="border: 1px solid #69696920; padding: 8px; min-width:150px;">
        <code>ThingSmartCameraDelegate</code>
       </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>-(void)cameraInitFailed:</code>
       </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Failed to create a <code>ThingSmartCameraType</code> object        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        The P2P type is not supported.        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>-(void)cameraDidConnected:        </code></td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Connected successfully        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        -</td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (void)cameraDidBeginPreview:        </code></td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Live streaming starts successfully        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        -</td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (void)camera:didReceiveLocalVideoSampleBuffer:localVideoInfo:        </code></td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Video stream data from phone camera        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">-       </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (void)cameraDidBeginTalk:</code>
       </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Callback for starting audio talk        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">-       </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (void)cameraDidStopTalk:</code>
       </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Callback for stopping audio talk        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">-       </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (void)cameraDidStartVideoTalk:</code>
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Callback for starting video talk        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">-       </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (void)cameraDidStopVideoTalk:</code>
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Callback for stopping video talk        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">-       </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (void)cameraDidPauseVideoTalk:</code>
        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Callback for pausing video talk        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">-       </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (void)cameraDidResumeVideoTalk:</code>
       </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">
Callback for resuming video talk        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">-       </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>- (void)cameraDidStopPreview:        </code></td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Live streaming is stopped successfully        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">-       </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        <code>-(void)camera:didOccurredErrorAtStep:specificErrorCode:        </code></td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Return the failed streaming action and error code        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        Errors might occur when you connect, start, or stop live streaming.        </td>
      </tr>
 </tbody>
</table>
</html>

## Important notes

- Request system permissions in advance to collect audio and video data from the users' mobile phones.
- When initiating an audio and video call, a large number of atomic interfaces are called. To prevent lag when opening the page, please manage the sequence of interface requests.
- The device shall enable the two-way video advanced capability to send and receive calls.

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
// Live streaming is started successfully
- (void)cameraDidBeginPreview:(id<ThingSmartCameraType>)camera;
```

### Stop live streaming

```objc
// Stop live streaming
- (void)stopPreview;
// Live streaming is stopped successfully
- (void)cameraDidStopPreview:(id<ThingSmartCameraType>)camera;
```

### Disconnect

```objc
// Proactively disconnect
- (void)disConnect;
// Passively disconnect
- (void)cameraDisconnected:(id<ThingSmartCameraType>)camera specificErrorCode:(NSInteger)errorCode;
```

### Local video rendering view

```objc
// Bind with a custom local video rendering view
- (void)bindLocalVideoView:(UIView<ThingSmartVideoViewType> *)videoView;
// Unbind from a custom local video rendering view
- (void)unbindLocalVideoView:(UIView<ThingSmartVideoViewType> *)videoView;
```

### Audio talk

```objc
// Start audio capture
-(int)startAudioRecordWithAudioInfo:(nullable id<ThingSmartLocalAudioInfoType>)audioInfo;
// Start audio talk
- (void)startTalk;
// Completion callback of starting audio talk
- (void)cameraDidBeginTalk:(id<ThingSmartCameraType>)camera;

// Stop audio capture
 -(int)stopAudioRecord;
// Stop audio talk
- (void)stopTalk;
// Completion callback of stopping audio talk
- (void)cameraDidStopTalk:(id<ThingSmartCameraType>)camera;
```

### Video talk

```objc
// Enable local camera
-(int)startLocalVideoCaptureWithVideoInfo:(nullable id<ThingSmartLocalVideoInfoType>)videoInfo;

// Disable local camera
 -(int)stopLocalVideoCapture;

// Switch between cameras
 -(int)switchLocalCameraPosition;

// Local video stream
 - (void)camera:(id<ThingSmartCameraType>)camera didReceiveLocalVideoSampleBuffer:(CMSampleBufferRef)sampleBuffer localVideoInfo:(id<ThingSmartLocalVideoInfoType>)localVideoInfo;

// Start video talk
 - (int)startVideoTalk;
// Completion callback of starting video talk
- (void)cameraDidStartVideoTalk:(id<ThingSmartCameraType>)camera;

// Stop video talk
 -(int)stopVideoTalk;
// Completion callback of stopping video talk
- (void)cameraDidStopVideoTalk:(id<ThingSmartCameraType>)camera;

// Pause video talk
 - (int)pauseVideoTalk;
// Completion callback of pausing video talk
- (void)cameraDidPauseVideoTalk:(id<ThingSmartCameraType>)camera;;

// Resume video talk
 - (int)resumeVideoTalk;
// Completion callback of resuming video talk
- (void)cameraDidResumeVideoTalk:(id<ThingSmartCameraType>)camera;
```


### Example

You can refer to the complete process in the [SDK sample](https://github.com/tuya/tuya-home-ios-sdk-sample-objc/tree/v5.x_ipc/TuyaAppSDKSample-iOS-ObjC/ViewController/CameraDevice/Call).