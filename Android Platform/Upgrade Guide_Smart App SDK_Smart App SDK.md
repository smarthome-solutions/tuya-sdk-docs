# Upgrade Guide

# Upgrade Guide
Tuya upgrades SmartLife App SDK and makes the latest version generally available. Based on the optimized business architecture, you can benefit from the neutral software development service and take your unique and proprietary application business to the next level. This topic describes how to upgrade your SDK from a legacy version to v5.x.x or above by using the automatic upgrade script.

## Applicability

If your SDK version is 3.x.x or 4.x.x and you need to upgrade to version 5.x.x or above, please follow the steps below to complete the migration.

## Procedure

1. Copy and paste the mapping table [thingMapping.json](https://github.com/tuya/tuya-home-android-sdk-sample-java/blob/main/homesdk-sample/app/thingMapping.json) and script [thingMapping.gradle](https://github.com/tuya/tuya-home-android-sdk-sample-java/blob/main/homesdk-sample/app/thingMapping.gradle) to the `app` module directory.
2. Choose `app` > `build.gradle` and reference the script `thingMapping.gradle`.

    ```yaml
    apply plugin: 'com.android.application'
    // References the script plug-in.
    apply from : "thingMapping.gradle"
    ```
3. Open the file `thingMapping.gradle`, find `replaceThing`, and then click the green triangle to start automatic modifications.

    <img src="https://images.tuyacn.com/content-platform/hestia/168050492385804c6690f.png" alt="" width="70%"/>
4. Go to [**Tuya Developer Platform** > **App SDK** > **SDK Development**](https://platform.tuya.com/oem/sdkList) > **Details page of your SDK-based app** > **Get SDK**, and get the latest key information, including AppKey and AppSecret.

    <img alt="DPs" src="https://images.tuyacn.com/content-platform/hestia/17549026329d849af3912.png" width="700">

5. Replace the key information in your project with the new one. For more information, see [Configure AppKey, AppSecret, and certificate signature](https://developer.tuya.com/en/docs/app-development/integrated?id=Ka69nt96cw0uj#title-6-Step%204%3A%20Configure%20AppKey%2C%20AppSecret%2C%20and%20certificate%20signature).

## Things to note

- If you have called non-open SDK methods by using reflection, you need to manually finish the required modifications.
- If you have called non-API entity classes or methods, you also need to manually finish the required modifications. Alternatively, you can put the name of this type of class or method in the mapping table `thingMapping.json` and rerun the script to implement automatic modifications.