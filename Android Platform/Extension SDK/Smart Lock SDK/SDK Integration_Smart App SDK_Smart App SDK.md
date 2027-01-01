# SDK Integration

# SDK Integration
## Before you start

The Smart Lock SDK serves your development as an extension of SmartLife App SDK. For more information, see [Preparation](https://developer.tuya.com/en/docs/app-development/preparation?id=Ka69nt983bhh5).

## Integrate with the SDK

### Add a dependency

Add the following dependency to the file `build.gradle` of `module`:

```groovy
dependencies {
    ...
   implementation 'com.thingclips.smart:thingsmart-lock-sdk:6.10.2'
}
```

### Add permissions

To scan and connect to Bluetooth devices, add the following permissions to `AndroidManifest.xml`. These permissions do not apply to non-Bluetooth devices.

```xml
<!-- Required. Allows applications to connect to paired bluetooth devices.  -->
<uses-permission android:name="android.permission.BLUETOOTH" />
<!-- Required. Allows applications to discover and pair bluetooth devices.  -->
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
<!-- Required.  Allows an app to scan bluetooth device.  -->
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<!-- Required.  Allows an app to scan bluetooth device.  -->
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<!--  Allows an app to use bluetooth low energy feature  -->
<uses-feature
android:name="android.hardware.bluetooth_le"
android:required="false" />
```

For more information about dynamic permissions, see Android's document [Request app permissions](https://developer.android.com/training/permissions/requesting#make-the-request).