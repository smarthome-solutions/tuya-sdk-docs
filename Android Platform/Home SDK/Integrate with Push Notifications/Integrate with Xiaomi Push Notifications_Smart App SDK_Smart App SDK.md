# Integrate with Xiaomi Push Notifications

# Integrate with Xiaomi Push Notifications
This topic describes how to integrate Xiaomi push notifications with your Android app.

## Configure the key information

Before you configure the key information to enable Xiaomi push notifications, you must apply for the Mi Push channel. For more information, see [Apply for Mi Push](https://developer.tuya.com/en/docs/iot/xiaomi-push?id=K96glwif365hf) in Chinese. Log in to the Tuya Developer Platform, click the app that you want to manage on the [SDK Development](https://platform.tuya.com/oem/optional-sdk) page, and then go to the **Push Certificates** tab of the app. Enter the key information for Mi Push in the **Xiaomi Channel** section.

![Xiaomi Channel](https://images.tuyacn.com/content-platform/hestia/1644226538e2b3e8fd622.png)

:::info
**The configurations must meet the following requirements**:
* The package name on the Mi Dev Platform is the same as the SDK app package name on the Tuya Developer Platform.
* The `tuya_common`, `tuya_doorbell`, `tuya_longbell`, and `tuya_shortbell` notification categories are created in the Xiaomi background.
:::

<img src="https://images.tuyacn.com/content-platform/hestia/16231380776b99a22a9b1.png" width="" >

## Integrate with Xiaomi SDK

Tuya Smart Life App SDK uses the `regId` method provided by Mi Push to implement push notifications. You must integrate and initialize the SDK of Mi Push. For more information, see [SDK Integration](https://dev.mi.com/console/doc/detail?pId=41#_1_3) in Chinese.

## Create a channel

Create the push channel to be used by Tuya Smart Life App SDK on Android Oreo. Example:

```java
// The channel ID.
public static final String[] channelIds = {
  "tuya_common",
  "tuya_shortbell",
  "tuya_longbell",
  "tuya_doorbell",
  "tuya_warnbell"
};
// channel name
public static final String[] channelNames = {
  context.getString(R.string.push_channel_common),
  context.getString(R.string.push_channel_shortbell),
  context.getString(R.string.push_channel_longbell),
  context.getString(R.string.push_channel_doorbell),
  context.getString(R.string.push_channel_warnbell)
};
// The custom sound files for the push channel.
public static final String[] channelSounds = {
  "android.resource://" + context.getPackageName() + "/" + R.raw.common,
  "android.resource://" + context.getPackageName() + "/" + R.raw.shortbell,
  "android.resource://" + context.getPackageName() + "/" + R.raw.longbell,
  "android.resource://" + context.getPackageName() + "/" + R.raw.doorbell,
  "android.resource://" + context.getPackageName() + "/" + R.raw.thing_warnbell
};
```

```java
for (int i = 0; i <channelIds.length; i++) {
  createNotificationChannel(channelIds[i], channelNames[i], importance, soundPath);
}
```

```java
@TargetApi(Build.VERSION_CODES.O)
private static void createNotificationChannel(String channelId, String channelName, int importance, String soundPath) {
    NotificationChannel channel = new NotificationChannel(channelId, channelName, importance);
    channel.setSound(Uri.parse(soundPath), Notification.AUDIO_ATTRIBUTES_DEFAULT);
    channel.setVibrationPattern(new long[]{
            300, 1000, 300, 1000
    });
    channel.canBypassDnd();
    channel.setBypassDnd(true);
    channel.setLockscreenVisibility(VISIBILITY_SECRET);
    NotificationManager notificationManager = (NotificationManager) MicroContext.getApplication().getSystemService(
            NOTIFICATION_SERVICE);
    notificationManager.createNotificationChannel(channel);
}
```

## Register `regId` to cloud

Get the register method from the class `extends PushMessageReceiver`.

```java
public static final String PUSH_PROVIDER_MI = "mi";

@Override
public void onCommandResult(Context context, MiPushCommandMessage message) {
    L.i(TAG, "onCommandResult: " + message.toString());

    String command = message.getCommand();
    List<String> arguments = message.getCommandArguments();
    String cmdArg1 = ((arguments != null && arguments.size() > 0) ? arguments.get(0) : null);
    if (MiPushClient.COMMAND_REGISTER.equals(command)) {
        if (message.getResultCode() == ErrorCode.SUCCESS) {
            mRegId = cmdArg1;
            Log.i(TAG, "mi push regid: " + mRegId);
            if (!TextUtils.isEmpty(mRegId)) {
                // Registers `regId` to the cloud and sends push notifications by `regId` from the cloud.
                ThingHomeSdk.getPushInstance().registerDevice(mRegId, PUSH_PROVIDER_MI, new IResultCallback() {
                    @Override
                    public void onError(String s, String s1) {
                        Log.e(TAG, "register device error: " + s + "  " + s1);
                    }

                    @Override
                    public void onSuccess() {
                        Log.d(TAG, "register device success");
                    }
                });
            } else {
                Log.e(TAG, "mRegId is empty!");
            }

        }
    } else{
        // TODO
    }
}
```

The smart device triggers push notifications and the message will be displayed on the notification bar.

## Parse custom data

When the user taps the notifications on the notification bar, the custom notifications are returned by `onNotificationMessageClicked` in `extends PushMessageReceiver` of Xiaomi SDK. The key of the returned data is `mi_link`.

```java
@Override
public void onNotificationMessageClicked(Context context, MiPushMessage message) {
  Log.i(TAG, "onNotificationMessageClicked: " + message.toString());
  String message = message.getExtra().get("mi_link");
  if (!TextUtils.isEmpty(message)) {
    // TODO
     Log.d(TAG, "mi_link: " + message);
  }
}
```