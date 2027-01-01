# Cloud Storage Recording

# Cloud Storage Recording
Smart cameras support the cloud storage service that allows users to save video footage on the camera to the cloud.

## How it works

1. Determine whether a device supports cloud storage. If this service is supported, proceed with the process.
2. Get the cloud storage service status.
3. Perform steps based on the service status.

   - If the cloud storage service is inactive or has expired, this service must be purchased to enable cloud storage.

      :::info
      After the cloud storage service expires, the existing cloud-stored video files will be retained for a period, seven days in most cases. At the end of this period, all cloud-stored video files will be deleted.
      :::

   - If the cloud storage service is within the validity period:
      1. Get the date on which the cloud-stored video files were created.
      2. Get the data of the specified date, including cloud storage events, timeline data, and authentication information.
      3. Select a cloud storage event or a time point to start cloud-stored video playback.

        <img src="https://images.tuyacn.com/content-platform/hestia/1719475715049d9a96d53.png" style="zoom: 30%;" />

## Core methods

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
      <td rowspan="12" style="border: 1px solid #69696920; padding: 8px; min-width:280px;">
         <video width="280" controls loop>
               <source src="https://images.tuyacn.com/content-platform/hestia/17171224029f63a9a29c5.MP4" type="video/mp4" />
           </video>
      </td>
      <td rowspan="10" style="border: 1px solid #69696920; padding: 8px; min-width:220px;">      ThingSmartCloudManager      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:300px;">      + (BOOL)isSupportCloudStorage:      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">      Check support for cloud storage.      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">      -</td>
    </tr>
    <tr>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:300px;">        - (instancetype)initWithDeviceId:      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        Create a cloud storage management object.      </td>
       <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        One device ID matches one cloud storage management object.      </td>
    </tr>
    <tr>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:300px;">         - (void)loadCloudData:      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">Load cloud storage data.</td>
        <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">         The callback returns the state. If the state is valid, you can query the cloud storage data. See ThingSmartCloudState for state details.        </td>
    </tr>
     <tr>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:300px;">         - (void)timeLineWithCloudDay:success:failure:      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">Query cloud-stored clips on the specified date.</td>
<td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">       Return an array of time data models ThingSmartCloudTimePieceModel for all video clips of the day.       </td>
     </tr>
     <tr>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:300px;">         - (void)queryAIDetectConfigSuccess:failure:      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">Query AI-based cloud storage settings on device.</td>
<td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
       <ul><li>isAiDevice: Support for AI-based detection. </li><li>switchState: Whether to enable AI-based detection. </li><li>aiItemList: The supported AI information.</li></ul>
       </td>
    </tr>
     <tr>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:300px;">         - (void)enableAIDetect:success:failure:      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">Enable/disable AI-based detection.</td>
<td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">       enable: Specifies whether to enable AI-enabled detection.       </td>
    </tr>
    <tr>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:300px;">         - (void)timeEventsWithCloudDay:offset:limit:aiCodes:success:failure:      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">Query cloud storage events.</td>
<td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">
       <ul><li>If aiCodes is empty, regular cloud storage events will be queried.</li><li>If aiCodes has a value, AI-based cloud storage events will be queried.</li></ul>
       </td>
    </tr>
    <tr>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:300px;">        - (int)playCloudVideoWithStartTime:endTime:isEvent:onResponse:onFinished:      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">Start playing the cloud-stored clip.</td>
<td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">       isEvent: Indicates whether this is a cloud storage event.       </td>
    </tr>
    <tr>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:300px;">        - (int)stopPlayCloudVideo      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">Stop playing the cloud-stored clip.</td>
<td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">-       </td>
    </tr>
     <tr>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:300px;">        - (void)destroy      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">Destroy resources.</td>
<td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">-       </td>
    </tr>
    <tr>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:220px;">      ThingSmartCloudManagerDelegate      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:300px;">         - (void)cloudManager:didReceivedFrame:videoFrameInfo:      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">The delegate callback for cloud-stored video data.</td>
