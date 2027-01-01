# Live Streaming

# Live Streaming

Create an `IThingSmartCameraP2P` object to build a peer-to-peer (P2P) connection. Then, IP cameras (IPCs) capabilities can be implemented through the P2P connection, for example, live streaming, video screenshots, video recording, and live talk.

## How it works

<img src="https://images.tuyacn.com/content-platform/hestia/16461385564a67bf488e2.png"  style="zoom: 60%;" />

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
               <source src="https://images.tuyacn.com/content-platform/hestia/17168765971faf8e15639.mp4" type="video/mp4" />
           </video>
      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:220px;">      IThingIPCCore      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:300px;">      createCameraP2P      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">      Create a camera object.      </td>
<td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">      One device ID matches one camera object.      </td>
    </tr>
    <tr>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:220px;">        IThingSmartCameraP2P      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:300px;">        connect      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        Connect.      </td>
<td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">        When error -3 or -105 occurs, try reconnection. <br>For more information, see <a href="https://developer.tuya.com/en/docs/app-development/errorcode?id=Ka6nxw2k97l8a">        Error Codes      </a></td>
    </tr>
    <tr>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:220px;">      IThingSmartCameraP2P      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:300px;">         startPreview      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">Start streaming.</td>
<td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">On successful streaming callback, the VideoView starts playing.<br>       See <a href="https://developer.tuya.com/en/docs/app-development/errorcode?id=Ka6nxw2k97l8a">Error Codes</a>.</td>
    </tr>

<tr>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:220px;">      IThingSmartCameraP2P      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:300px;">         stopPreview      </td>
      <td style="border: 1px solid #69696920; padding: 8px; min-width:200px;">Stop streaming.</td>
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

### Connect

```java
void connect(String devId, OperationDelegateCallBack callBack);
```

### Start streaming

```java
void startPreview(int clarity, OperationDelegateCallBack callBack);
```

### Stop streaming

```java
int stopPreview(OperationDelegateCallBack callBack);
```

### Disconnect

```java
void destroyP2P();
```

Java:

```java
// 1. Create IThingSmartCameraP2P.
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
// 6. Start streaming.
if (null != mCameraP2P){
mCameraP2P.startPreview(new OperationDelegateCallBack() {
    @Override
    public void onSuccess(int sessionId, int requestId, String data) {
        // Live streaming starts successfully.
    }

    @Override
    public void onFailure(int sessionId, int requestId, int errCode) {
        // Failed to start live streaming.
    }
});
}
// 7. Stop releasing P2P sessions when the page is closed or streaming is not used.
@Override
public void onDestroy() {
    if (null != mCameraP2P) {
        // Stop streaming when not needed.
        mCameraP2P.stopPreview(null);

        mCameraP2P.disconnect(devId,null);
        mCameraP2P.removeOnP2PCameraListener(absP2pCameraListener);
        mCameraP2P.destroyP2P();
    }
}

```