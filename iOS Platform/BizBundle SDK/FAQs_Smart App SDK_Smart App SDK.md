# FAQs

# FAQs
## Version issues

### 1. Why cannot `Application Loader` be found in Xcode 11?

Starting Xcode 11, **Application Loader** is unavailable. Apple has launched a new tool to upload `.ipa` files. You can install the **Transporter** tool from App Store to upload `.ipa` files.

### 2. Why has an error occurred while running the command `pod install`?

CocoaPods 1.3.0 or later must be used. You can check the version by running `pod --version`.

### 3. The error message `CDN: trunk Repo update failed / trunk URL couldn't be downloaded` is returned when `pod install` is run. How do I deal with this problem?

By default, CocoaPods 1.8.0 uses the CDN Repo source. For more information, see [CocoaPods documentation](http://blog.cocoapods.org/CocoaPods-1.8.0-beta/).

If you cannot access the source due to network conditions, you can edit the `Podfile` and restore the source to `Master Repo`.

```diff
- source 'https://cdn.cocoapods.org/'
+ source 'https://github.com/CocoaPods/Specs.git'
```

### 4. For iOS 12, `[[ThingSmartActivator sharedInstance] currentWifiSSID]` cannot return a valid Wi-Fi service set identifier (SSID). How do I deal with this problem?

For Xcode 10, required permissions must be granted to return Wi-Fi information. Solution: Set **Access WiFi Information** to **ON** at **Xcode** > [Project Name] > **Targets** > [Target Name] > **Capabilities**.

![Access Wi-Fi Information](https://images.tuyacn.com/content-platform/hestia/163937794654ec2b3b794.png)

### 5. What is new in SDK permissions updated for iOS 13?

For more information, see [iOS Version Adaptation](https://developer.tuya.com/en/docs/app-development/ios-adaptation?id=Ka5cgmmf1b2vy).

### 6. After the SDK is updated to v2.8.0 or later, the app crashes during SDK initialization. How do I deal with this problem?

Starting SDK v2.8.0, the security image verification is required and `AppKey` and `AppSecret` are updated. For these SDK versions, if your app crashes and the error message `Terminating app due to uncaught exception 'start sdk error', reason: 'security image not found'` is returned, go to the Thing Developer Platform and generate the files required for SDK initialization. For more information, see [Preparation](https://developer.tuya.com/en/docs/app-development/preparation?id=Ka69nt983bhh5).

## SDK issues

### 1. The device does not report status after a control command is sent. How do I deal with this problem?

Check whether the data types of device data points (DPs) are correct. For example, a DP of Value type can be sent in the format of `@{@"2": @(25)}` rather than `@{@"2": @"25"}`.

### 2. How do I enable the debug mode and print the debug logs?

After SDK initialization, run the following code:

```objc
[[ThingSmartSDK sharedInstance] setDebugMode:YES];
```

### 3. A push certificate has been uploaded for an SDK-based app. Why cannot push notifications be received on the app?

1. Make sure that **Push Notification** is enabled in Xcode.
2. Log in to the [Thing Developer Platform](https://platform.tuya.com/oem/optional-sdk) and upload the push certificate.
3. Call the `didFinishLaunchingWithOptions` API method to initialize the `Push` method.
4. Log in to the **Thing Developer Platform** and go to the [Marketing push](https://platform.tuya.com/operation/pushManage) page.

For more information, see [Integrate with Push Notifications](https://developer.tuya.com/en/docs/app-development/push?id=Ka5srtq240glp).

### 4. Why does the SDK return English, rather than the mobile phone system language, as the local language?

The SDK returns a local language based on `[[NSBundle mainBundle] preferredLocalizations]`. You must configure the multilingual display settings in your project.

### 5. Does the SDK support control of infrared devices?

Currently, the SDK does not support control of infrared devices.

### 6. Multiple DPs are sent in the same device control command, but no device status is reported. How do I deal with this problem?

Before multiple DPs are sent, check whether a conflict might occur between these DPs. We recommend that you send DPs without a conflict in the same command. For example, to control a lighting device:

- The brightness and color temperature DPs can be combined.
- The switch, brightness, and color temperature DPs cannot be combined in the same command. Otherwise, this problem will occur.

### 7. If the Bluetooth feature is not required, can I remove the dependency on the Bluetooth module of the SDK to minimize the package size?

Yes, you can. In this case, only the device pairing and control features are required. Only the following dependencies are required:

```ruby
# Capabilities to manage homes, devices, rooms, and groups
pod 'ThingSmartDeviceKit',
# Capabilities of device pairing
pod 'ThingSmartActivatorKit',
```

You can reference the following modules as needed:

```ruby
# Bluetooth Low Energy (LE) capabilities
pod 'ThingSmartBLEKit',
# Capabilities of `sigMesh`
pod 'ThingSmartBLEMeshKit',
# Capabilities of smart scenes
pod 'ThingSmartSceneKit',
# Capabilities of scheduled tasks for devices and groups
pod 'ThingSmartTimerKit',
# Capabilities of Message Center
pod 'ThingSmartMessageKit',
# Capabilities of feedback
pod 'ThingSmartFeedbackKit',
```

## SDK running errors

### 1. The error message `Undefined symbols xxx` is returned during the integration with the SDK. How do I deal with this problem?

In most cases, this error is caused by inconsistent versions among different SDK components.

Make sure that each referenced library uses a consistent version number, in which the major and minor versions are the same. For example, v3.12.1 and v3.12.5 are consistent. If not, run `pod update` to update the version and recompile the code.

### 2. The error message `Error Domain=NSURLErrorDomain Code=-999 "Canceled"` is returned after an API method of the SDK is called. How do I deal with this problem?

Make sure that the object in the API request is a global variable, for example, `self.feedBack = [[ThingSmartFeedback alloc] init];`. Otherwise, it will be released earlier than expected.

### 3. How do I deal with a signature error?

Make sure that `bundleId`, `appKey`, `appSecret`, and the **security image** are consistent with those used on the [Thing Developer Platform](https://platform.tuya.com/oem/sdkList). Any mismatch will cause the authentication to be failed. For more information, see [Preparation](https://developer.tuya.com/en/docs/app-development/preparation?id=Ka69nt983bhh5).

### 4. The error message `library not found for -XXX` is returned during sample compilation. How do I deal with this problem?

Make sure that you have opened the project `.xcworkspace` rather than `.xcproject`.


### 5. Why has the error `Undefined symbols for architecture arm64` occurred when I used a Mac with M1 chip to compile my project for iOS?

**Error code sample**:

```objc
Undefined symbols for architecture arm64:
"OBJC_CLASS$ThingAudioEngine", referenced from:
objc-class-ref in ThingSpeechKit(ThingSpeechVADetector.o)
"OBJC_CLASS$ThingSceneIntent", referenced from:
objc-class-ref in ThingSiriShortcutModule(ThingSceneShortcutManager.o)
"OBJC_CLASS$_DWKWebView", referenced from:
objc-class-ref in ThingHybridContainer(ThingHybridContainerVC.o)
ld: symbol(s) not found for architecture arm64.
```

**Solution**:

Perform the following steps for troubleshooting:

1. Add the following code block to the Podfile:

    ```objc
    post_install do |installer|
        installer.pods_project.build_configurations.each do |config|
            config.build_settings["EXCLUDED_ARCHS[sdk=iphonesimulator*]"] = "arm64"
        end
    end
    ```

2. Open your project in Xcode, choose **Build Settings** > **Excluded Architectures**, and then add the option **Any iOS Simulator SDK** with the value `arm64`.

3. Run `pod install`.
## Limitations on home

The following table provides the limits on the number of homes and rooms that can be created. For more information, see the [FAQs in the Help Center](https://support.tuya.com/en/help/_detail/K9q79msw3accz).

| Item | Description | Upper limit |
| --- | --- | --- |
| The number of homes | The maximum number of homes that an app account can create | 20 |
| The number of home members | The maximum number of home members that can be added to a home | 20 |
| The number of rooms | The maximum number of rooms that can be created in a home | 20 |
| The number of devices in a room | The maximum number of devices that can be added to a room | 50 |
| The number of home invitations | The maximum number of home invitations that an app account can accept. | 20 |

## Expiration of home invitation

The invitation code for adding a member is valid for three days.

## Community

If you cannot find an answer to your question here, post your question in the [Tuya Developer Forum](https://www.tuyaos.com/viewforum.php?f=36).