<td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">      The default player has been set. To customize video rendering, you can set autoRender to NO and render the video with a callback. The frameBuffer contains the YUV data of the video frames.    </td>
    </tr>
  </tbody>
</table>

## Important notes

To enable subscription to the cloud storage service, the [Cloud Storage UI BizBundle](https://developer.tuya.com/en/docs/app-development/cloudservice?id=Ka8qf8lis6dz9) must be integrated. This component provides the H5 pages and order display features for the subscription.

## Core code

### Query cloud storage status

```objc
- (void)loadCloudData:(void(^)(ThingSmartCloudState state))complete;
```

### Query video clips within a specified period

```objc
- (void)timeLineWithCloudDay:(ThingSmartCloudDayModel *)cloudDay
                     success:(void(^)(NSArray<ThingSmartCloudTimePieceModel *> * timePieces))success
                     failure:(void(^)(NSError * error))failure;
```

### Start playing cloud-stored clips

```objc
- (void)playCloudVideoWithStartTime:(long)startTime
                            endTime:(long)endTime
                            isEvent:(BOOL)isEvent
                         onResponse:(void(^)(int errCode))responseCallback
                         onFinished:(void(^)(int errCode))finishedCallback;
```

### Stop playing cloud-stored clips

```objc
- (int)stopPlayCloudVideo;
```

### Example

```objc
// Initialize cloud storage management class
- (void)cloudstorageManagerInit {
    // Check if cloud storage is supported.
    BOOL isSupportCloudStorage = [ThingSmartCloudManager isSupportCloudStorage:self.devId];

    // Create a cloud storage management class
    _cloudManager = [[ThingSmartCloudManager alloc] initWithDeviceId:self.devId];
    [_cloudManager enableMute:NO success:nil failure:nil];
    _cloudManager.delegate = self;
}

// Check cloud storage activation status
- (void)queryCloudstroageState {
    __weak typeof(self) weakSelf = self;
    [self.cloudManager loadCloudData:^(ThingSmartCloudState state) {
        if (state == ThingSmartCloudStateValidData || state == ThingSmartCloudStateExpiredData) {
            weak_self.cloudStorageDays = weak_self.cloudManager.cloudDays;
            weak_self.selectedDay = weak_self.cloudManager.cloudDays.lastObject;
            if (state == ThingSmartCloudStateExpiredData) {
                // The cloud storage has expired. Prompt the user to subscribe.
            }
        } else {
            // Prompt the user to subscribe to cloud storage.
        }
  }];
}

// Get video clips
- (void)queryTimePieces {
    [self.cloudManager timeLineWithCloudDay:self.selectedDay success:^(NSArray<ThingSmartCloudTimePieceModel *> *timePieces) {
        // Succeeded
    } failure:^(NSError *error) {
        // Failed
    }];
}

// Play video clips
-(void)playVideoWithTimePiece:(ThingSmartCloudTimePieceModel *)timePiece {
    [self.cloudManager playCloudVideoWithStartTime:timePiece.startTime endTime:self.selectedDay.endTime isEvent:NO onResponse:^(int errCode) {
        if (errCode == 0) {
            // Succeeded
        }else {
            // Failed
        }
    } onFinished:^(int errCode) {
        // finished
        if (errCode != 0) {
            // Error
        }
    }];
}

// Play cloud storage event
- (void)playVideoEvent:(ThingSmartCloudTimeEventModel *)event {
    [self.cloudManager playCloudVideoWithStartTime:event.startTime endTime:self.selectedDay.endTime isEvent:YES onResponse:^(int errCode) {
        if (errCode == 0) {
            // Succeeded
        }else {
            // Failed
        }
    } onFinished:^(int errCode) {
        // finished
        if (errCode != 0) {
            // Error
        }
    }];
}

// Stop playing
- (void)stopPlayCloudVideo {
    [self.cloudManager stopPlayCloudVideo];
}

// Destroy
- (void)destroy {
    [self.cloudManage destroy];
}
```