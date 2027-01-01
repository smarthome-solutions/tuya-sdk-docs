# Audio and Video Features

# Audio and Video Features
The IPC SDK can provide a bunch of audio and video capabilities in addition to [live streaming](https://developer.tuya.com/en/docs/app-development/livestream?id=Ka6nuvynnjk7h) and [playing back footage on an SD card](https://developer.tuya.com/en/docs/app-development/playback?id=Ka6nuvyi69kwd). For example, record videos on a mobile phone, capture video screenshots, talk with IPCs in real time, and switch between definition modes.

## Local recording

During live streaming or record playback, the ongoing videos can be recorded on a mobile phone.

:::info
- During video recording, do not switch between video definition modes or turn on/off the audio channel and live video talk. Otherwise, the recording might fail. We recommend that you disable the settings of the video definition modes, audio channel switch, and live video talk during video recording.
- To save video footage to a system album, you must implement this feature on your own. Starting from Android 10, [scoped storage](https://developer.android.com/training/data-storage#scoped-storage) is applicable. This feature can be disabled for most of these versions but is required by Android 11. To store media files to a system album, the [`MediaStore`](https://developer.android.com/reference/android/provider/MediaStore?hl=zh-cn) API methods must be used.
- The video length might be less than the recording duration in certain conditions. For example, the video keeps freezing, or video frames are saved starting from the key frame next to the start point. The recording duration is provided for reference only.
:::

### Start video recording

:::info
Write permissions to the SD card are required to record videos.
:::

**API description**

```java
int startRecordLocalMp4(String folderPath, Context context, OperationDelegateCallBack callBack);
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| folderPath | The path in which videos are stored. |
| context | The context. |
| callBack | The callback. |

**Example**

```java
private IThingSmartCameraP2P mCameraP2P;

if (Constants.hasStoragePermission()) {
    String picPath = Environment.getExternalStorageDirectory().getAbsolutePath() + "/Camera/";
    File file = new File(picPath);
    if (!file.exists()) {
        file.mkdirs();
    }
    mCameraP2P.startRecordLocalMp4(picPath, CameraPanelActivity.this, new OperationDelegateCallBack() {
        @Override
        public void onSuccess(int sessionId, int requestId, String data) {
            isRecording = true;
            mHandler.sendEmptyMessage(MSG_VIDEO_RECORD_BEGIN);
        }

        @Override
        public void onFailure(int sessionId, int requestId, int errCode) {
            mHandler.sendEmptyMessage(MSG_VIDEO_RECORD_FAIL);
        }
    });
    recordStatue(true);
} else {
    Constants.requestPermission(CameraPanelActivity.this, Manifest.permission.WRITE_EXTERNAL_STORAGE, Constants.EXTERNAL_STORAGE_REQ_CODE, "open_storage");
}
```

### Stop video recording

**API description**

```java
int stopRecordLocalMp4(OperationDelegateCallBack callBack);
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| callBack | The callback. |

**Example**

```java
mCameraP2P.stopRecordLocalMp4(new OperationDelegateCallBack() {
    @Override
    public void onSuccess(int sessionId, int requestId, String data) {
        // The success callback.
    }

    @Override
    public void onFailure(int sessionId, int requestId, int errCode) {
        // The failure callback.
    }
});
```

## Take video screenshots

Capture screenshots of live video images and store them on the SD card of a mobile phone.

:::info
To save screenshots to a system album, you must implement this feature on your own. Starting from Android 10, [scoped storage](https://developer.android.com/training/data-storage#scoped-storage) is applicable. This feature can be disabled for most of these versions but is required by Android 11. To store media files to a system album, the [`MediaStore`](https://developer.android.com/reference/android/provider/MediaStore?hl=zh-cn) API methods must be used.
:::

**API description**

```java
int snapshot(String absoluteFilePath, Context context, OperationDelegateCallBack callBack);
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| absoluteFilePath | The path in which the screenshots are stored. |
| context | The context. |
| callBack | The callback. |

**Example**

```java
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.KITKAT) {
    String path = Environment.getExternalStorageDirectory().getAbsolutePath() + "/Camera/";
    File file = new File(path);
    if (!file.exists()) {
        file.mkdirs();
    }
    picPath = path;
}
mCameraP2P.snapshot(picPath, CameraPanelActivity.this, new OperationDelegateCallBack() {
    @Override
    public void onSuccess(int sessionId, int requestId, String data) {
     // The file path is returned by `data`.
        mHandler.sendMessage(MessageUtil.getMessage(MSG_SCREENSHOT, ARG1_OPERATE_SUCCESS, data));
    }

    @Override
    public void onFailure(int sessionId, int requestId, int errCode) {
        mHandler.sendMessage(MessageUtil.getMessage(MSG_SCREENSHOT, ARG1_OPERATE_FAIL));
    }
});
```

## Video screenshot (supports for config settings)  

Capture images from real-time video and save them to the mobile device, with support for `config` customization.  

**API description**  

This method is used for video screenshot.  

```java
void snapshotWithConfig(Context context, IPCSnapshotConfig config, OperationDelegateCallBack callBack);
```

**Parameters**  

| Parameter | Description |
| :--- | :--- |
| `context` | The context. |
| `config` | Screenshot configuration:<ul><li>`rotateMode`: Rotation angle enum. <br> `0`: 0°, `1`: 90°, `2`: 180°, `3`: 270°</li><li>`directory`: The folder path for saving screenshots.</li><li>`fileName`: The screenshot filename (defaults to current timestamp if not provided).</li><li>`saveToAlbum`: Whether to save to the system photo album.</li></ul> |
| `callBack` | The callback. |

**Examples**

```java
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.KITKAT) {
    String path = Environment.getExternalStorageDirectory().getAbsolutePath() + "/Camera/";
    File file = new File(path);
    if (!file.exists()) {
        file.mkdirs();
    }
    dir = path
}
IPCSnapshotConfig snapshotConfig = new IPCSnapshotConfig();
snapshotConfig.setDictionary(dir);
snapshotConfig.setSaveToAlbum(false);
camera.snapshotWithConfig(getContext(), snapshotConfig, new OperationDelegateCallBack() {
    @Override
    public void onSuccess(int sessionId, int requestId, String data) {
        // The data returns the file path.
    }

    @Override
    public void onFailure(int sessionId, int requestId, int errCode) {
        // Error handling.
    }
});
```


## Video sound

During live streaming or video playback, the audio channel can be enabled or disabled. By default, it is disabled.

### Mute or unmute video

**API description**

Mute or unmute the video sound.

```java
void setMute(int mute, OperationDelegateCallBack callBack);
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| mute | Audio mode <ul><li> `1`: Mute </li><li> `0`: Unmute </li></ul> |

**Example**

```java
mCameraP2P.setMute(1, new OperationDelegateCallBack() {
  @Override
  public void onSuccess(int sessionId, int requestId, String data) {
    // The operation result is returned by `data`.
    previewMute = Integer.valueOf(data);
  }

  @Override
  public void onFailure(int sessionId, int requestId, int errCode) {
  }
});
```

### Switch between speaker and earpiece

**API description**

Switch between the speaker and earpiece modes. This API method is not supported by P2P 1.0 devices.

```
void setLoudSpeakerStatus(boolean enable);
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| enable | <ul><li>`true`: Switch to the speaker mode.</li><li>`false`: Switch to the earpiece mode.</li></ul> |

## Custom audio effect

**API description**

Set up a custom audio effect.

```java
void setAudioEffect(@AudioEffect int type);
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| type | The audio effect type. |

**AudioEffect**

| **Enum value** |  **Description** |
| ---- | ---- |
| NONE | The original voice. |
| BOY | The voice of a boy. |
| UNCLE | The voice of an uncle. |
| ROBOT | The voice of a robot. |
| GIRL | The voice of a girl. |

## Live talk

After a P2P connection is created, the live video talk feature can be enabled to talk to an IP camera (IPC). Before the talk, the app must be granted access to the microphone of the mobile phone.

### Check support for live talk

- Check whether the device is only equipped with a [speaker](#Speaker). If so, the device supports one-way talk.
- If the device is equipped with both a speaker and a [pickup](#Pickup), video streams are audible, so the two-way talk is supported.

### Start video talk

Transmit audio data from the mobile phone to the IPC.

**Example**

```java
if (Constants.hasRecordPermission()) {
    mCameraP2P.startAudioTalk(new OperationDelegateCallBack() {
        @Override
        public void onSuccess(int sessionId, int requestId, String data) {
            isSpeaking = true;
            ToastUtil.shortToast(CameraPanelActivity.this, "start talk success");
        }

        @Override
        public void onFailure(int sessionId, int requestId, int errCode) {
            isSpeaking = false;
            ToastUtil.shortToast(CameraPanelActivity.this, "operation fail");

        }
    });
} else {
    Constants.requestPermission(CameraPanelActivity.this, Manifest.permission.RECORD_AUDIO, Constants.EXTERNAL_AUDIO_REQ_CODE, "open_recording");
}
```

### Stop video talk

Stop transmitting audio data from the mobile phone to the IPC.

**Example**

```java
mCameraP2P.stopAudioTalk(new OperationDelegateCallBack() {
    @Override
    public void onSuccess(int sessionId, int requestId, String data) {
        isSpeaking = false;
    }

    @Override
    public void onFailure(int sessionId, int requestId, int errCode) {
        isSpeaking = false;
    }
});
```

:::info
The video talk and video recording features are mutually exclusive. The former can only be enabled during video preview.
:::

### Two-way talk

During live streaming, the audio from the video is the human voices and ambient sounds collected by the IPC in real time. Turning on the audio channel between the app and the IPC enables a two-way talk.

:::info
IPCs without speakers or pickups do not support two-way talk.
:::

### One-way talk

The control of one-way talk is subject to your implementation.

- Mute the video when one-way talk starts.
- Unmute it when the talk ends.

## Definition modes

Users can switch between definitions during live streaming. Currently, only high definition (HD) and standard definition (SD) modes are supported. A few IPCs only support one of the modes.

:::info
This feature is only available during live streaming. Only one video definition mode is supported for storing footage on the SD card.

Audio-only mode requires device support.
:::

**Parameters**

| Parameter | Description |
| ---- | ---- |
| clarity | The video definition mode. <ul><li> `2`: SD </li><li> `4`: HD </li><li> `8`: Ultra HD </li><li> `0xFFFF`: Audio-only mode </li></ul> |

### Get definition mode

Request the definition mode of the videos sent from the IPC.

**Example**

```java
mCameraP2P.getVideoClarity(new OperationDelegateCallBack() {
    @Override
    public void onSuccess(int sessionId, int requestId, String data) {

    }

    @Override
    public void onFailure(int sessionId, int requestId, int errCode) {

    }

});

```

:::important
Invoke this function after `startPreview` is called to generate the preview images.
:::

### Set video definition

Set the definition mode of the videos sent from the IPC.

**Example**

```java
mCameraP2P.setVideoClarity(2, new OperationDelegateCallBack() {

    @Override

    public void onSuccess(int sessionId, int requestId, String data) {
        videoClarity = Integer.valueOf(data);
    }

    @Override

    public void onFailure(int sessionId, int requestId, int errCode) {
    }

});
```

## Raw stream data

The IPC SDK provides the callback that returns raw stream data, including the YUV data of video frames. YUV 420SP is used as the color encoding format.

### Register callback for receiving video frames

**API description**

To enable the callback for video frames, you must register a listener with `IThingSmartCameraP2P` in `AbsP2pCameraListener`. You only need to rewrite the callback as preferred.

```java
void registerP2PCameraListener(AbsP2pCameraListener listener);
```

### Callback of video YUV data (per frame)

**API description**

```java
public void onReceiveVideoFrameData(int sessionId, ByteBuffer y, ByteBuffer u, ByteBuffer v, ThingVideoFrameInfo videoFrameInfo, Object camera)
```

**Parameters**

| Parameter       | Description               |
| ----------------| ------------------------- |
| y  | The luma (Y′) information of video streams. |
| u  | The chroma (U) channel information of video streams. |
| v  | The chroma (V) channel information of video streams. |
| videoFrameInfo  | The frame information of video.   |

**`ThingVideoFrameInfo` data model**

| Parameter       | Description               |
| ----------------| ------------------------- |
| seiInfo         | The Supplemental Enhancement Information (SEI) of the video frame. |
| nWidth          | The width of video images.           |
| nHeight         | The height of video images.            |
| nFrameRate      | The frame rate of the video.               |
| nTimeStamp      | The timestamp.                 |

### Callback for video YUV data (per second)

**API description**

```java
public void onReceiveFrameYUVData(int sessionId, ByteBuffer y, ByteBuffer u, ByteBuffer v, int width, int height, int nFrameRate, int nIsKeyFrame, long timestamp, long nProgress, long nDuration, Object camera)
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| y | The luma (Y′) information of video streams. |
| u | The chroma (U) channel information of video streams. |
| v | The chroma (V) channel information of video streams. |
| width | The width of video images. |
| height | The height of video images. |
| nFrameRate | The frame rate of the video. |
| nIsKeyFrame | Indicates whether a keyframe or an I-frame is used. |
| timestamp | The timestamp. |
| nProgress | The video's time progress displayed in the Message Center module. |
| nDuration | The video duration displayed in the Message Center module. |

### Callback for P2P connection status

**API description**

```java
public void onSessionStatusChanged(Object camera, int sessionId, int sessionStatus)
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| sessionId | The ID of the P2P connection. |
| sessionStatus | The status of the P2P connection.<ul><li> `0`: The connection is created. </li><li> `-3`: The connection timed out. </li><li> `-12`: The connection is closed by the IPC. </li><li> `-13`: The connection is closed due to timeout. </li></ul> |

**Example**

```java
private IThingSmartCameraP2P mCameraP2P;

@Override
protected void onResume() {
    super.onResume();
    if (null != mCameraP2P) {
        // Registers a P2P listener.
         mCameraP2P.registerP2PCameraListener(p2pCameraListener);

    }
}

@Override
protected void onPause() {
    super.onPause();
    if (null != mCameraP2P) {
        // Unregisters a P2P listener.
        mCameraP2P.removeOnP2PCameraListener(p2pCameraListener);
    }
}

private AbsP2pCameraListener p2pCameraListener = new AbsP2pCameraListener() {
    @Override
            public void onSessionStatusChanged(Object o, int i, int i1) {
        super.onSessionStatusChanged(o, i, i1);
        // The callback for connection status changes.
    }
};
```

:::warn
Do not call other API methods in the callback thread of `onSessionStatusChanged`. Otherwise, a deadlock might occur.
:::

## Audio data

Audio data collected by the app can be further processed, such as voice changing. To implement this feature, the IPC SDK provides the callback that returns the audio data collected by the app. The collected audio data has been processed with echo cancellation. To enable the callback for audio data, you must register a listener with `IThingSmartCameraP2P`.

**API description**

Register the listener.

```
void registerSpeakerEchoProcessor(ISpeakerEchoProcessor processor);
```

**API description**

Destroy the listener.

```
void unregisterSpeakerEchoProcessor();
```

**API description**

Transmit the processed audio data to the IPC for playback.

```java
void sendAudioTalkData(byte[] outbuf, int length);
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| outbuf | The byte array of audio data. |
| length | The data length. |

**Example**

```java
mCameraP2P.registerSpeakerEchoProcessor(new ISpeakerEchoProcessor() {
    @Override
    public void receiveSpeakerEchoData(ByteBuffer pcm, int sampleRate) {
        // The pulse-code modulation (PCM) data that indicates the sampling rate.
    }
});
```

## Intelligent video analytics

If the IPC detects an object in motion during live streaming, the **intelligent video analytics (IVA)** feature allows the object to be framed automatically in white on the view.

To achieve this purpose, the IVA feature must be enabled for the IPC first. The device will then report the coordinates of the object along with the video frames. You can use the data point (DP) ID `198` (`ipc_object_outline`) to enable this feature. For more information about device control API methods, see [Device Control](https://developer.tuya.com/en/docs/app-development/andoird_device_control?id=Kaixh4pfm8f0y).

After IVA is enabled for the IPC, this feature must also be enabled for the IPC SDK during live streaming. This allows the SDK to frame the object in white on the view based on the received coordinates of the object.

### Enable IVA

**API description**

Enable or disable the IVA feature. This API method is usually called after `startPreview` for video previewing or `setVideoClarity` for definition settings.

```java
void setEnableIVA(boolean enableIVA);
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| enable | Specifies whether to enable IVA. |

### Configure IVA properties

You can configure the properties of IVA to control its style, such as the frame color, brush width, and flash frequency.

**API description**

Define the properties of IVA in the specified format of JSON strings based on the Supplemental Enhancement Information (SEI) reported by the device.

```java
void setSmartRectFeatures(String rectFeatures);
```

**Parameters**

`rectFeatures` is a JSON string in the following format:

```json
{
    "SmartRectFeature":[
        {
            "type":0,
            "index":0,
            "brushWidth":1,
            "flashFps":{
                "drawKeepFrames":2,
                "stopKeepFrames":2
            },
            "rgb":0xFF0000,
            "shape":0
        },
        {
            "type":0,
            "index":1,
            "brushWidth":2,
            "flashFps":{
                "drawKeepFrames":3,
                "stopKeepFrames":2
            },
            "rgb":0x00FF00,
            "shape":1
        }
    ]
}
```

| Parameter | Type | Description |
| ---- | ---- | ---- |
| SmartRectFeature | Array | (Required) The identifier in the fixed format of arrays to represent multiple frame settings. |
| type | Int | The type of frame. Valid values:<ul><li>  `0`: Smart bounding box (default)</li><li> `1`: Line crossing detection</li></ul> |
| index | Int | The index of the frame, corresponding to each ID in `od` of SEI. |
| shape | Int | The shape of the rectangular frame. Valid values:<ul><li> `0`: Closed rectangle </li><li> `1`: Four corners only</li></ul> |
| rgb | Int | The color of the rectangular frame, represented by the red-green-blue (RGB) color model. Value range: `0x000000` to `0xFFFFFF`. Default value: `0xFC4747`. |
| brushWidth | Int | The brush stroke of the rectangular frame. Valid values:<ul><li>`0`: Thin</li><li> `1`: Medium</li><li> `2`: Thick</li></ul> |
| flashFps | String | The flash frequency of the rectangular frame. Valid values:<ul><li> `drawKeepFrames`: The number of frames with drawing on.</li><li> `stopKeepFrames`: The number of frames with drawing off.</li></ul> |

**Define SEI protocol**

The protocol that governs communication with the device. The IPC SDK parses the data over SEI and implements IVA at the positions with the specified properties.

```json
{
    "AGTX":{
        "time":6885,
        "chn":0,
        "key":1,
        "iva":{
            "od":[
                {
                    "obj":{
                        "id":0,
                        "type":1,
                        "twinkle":1,
                        "rect":[
                            0,0,
                            25,25,
                            50,50,
                            80, 80,
                            100,100
                        ],
                        "vel":[0,10],
                        "cat":"PEDESTRIAN"
                    }
                },
                {
                    "obj":{
                        "id":1,
                        "type":1,
                        "twinkle":1,
                        "rect":[
                            0,0,
                            100,100
                        ],
                        "vel":[0,10],
                        "cat":"PEDESTRIAN"
                    }
                }
            ]
        }
    }
}
```

The following table describes the parsed parameters in `iva` reported by the device.

| Parameter | Description |
| ---- | ---- |
| id | The index of each frame. |
| type | The type of frame. Valid values:<ul><li> `0`: Closed rectangle </li><li> `1`: Four corners only</li></ul> |
| twinkle | The flash setting. Valid values:<ul><li> `0`: The frame is displayed, but flash is disabled.</li><li>`1`: The frame flashes at the frequency passed in.</li></ul> |
| rect | Each pair of numbers represents the coordinates of a point. All points are arranged in clockwise order. The SDK draws these points into a closed polygon. Two points are used to represent a rectangular box. |

:::info
The coordinates of the `rect` points in the SEI protocol are typically passed from the app to the device in the format of the [device control](https://developer.tuya.com/en/docs/app-development/andoird_device_control?id=Kaixh4pfm8f0y) data point (DP). Coordinate anchor data follows these rules:
- An even-numbered position represents the numerator of a percentage value on the horizontal (x) axis.
- An odd-numbered position represents the numerator of a percentage value on the vertical (y) axis.

   The maximum value is 100, and even and odd positions appear in pairs.
:::

## Video rendering

After video decoding, rendered images can be further processed by settings. For example, the following features are supported: stretching or scaling, horizontal or vertical mirroring, and rotation by 90, 180, or 270 degrees.

**API description**

```java
void setDeviceFeatures(String renderFeatures);
```

**Parameters**

`renderFeatures` is a JSON string in the following format:

```json
{
    "DecPostProcess":{
        "video":[
            {
                "restype":"4",
                "oldres":"944*1080",
                "newres":"1920*1080"
            },
            {
                "restype":"2",
                "oldres":"944*1080",
                "newres":"1920*1080"
            }
        ],
        "mirror":0,
        "rotation":2
    }
}
```

| Parameter | Description |
| ---- | ---- |
| DecPostProcess | (Required) The fixed identifier. |
| video | The array of video resolution settings.<ul><li> `restype`: The type of video resolution.</li><li> `oldres`: The size of the original video reported by the device.</li><li> `newres`: The expected size of the video after stretching or scaling.</li></ul> |
| mirror | The mirroring setting. Valid values:<ul><li>`0`: Unchanged. </li><li> `1`: Horizontal mirroring.</li><li>`2`: Vertical mirroring.</li></ul> |
| rotation | The angle of rotation. Valid values:<ul><li> `0`: No rotation.</li><li> `1`: Rotate 90 degrees.</li><li> `2`: Rotate 180 degrees.</li><li> `3`: Rotate 270 degrees.</li></ul> |

## Local video

Use the phone's camera features to perform tasks. For example, start/stop data collection, start/stop/pause/resume sending device data, and switch between the front and rear cameras.

### Turn on camera

Initialize the phone's camera and start capturing video.

:::info
You must invoke this method on the main thread and grant it `Manifest.permission.CAMERA`.
:::

**API description**

Turn on the phone's camera and return a Boolean value to indicate the operation result. Invoke a callback through `IRegistorIOTCListener#receiveLocalVideoFrame(int sessionId, ByteBuffer y, ByteBuffer u, ByteBuffer v, int width, int height)`.

```java
   @MainThread
   @RequiresPermission(Manifest.permission.CAMERA)
   boolean startVideoCapture();

   @MainThread
   @RequiresPermission(Manifest.permission.CAMERA)
   boolean startVideoCapture(int width, int height, int frameRate);
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| width | The width of the video. |
| height | The height of the video. |
| frameRate | The frame rate of the video. |

### Turn off camera

**API description**

Turn off the phone's camera.

```java
   void stopVideoCapture();
```

### Switch between cameras

Switch to the front or rear camera on the phone.

:::info
This method should be called on the main thread.
:::

**API description**

Switch between the front and rear cameras on the phone and return a Boolean value to indicate the operation result.

```java
boolean switchCamera();
```

### Local video stream

Based on [Live Streaming](https://developer.tuya.com/en/docs/app-development/livestream?id=Ka6nuvynnjk7h), create a player, implement the method `IRegistorIOTCListener#receiveLocalVideoFrame(int sessionId, ByteBuffer y, ByteBuffer u, ByteBuffer v, int width, int height)`, and bind with the P2P object to render local videos.

**Example**

The local camera player inherits the YUV player.

```java
public class LocalCameraMonitor extends YUVMonitorTextureView implements IRegistorIOTCListener {

    public LocalCameraMonitor(Context context) {
        this(context, null);
    }

    public LocalCameraMonitor(Context context, AttributeSet attrs) {
        super(context, attrs);
    }

    @Override
    public void receiveFrameYUVData(int sessionId, ByteBuffer y, ByteBuffer u, ByteBuffer v, ThingVideoFrameInfo videoFrameInfo, Object camera) {
    }

    @Override
    public void receiveLocalVideoFrame(int sessionId, ByteBuffer y, ByteBuffer u, ByteBuffer v, int width, int height) {
        updateFrameYUVData(y, u, v, width, height);
    }

    @Override
    public void receivePCMData(int sessionId, ByteBuffer pcm, ThingAudioFrameInfo audioFrameInfo, Object camera) {

    }

    @Override
    public void onSessionStatusChanged(Object camera, int sessionId, int sessionStatus) {

    }
}
```

### Start video talk

After a P2P connection is created,  start a video talk to send the local video to the device.

**API description**

```java
 void startVideoTalk(OperationDelegateCallBack callBack);
```

### Stop video talk

Stop a video call to disconnect the channel for transmitting local video to the device. This action does not terminate the P2P connection.

**API description**

```java
 void stopVideoTalk(OperationDelegateCallBack callBack);
```

### Pause video talk

Pause a video talk.

**API description**

```java
 void pauseVideoTalk(OperationDelegateCallBack callback);
```

### Resume video talk

Resume a video talk.

**API description**

```java
void resumeVideoTalk(OperationDelegateCallBack callback);
```

## Additional features

### Get bitrate

**API description**

```java
double getVideoBitRateKbps();
```

**Example**

```java
double rate = mCameraP2P.getVideoBitRateKbps();
```

### Set double-tap zoom

**API description**

Enable users to zoom in video views by double-tapping by default. You can also disable this feature.

```java
public void setCameraViewDoubleClickEnable(boolean enable);
```

**Example**

```java
ThingCameraView mVideoView = findViewById(R.id.camera_video_view);
mVideoView.setCameraViewDoubleClickEnable(false);
```

## Always On Video (AOV)

Tuya AOV camera solution adds many AOV recording features based on Tuya low-power camera solution. For example, enable or disable AOV recording mode, AOV mode switching, custom AOV frame rate, local AOV recording viewing, and innovative AOV cloud storage. Adopt AOV ultra-low frame rate technology to perform uninterrupted 24/7 recording, automatically wake up the device through event triggers, and ensure the long-term stable operation of the monitoring system.
The smart camera SDK is also extended based on the original features. You only need to add the following interfaces to implement the AOV solution.

:::info
To use the AOV solution, you must update your device SDK to v6.2.7 or later.
:::


### Memory card recording

#### Check support for AOV

You can use `DPCode` reporting to confirm whether the device supports the AOV feature.

**API description**

```java
void setSupportAov(boolean supportAov);
```

#### Register a listener for getting the playback clip type

The playback videos in the memory card are divided into standard video clips and AOV video clips. This method will be called when each video clip starts playing, and the callback will return the specific video clip type.

**API description**

```java
void registerSlicePlayStartListener(OperationDelegateCallBack callBack);
```

**Parameter description**

| Parameter | Description |
| ---- | ---- |
| callBack | The operation callback data. |

**Video clip type**

| Enumeration | Value | Description |
| ---- | ---- |---- |
| RECORD_SLICE_TYPE_NORMAL | 0 | Standard video recording |
| RECORD_SLICE_TYPE_AOV | 1 | AOV video recording |

**Example**

```java
mThingSmartCamera.registerSlicePlayStartListener(new OperationDelegateCallBack() {
                @Override
                public void onSuccess(int sessionId, int requestId, String data) {

                        try {
                            boolean isAOV = CameraConstant.RECORD_SLICE_TYPE_AOV == JSON.parseObject(String.valueOf(data)).getInteger("videoType");
                        } catch (Exception e) {
                            e.printStackTrace();
                        }
                }

                @Override
                public void onFailure(int sessionId, int requestId, int errCode) {

                }
            });
```

#### Remove the listener for getting the playback clip type

**API description**

```java
void unRegisterSlicePlayStartListener();
```


### Cloud storage recording

#### Register a listener for getting the clip type

The videos in the cloud storage are divided into standard video clips and AOV video clips. This method will be called when each video clip starts playing, and the callback will return the specific video clip type.

**API description**

```java
void registerSlicePlayStartListener(OperationDelegateCallBack callBack);
```

**Parameter description**

| Parameter | Description |
| ---- | ---- |
| callBack | The operation callback data. |

**Video clip type**

| Enumeration | Value | Description |
| ---- | ---- |---- |
| RECORD_SLICE_TYPE_NORMAL | 0 | Standard video recording |
| RECORD_SLICE_TYPE_AOV | 1 | AOV video recording |

**Example**

```java
mCloudCamera.registerSlicePlayStartListener(new OperationDelegateCallBack() {
                @Override
                public void onSuccess(int sessionId, int requestId, String data) {

                        try {
                            boolean isAOV = CameraConstant.RECORD_SLICE_TYPE_AOV == JSON.parseObject(String.valueOf(data)).getInteger("videoType");
                        } catch (Exception e) {
                            e.printStackTrace();
                        }
                }

                @Override
                public void onFailure(int sessionId, int requestId, int errCode) {

                }
            });
```

#### Remove the listener for getting the clip type

**API description**

```java
void unRegisterSlicePlayStartListener();
```

<a id="ICameraConfigInfo"></a>

## Device capabilities

### Get device capabilities

**API description**

`ICameraConfigInfo` is the device capability class that encapsulates multiple API methods to implement device features.

```java
ICameraConfigInfo getCameraConfig(String devId);
```

**Example**

```java
IThingIPCCore cameraInstance = ThingIPCSdk.getCameraInstance();
if (cameraInstance != null) {
    ICameraConfigInfo cameraConfig = cameraInstance.getCameraConfig(devId);
    if (cameraConfig != null) {
        int videoNum = cameraConfig.getVideoNum();
    }
}
```

### Get supported streams

**API description**

Request the streams supported by the device. If the value is `1`, the device only supports HD or SD. Device streams are obtained with the default definition mode.

```java
int getVideoNum();
```

### Get default definition

**API description**

Request the default definition of the device. If the device only supports one stream channel, it also supports only one definition mode.

```java
int getDefaultDefinition();
```

<a id="Speaker"></a>

### Check support for speaker

**API description**

Check whether the device is equipped with a speaker. If so, the device supports video talk.

```java
boolean isSupportSpeaker();
```

<a id="Pickup"></a>

### Check support for pickup

**API description**

Check whether the device is equipped with a pickup. If so, videos from the device are audible.

```java
boolean isSupportPickup();
```

### Get default video talk mode

**API description**

```java
int getDefaultTalkBackMode();
```

### Check support for switching between video talk modes

**API description**

Check whether users can switch between video talk modes. If so, the device supports both one-way and two-way video talk.

```java
boolean isSupportChangeTalkBackMode();
```

### Get raw P2P configurations

**API description**

Request the raw data of P2P configurations.

```java
String getRawDataJsonStr();
```

### Get play speed options

**API description**

```java
List<Integer> getSupportPlaySpeedList();
```

**Return value**

The following table lists the return values that are mapped to constants of `ThingIPCConstant`.

| Constant of `ThingIPCConstant` | Return value | Description |
| ---- | ---- | ---- |
| ThingIPCConstant.THING_SPEED_05TIMES | 0 | 0.5x |
| ThingIPCConstant.THING_SPEED_10TIMES | 1 | 1x |
| ThingIPCConstant.THING_SPEED_20TIMES | 3 | 2x |
| ThingIPCConstant.THING_SPEED_40TIMES | 7 | 4x |
| ThingIPCConstant.THING_SPEED_80TIMES | 8 | 8x |
| ThingIPCConstant.THING_SPEED_160TIMES | 9 | 16x |
| ThingIPCConstant.THING_SPEED_320TIMES | 10 | 32x |