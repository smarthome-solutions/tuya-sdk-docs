# FAQ

# FAQ
## Version issues

### 1. Why cannot `Application Loader` be found in Xcode 11?

Starting Xcode 11, **Application Loader** is unavailable. Apple has launched a new tool to upload `.ipa` files. You can install the **Transporter** tool from App Store to upload `.ipa` files.

### 2. Why has an error occurred while running the command `pod install`?

- CocoaPods v1.3.0 or later must be used. You can check the version by running `pod --version`.

- If the prompt `Unable to find compatibility version string for object version` appears, it's because the version in the `project.pbxproj` file of the project created by Xcode is too high. CocoaPods, having ceased maintenance, only supports version 63. To resolve this issue, open the `YourProject.xcodeproj/project.pbxproj` file in your project and change `objectVersion = 70` to `objectVersion = 63`.

    Error message example:
    ```ruby
    /Library/Ruby/Gems/2.6.0/gems/xcodeproj-1.27.0/lib/xcodeproj/project.rb:85:in `initialize': [Xcodeproj] Unable to find compatibility version string for object version `70`. (ArgumentError)
    ```

- If you encounter integration errors with glog, it is due to compatibility issues with Xcode v16.3. The solution is to use the command `CURRENT_ARCH=arm64` pod install to execute the installation.

    Error message example:

    ```ruby
    /Users/aurusit/Library/Caches/CocoaPods/Pods/Release/glog/0.3.4-1de0b/missing: Unknown `--is-lightweight' option
    Try `/Users/aurusit/Library/Caches/CocoaPods/Pods/Release/glog/0.3.4-1de0b/missing --help' for more information
    ```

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

### 8. How to trim multilingual resources in ThingSmartBizCore?

**Background**: The `ThingSmartBizCore` component contains multilingual resources for various UI business bundles, and there are many locales. Apps that integrate the SDK often need only a subset of languages; bundling all of them unnecessarily increases the app size.

**Steps**:

1. Based on your project’s dependency resolution, check the `ThingSmartBizCore` version in the App’s `Podfile.lock`. In the Tuya open-source repository [ThingSmartBizCore (tuya-pod-specs)](https://github.com/tuya/tuya-pod-specs/tree/main/ThingSmartBizCore), open the subdirectory that matches that version and open `ThingSmartBizCore.podspec.json` inside it.
2. In that file, find the `source` field and download the specified **ZIP** package to your machine.
3. Unzip the ZIP to get the `ThingSmartBizCore` directory; place the `ThingSmartBizCore.podspec.json` file from the same version directory into this unzipped directory (alongside the local pod root so CocoaPods can read it).
4. In the unzipped directory, go to **`Assets/ThingSmartBizCore.bundle`** and remove unneeded language resources, keeping only the locales required by your business.
5. Update the app’s `Podfile` to use a local path dependency for `ThingSmartBizCore`, for example:

    ```ruby
    pod 'ThingSmartBizCore', :path => 'your-path/ThingSmartBizCore'
    ```

    Save the file, then run `pod install` to complete integration.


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

### 6. Xcode Compilation Error Sandbox: rsync(37019) deny(1) 

This error is caused by the user script sandboxing mechanism introduced in Xcode 14. The sandboxing mechanism restricts certain file operations, such as copying or moving files using rsync. When these operations attempt to access restricted paths, an "Operation not permitted" warning will appear. This is usually due to the new restrictions imposed by Xcode, especially when handling intermediate files of certain third-party libraries or frameworks.

To resolve this issue, navigate to **TARGETS** in Xcode, open **Build Settings**, search for **User Script Sandboxing**, and set it to NO. This will disable the sandboxing restrictions for user scripts.

Example error message:

```objc
rsync(37019): error: /Users/sunjiting/Test4/DerivedData/Test4/Build/Products/Debug-iphoneos/XCFrameworkIntermediates/ThingMbedtls/ThingMbedtls.framework/Info.plist: open (2) in /Users/sunjiting/Test4: Operation not permitted
ThingMbedtls.framework/ThingMbedtls
rsync(37020): error: mkstempat: 'ThingMbedtls.framework/.ThingMbedtls.5ktlDX4TOz': Operation not permitted
```