# Memory Card Recording

# Memory Card Recording

Users can view recorded footage from the smart camera's memory card on the app through the IPC SDK.

You need to do the following before starting playback:

1. Create an `IThingSmartCameraP2P` object and connect to the peer-to-peer (P2P) channel.

2. Once the P2P channel is established, users can search for video clips on the camera's memory card by time frame and play them.

3. During playback, users can access audio and video features like starting/stopping recording, screenshot, and muting sound. For more information, see [Audio and Video](https://developer.tuya.com/en/docs/app-development/avfunction?id=Ka6nuvucjujar).

    <img src="https://images.tuyacn.com/content-platform/hestia/16460180820d33ad4406e.png" style="zoom: 50%;" />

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
      <td rowspan="5" style="border: 1px solid #69696920; padding: 8px; min-width:280px;">
         <video width="280" controls loop>
               <source src="https://images.tuyacn.com/content-platform/hestia/1717057757ff69e89c23e.mp4" type="video/mp4" />
           </video>
      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:220px;">      IThingSmartCameraP2P      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:300px;">      queryRecordDaysByMonth      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">      Query the dates when recordings exist.      </td>
<td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">      Before playback, query the dates when recordings exist in the specified month and year.      </td>
    </tr>
    <tr>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:220px;">        IThingSmartCameraP2P      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:300px;">        queryRecordTimeSliceByDay      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        Query video clips on the specified date.      </td>
<td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">       After obtaining the dates when video clips exist, query the clips by date.      </td>
    </tr>
    <tr>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:220px;">      IThingSmartCameraP2P      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:300px;">         startPlayBack      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">Start playback.</td>
<td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        <a href="https://developer.tuya.com/en/docs/app-development/errorcode?id=Ka6nxw2k97l8a">Error codes</a></td>
    </tr>

<tr>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:220px;">      IThingSmartCameraP2P      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:300px;">         stopPlayBack      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">Stop playback.</td>
<td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">-</td>
    </tr>

<tr>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:220px;">      IThingSmartCameraP2P      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:300px;">         disconnect      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">Disconnect.</td>
<td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">When not in use, disconnect the P2P connection to free up resources.</td>
    </tr>
  </tbody>
</table>

## Important notes

It is recommended not to call other methods of the `IThingSmartCameraP2P` object within this object's callback, which may be asynchronously called. Otherwise, a deadlock might occur.

## Core code

### Query the dates when recordings exist

```java
void queryRecordDaysByMonth(int year, int month, OperationDelegateCallBack callBack);
```

### Query video clips by date

```java
void queryRecordTimeSliceByDay(int year, int month, int day, OperationDelegateCallBack callBack);
```

### Start playback

```java
void startPlayBack(int startTime, int stopTime, int playTime, OperationDelegateCallBack callBack, OperationDelegateCallBack finishCallBack);
```

### Stop playback

```java
void stopPlayBack(OperationDelegateCallBack callBack);
```

Java:

```java
// 1. Create IThingSmartCameraP2P
IThingSmartCameraP2P mCameraP2P = null;
IThingIPCCore cameraInstance = ThingIPCSdk.getCameraInstance();
if (cameraInstance != null) {
    mCameraP2P = cameraInstance.createCameraP2P(devId));
}
ThingCameraView mVideoView = findViewById(R.id.camera_video_view);
// 2. Set the callback for the view rendering container.
mVideoView.setViewCallback(new AbsVideoViewCallback() {
    @Override
    public void onCreated(Object view) {
        super.onCreated(view);
        // When the rendering view is constructed, bind it to IThingSmartCameraP2P.
        if (null != mCameraP2P){
            mCameraP2P.generateCameraView(view);
        }
    }
});
// 3. Construct the rendering view.
mVideoView.createVideoView(devId);
// 4. Register a listener for P2P.
AbsP2pCameraListener absP2pCameraListener = new AbsP2pCameraListener() {
    @Override
    public void onSessionStatusChanged(Object camera, int sessionId, int sessionStatus) {
            super.onSessionStatusChanged(camera, sessionId, sessionStatus);
            // When sessionStatus = -3 (timeout) or -105 (authentication failed), try reconnecting and avoid loop.
            }
};
if (null != mCameraP2P){
    mCameraP2P.registerP2PCameraListener(absP2pCameraListener);
}
// 5. Connect to P2P.
if (null != mCameraP2P){
mCameraP2P.connect(devId, new OperationDelegateCallBack() {
    @Override
    public void onSuccess(int sessionId, int requestId, String data) {
        // Connection successful. Send a message to the handler to return to the main thread and then initiate streaming.
    }

    @Override
    public void onFailure(int sessionId, int requestId, int errCode) {
        // Connection failed.
    }
});
}
// 6. Start playback.
if (null != mCameraP2P){
mCameraP2P.startPlayBack(timePieceBean.getStartTime(),
                         timePieceBean.getEndTime(),
                         timePieceBean.getStartTime(), new OperationDelegateCallBack() {
                           @Override
                           public void onSuccess(int sessionId, int requestId, String data){
                             isPlayback = true;
                           }

                           @Override
                           public void onFailure(int sessionId, int requestId, int errCode){
                             isPlayback = false;
                           }
                         }, new OperationDelegateCallBack() {
                           @Override
                           public void onSuccess(int sessionId, int requestId, String data){
                             isPlayback = false;
                           }

                           @Override
                           public void onFailure(int sessionId, int requestId, int errCode){
                             isPlayback = false;
                           }
                         });
}
// 7. Stop releasing P2P sessions when the page is closed or playback is not used.
@Override
public void onDestroy() {
    if (null != mCameraP2P) {
        // Stop playback when not needed.
        mCameraP2P.stopPlayBack(new OperationDelegateCallBack() {
  @Override
  public void onSuccess(int sessionId, int requestId, String data) {

  }

  @Override
  public void onFailure(int sessionId, int requestId, int errCode) {

  }
});
        mCameraP2P.disconnect(devId,null);
        mCameraP2P.removeOnP2PCameraListener(absP2pCameraListener);
        mCameraP2P.destroyP2P();
    }
}

```