# Integrate with Huawei Push Notifications

# Integrate with Huawei Push Notifications
This topic describes how to integrate Huawei push notifications with your Android app.

## Configure key information

Before you configure the key information to enable Huawei push notifications, you must apply for the Huawei Push Kit channel. For more information, see [Apply for Huawei Push Kit](https://developer.tuya.com/en/docs/iot/huawei-push?id=K96glwztgpizb) in Chinese. Log in to the Tuya Developer Platform, click the app that you want to manage on the [SDK Development](https://platform.tuya.com/oem/optional-sdk) page, and then go to the **Push Certificates** tab of the app. Enter the key information for Huawei Push Kit in the **Huawei Channel** section.

![Huawei Channel](https://images.tuyacn.com/content-platform/hestia/16442266218a39950003f.png)

:::info
**The configurations must meet the following requirements**:
* The package name on the Huawei Developers platform is the same as the SDK app package name on the Tuya Developer Platform.
* The correct SHA256 certificate fingerprint has been configured on the Huawei Developers platform.
:::

<img src="https://images.tuyacn.com/content-platform/hestia/16231394193cd16730bfe.png" >

## Integrate with Huawei SDK

Tuya Smart App SDK uses the `token` method provided by Huawei Push Kit to implement push notifications. You must integrate and initialize the SDK of Huawei Push Kit. For more information, see [SDK Integration](https://developer.huawei.com/consumer/cn/doc/development/HMSCore-Guides/android-integrating-sdk-0000001050040084) in Chinese.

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

## Register `pushToken` to cloud

After Huawei SDK is integrated and initialized, you can get the [push token](https://developer.huawei.com/consumer/cn/doc/development/HMSCore-Guides/android-client-dev-0000001050042041#ZH-CN_TOPIC_0000001050042041__section876955375919) and register the `token` to the cloud.

```java
public static final String PUSH_PROVIDER_HUAWEI = "huawei";
String pushtoken = HmsInstanceId.getInstance(activity).getToken(appId, "HCM");
if (!TextUtils.isEmpty(pushtoken)) {
    Log.i(TAG, "get token:" + pushtoken);
    ThingHomeSdk.getPushInstance().registerDevice(pushtoken, PUSH_PROVIDER_HUAWEI, new IResultCallback() {
        @Override
        public void onError(String code, String error) {
            Log.e(TAG, "registerDevice error: " + code + "   " + error);
        }

        @Override
        public void onSuccess() {
            Log.i(TAG, "register push token success");
        }
    });
}
```

Apply the following configurations to the activity of the splash page, such as the splash `activity`:

```xml
<intent-filter>
  <action android:name="android.intent.action.VIEW" />
  <category android:name="android.intent.category.DEFAULT" />
  <category android:name="android.intent.category.BROWSABLE" />
  <data
        android:host="Package name"
        android:path="/deeplink"
        android:scheme="@string/tuya_jump_scheme" />
</intent-filter>
```

* **Package name**: the package name of your application.

* `tuya_jump_scheme`: the content of the channel identifier.

<img src="https://images.tuyacn.com/content-platform/hestia/164423052493e55e14c67.png" width="">

The smart device triggers push notifications and the message will be displayed on the notification bar.

## Parse custom data

When the user taps the notifications on the notification bar, the custom data is returned by `intent` of the `activity` that has `intent-filter` configured. The key of the returned data is `hw_link`.

```java
Intent intent = getIntent();
if (intent != null) {
    String message = intent.getStringExtra("hw_link");
    if (!TextUtils.isEmpty(pushLink)) {
       String decodeMessage = new String(Base64.decodeBase64(message.getBytes()));
       // TODO
    }
}
```

## FAQ

### Why cannot push notifications be received?

* Check whether the SHA256 certificate fingerprint has been configured as expected on the Huawei Developers platform and whether your application uses the same certificate fingerprint.
* Use the Huawei Developers platform to send a message and check whether the message can be received.
* For more information, see the documents of Huawei.