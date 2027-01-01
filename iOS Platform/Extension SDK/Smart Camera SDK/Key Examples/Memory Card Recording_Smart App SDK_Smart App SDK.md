# Memory Card Recording

# Memory Card Recording

[Recording to a memory card](https://developer.tuya.com/en/docs/iot-device-dev/tuyaos-package-ipc-device?id=Kcn1q62z79dla) is a basic feature for smart cameras. This feature stores the audio, video, and image to the memory card in the specified directory and file structure, allowing for video search, playback, download, and deletion through the mobile app.

A connection to the peer-to-peer (P2P) channel is required before playback. Once the P2P channel is established, users can search for video clips on the camera's memory card by time frame and play them. For more information, see [Memory Card Management](https://developer.tuya.com/en/docs/app-development/memory-card-management?id=Kad3zfrl5s1mm).

## How it works

<img src="https://images.tuyacn.com/content-platform/hestia/171947446447f6b443f72.png" style="zoom: 30%;" />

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
      <td rowspan="15" style="border: 1px solid #69696920; padding: 8px; min-width:280px;">
         <video width="350" controls loop>
               <source src="https://images.tuyacn.com/content-platform/hestia/17171224799ed9b10e39f.MP4" type="video/mp4" />
          </video>
      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:100px;">      ThingSmartCameraFactory      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:150;">      +(id<ThingSmartCameraType>)cameraWithP2PType:deviceId:delegate:;      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">      Create a ThingSmartCameraType object.      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">      One device ID matches one ThingSmartCameraType object.      </td>
    </tr>
      <tr>
        <td rowspan="6" style="border: 1px solid #69696920; padding: 8px; min-width:150px;">        ThingSmartCameraType        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        -(void)connectWithMode:        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Connect.        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        When error -3 or -105 occurs, try reconnection.        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        -(void)queryRecordDaysWithYear:month:        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Query the dates when recordings exist.        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        Invoke a callback through -(void)camera:didReceiveRecordDayQueryData: in ThingSmartCameraDelegate on a successful query.        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        -(void)queryRecordTimeSliceWithYear:month:day:        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Query video clips on the specified date.        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        Invoke a callback through -(void)camera:didReceiveTimeSliceQueryData: in ThingSmartCameraDelegate on a successful query.        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        -(int)startPlayback:startTime:stopTime:        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Start playing the specified clip.</td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        Invoke a callback through -(void)cameraDidBeginPlayback: in ThingSmartCameraDelegate on success.        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        -(int)stopPlayback        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Stop playback.        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        Invoke a callback through -(void)cameraDidStopPlayback: in ThingSmartCameraDelegate on success.        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        -(int)disConnect        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Disconnect.        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        </td>
      </tr>
      <tr>
        <td rowspan="8" style="border: 1px solid #69696920; padding: 8px; min-width:150px;">        ThingSmartCameraDelegate        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        -(void)cameraInitFailed:        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Failed to create a ThingSmartCameraType object.        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        The P2P type is not supported.        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        -(void)cameraDidConnected:        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Connected successfully.        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        -(void)camera:didReceiveRecordDayQueryData:        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Return the dates when recordings exist.        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        An array of dates. For example, '@[@(1), @(2)]' indicates recordings are available for the first and second days of the specified month. An empty array is returned on failure.        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        -(void)camera:didReceiveTimeSliceQueryData:        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Return video clips on the specified date.        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        The element type in timeSlices is NSDictionary.        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        -(void)cameraDidBeginPlayback:        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Playback starts successfully.        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        The registered player will automatically play the clip.        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        -(void)camera:playbackTimeSlice:didFinishedWithStatus:        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Playback is finished.        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        Status 1 indicates the specified clip has been played, while other values indicate all clips on that day have been played.        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        -(void)cameraDidStopPlayback:        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Playback is stopped successfully.        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
        </td>
      </tr>
      <tr>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        -(void)camera:didOccurredErrorAtStep:specificErrorCode:        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:250px;">        Return the failed playback action and error code.        </td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        Errors might occur when you connect, query the dates when recordings exist, query video clips on the specified date, and start playback.        </td>
      </tr>
 </tbody>
</table>
</html>

## Important notes

- Do not create two `ThingSmartCameraType` objects for the same device simultaneously to prevent resource errors.
- During live streaming, you can switch to recording playback without disconnecting and reconnecting the P2P connection. However, you must stop live streaming before querying the video clips on the specified date. Otherwise, there might be flickering issues with the live streaming and recording playback screens. This can also occur when switching from recording playback to live streaming.
- In the following scenarios, query the video clips on the specified date before playing them to avoid problems.


   - After stopping the recording playback, switch to live streaming and then return to playback.
   - After reconnecting to the previously lost P2P channel, start the recording playback.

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

### Query the dates when recordings exist in the specified month and year

```objc
- (void)queryRecordDaysWithYear:(NSUInteger)year month:(NSUInteger)month;

- (void)camera:(id<ThingSmartCameraType>)camera didReceiveRecordDayQueryData:(NSArray<NSNumber *> *)days;
```

### Query video clips on the specified date

```objc
- (void)queryRecordTimeSliceWithYear:(NSUInteger)year month:(NSUInteger)month day:(NSUInteger)day;

- (void)camera:(id<ThingSmartCameraType>)camera didReceiveTimeSliceQueryData:(NSArray<NSDictionary *> *)timeSlices;
```

### Start playback

```objc
- (void)startPlayback:(NSInteger)playTime startTime:(NSInteger)startTime stopTime:(NSInteger)stopTime;

- (void)cameraDidBeginPlayback:(id<ThingSmartCameraType>)camera;
```

### Stop playback

```objc
- (void)stopPlayback;

- (void)cameraDidStopPlayback:(id<ThingSmartCameraType>)camera;
```

### Playback completion callback

```objc
- (void)camera:(id<ThingSmartCameraType>)camera playbackTimeSlice:(NSDictionary *)timeSlice didFinishedWithStatus:(NSInteger)status;
```

### Playback error

```objc
- (void)camera:(id<ThingSmartCameraType>)camera didOccurredErrorAtStep:(ThingCameraErrorCode)errStepCode specificErrorCode:(NSInteger)errorCode;
```

### Disconnect

```objc
- (int)disConnect;
```

### Example

```objc

//1. Create a ThingSmartCameraType object
- (void)cameraInit {
    // Initialize the device
    self.device = [ThingSmartDevice deviceWithDeviceId:devId];

    // delegate: ThingSmartCameraDelegate   Used to monitor the connection status of P2P channels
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
      // After the P2P connection is successful, query video footage for a specific day, with the date provided as needed.
     [self queryRecordDaysWithYear:self.year month:self.month];
}
// Connection failed
- (void)cameraDisconnected:(id<ThingSmartCameraType>)camera specificErrorCode:(NSInteger)errorCode {
    // P2P is passively disconnected, usually caused by network jitter.
    self.connected = NO;
}

//3. Query the dates in a specific year and month when video recordings were saved.
- (void)queryRecordDaysWithYear:(NSUInteger)year month:(NSUInteger)month {
    [self.camera queryRecordDaysWithYear:year month:month];
}
// Query callback
- (void)camera:(id<ThingSmartCameraType>)camera didReceiveRecordDayQueryData:(NSArray<NSNumber *> *)days {
    NSString *key = [NSString stringWithFormat:@"%ld-%ld", self.year, self.month];
    NSMutableDictionary *playbackDays = [self.playbackDaysInMonth mutableCopy];
    [playbackDays setObject:days forKey:key];
    self.playbackDaysInMonth = playbackDays;
    // If `days` is empty, there are no recordings.
    if (days.count == 0) {
        return;
    }
    [self queryRecordTimeSliceWithYear:self.year month:self.month day:[days.firstObject integerValue]];
}

//4. Query recordings for a specified date.
- (void)queryRecordTimeSliceWithYear:(NSUInteger)year month:(NSUInteger)month day:(NSUInteger)day {
    [self.camera queryRecordTimeSliceWithYear:year month:month day:day];
}
// Query callback
- (void)camera:(id<ThingSmartCameraType>)camera didReceiveTimeSliceQueryData:(NSArray<NSDictionary *> *)timeSlices {
    // If there is no recording for the day, no video will paly.
    if (timeSlices.count == 0) {
        return;
    }
    // Save the video recording list and start playing from the first one.
    self.timeSlicesInCurrentDay = [timeSlices copy];
    self.timeSlicesIndex = 0;
    NSDictionary *timeSlice = timeSlices.firstObject;
    NSInteger startTime = [timeSlice[kThingSmartTimeSliceStartTime] integerValue];
    NSInteger stopTime = [timeSlice[kThingSmartTimeSliceStopTime] integerValue];
      // Start playing from the first second of the first video clip.
    NSInteger playTime = startTime;
    [self startPlayback:playTime startTime:startTime stopTime:stopTime];
}

//5. Start playback
- (void)startPlayback:(NSInteger)playTime startTime:(NSInteger)startTime stopTime:(NSInteger)stopTime {
    [self.camera startPlayback:playTime startTime:startTime stopTime:stopTime];
}
// The callback for starting playback
- (void)cameraDidBeginPlayback:(id<ThingSmartCameraType>)camera {
      // The video playback starts.
    self.playbacking = YES;
    self.playbackPaused = NO;
}

//6. Stop playback
- (void)stopPlayback {
    [self.camera stopPlayback];
}

- (void)cameraDidStopPlayback:(id<ThingSmartCameraType>)camera {
    self.playbacking = NO;
    self.playbackPaused = NO;
}

//7. Disconnect
- (void)disconnect {
    [self.camera disConnect];
}

#pragma mark - ThingSmartCameraDelegate

- (void)camera:(id<ThingSmartCameraType>)camera thing_didReceiveVideoFrame:(CMSampleBufferRef)sampleBuffer frameInfo:(ThingSmartVideoFrameInfo)frameInfo {
    NSInteger index = self.timeSlicesIndex + 1;
      // If there is no next video recording, then return.
    if (index >= self.timeSlicesInCurrentDay.count) {
        return;
    }
    NSDictionary *currentTimeSlice = [self.timeSlicesInCurrentDay objectAtIndex:self.timeSlicesIndex];
    NSInteger stopTime = [currentTimeSlice[kThingSmartTimeSliceStopTime] integerValue];
      // If the timestamp of the current video frame is greater than or equal to the end time of the current video clip, then play the next video clip.
    if (frameInfo.nTimeStamp >= stopTime) {
        NSDictionary *nextTimeSlice = [self.timeSlicesInCurrentDay objectAtIndex:index];
        NSInteger startTime = [nextTimeSlice[kThingSmartTimeSliceStartTime] integerValue];
            NSInteger stopTime = [nextTimeSlice[kThingSmartTimeSliceStopTime] integerValue];
            NSInteger playTime = startTime;
            [self startPlayback:playTime startTime:startTime stopTime:stopTime];
    }
}

- (void)cameraPlaybackDidFinished:(id<ThingSmartCameraType>)camera {
      // The video playback ends.
    self.playbacking = NO;
    self.playbackPaused = NO;
}

// Error callback
- (void)camera:(id<ThingSmartCameraType>)camera didOccurredErrorAtStep:(ThingCameraErrorCode)errStepCode specificErrorCode:(NSInteger)errorCode extErrorCodeInfo:(id<ThingSmartCameraExtErrorCodeInfo>)extErrorCodeInfo {
        if (errStepCode == Thing_ERROR_CONNECT_FAILED) {
          // P2P connection failed
        self.connected = NO;
    }
    else if (errStepCode == Thing_ERROR_START_PLAYBACK_FAILED) {
          // Failed to play video from the memory card
        self.playbacking = NO;
        self.playbackPaused = NO;
    }
}
```