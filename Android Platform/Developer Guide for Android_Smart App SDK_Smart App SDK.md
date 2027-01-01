# Developer Guide for Android

# Developer Guide for Android
Tuya Smart Life App SDK for Android depends on Android 6.0 and later.

<p style="text-align:left"><a href="https://iot.tuya.com/oem/sdkList" target="_blank" id="copyPid" style="display:inline-block;padding:10px 18px;background:#409eff;color:#fff; text-decoration: none;border-radius: 4px;border: 1px solid #409eff;">
	Get AppKey and AppSecret</a>
<a href="https://github.com/tuya/tuya-home-android-sdk-sample-java" target="_blank" id="goGithub" style="display: inline-block; padding: 10px 18px 10px 36px; background: url(https://images.tuyacn.com/smart_res/iconfont-github.png) 14px center no-repeat #fff; color: #333; text-decoration: none; border-radius: 4px; border: 1px solid #ddd;">	Go to GitHub Repository</a>
</p>

## Functional description

The SDK supports the following features:

- User accounts: enables end-to-end user account management features. For example, register and log in with mobile phone numbers or email addresses, reset account passwords, and process session expiration. For more information, see [User Account Management](https://developer.tuya.com/en/docs/app-development/usermanage?id=Ka69qtzy9l8nc).
- Homes: allows users to manage homes and rooms, share homes, and implement other home features. For more information, see [Home Management](https://developer.tuya.com/en/docs/app-development/homemanage?id=Ka6kjkgere4ae).
- Devices: allows users to pair devices, control devices, report device status, manage groups, manage scheduled tasks, update firmware, and implement other device management and control features.

## Extension SDK

Extension SDKs include the [Smart Camera SDK](https://developer.tuya.com/en/docs/app-development/smart-ipc-sdk?id=Kdjvlq8i9jhi2), [Smart Lock SDK](https://developer.tuya.com/en/docs/app-development/smart-lock-sdk?id=Kdjvl28puletn), [Sweeper SDK](https://developer.tuya.com/en/docs/app-development/robot-vacuum-sdk?id=Kdjvls6dys26a), and [Smart Travel SDK](https://developer.tuya.com/en/docs/app-development/smart-travel-sdk?id=Kdjvlu1h33tpi). Based on the Smart Life App SDK service, these SDKs encapsulate specified functions for the vertical resources and facilitate the development of products in vertical fields. 

## UI BizBundle SDK

Tuya UI BizBundle for Android is a vertical service bundle that encompasses logic modules and UI pages. It enables efficient access to comprehensive service modules provided by Tuya and accelerates your development based on Tuya Smart Life App SDK. For more information, see [What is UI BizBundle SDK for Android?](https://developer.tuya.com/en/docs/app-development/introduction?id=Ka8qhzjygzfau)

## Sample SDK

Tuya provides open source Android samples for [Java](https://github.com/tuya/tuya-home-android-sdk-sample-java) and [Kotlin](https://github.com/tuya/tuya-home-android-sdk-sample-kotlin). You can build IoT apps with a few simple steps based on the samples. If problems arise during the development, you can set breakpoints in the sample code to fix the problems.