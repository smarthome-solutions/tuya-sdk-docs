# Quick Start

# Quick Start

Smart locks use different protocols, such as **Bluetooth**, **Wi-Fi**, **Wi-Fi with camera**, and **Zigbee**. The Smart Lock SDK is built on top of the **Smart Life App SDK**. This tutorial walks you through a few steps to develop a mobile app with the SDK in an hour. You will learn how to implement the following features:

- Connect a smart lock through the app.
- Connect to and disconnect from a lock over Bluetooth.
- Unlock and lock the door.

You can go to GitHub and download the sample code. This tutorial is broken down into sections based on features, making it easy for you to quickly locate the code.


<p style="text-align:left">
    <a href="https://platform.tuya.com/oem/sdkList" target="_blank" id="copyPid" style="display:inline-block;padding:10px 18px;background:#409eff;color:#fff; text-decoration: none;border-radius: 4px;border: 1px solid #409eff;">App SDK Development</a>
    <a href="https://github.com/tuya/tuya-home-ios-sdk-sample-objc/tree/v5.x_lock" target="_blank" id="goGithub" style="display: inline-block; padding: 10px 18px 10px 36px; background: url(https://images.tuyacn.com/smart_res/iconfont-github.png) 14px center no-repeat #fff; color: #333; text-decoration: none; border-radius: 4px; border: 1px solid #ddd;">GitHub Sample</a>
</p>

## Preview

With this tutorial and some knowledge of panel development, you will be able to create an iOS app like this.

<video width="280" controls loop>
               <source src="https://images.tuyacn.com/content-platform/hestia/1718266667726152f41d8.MOV" type="video/mp4" />
 </video>

## Preparation

Before starting, ensure you have the following prepared.

1. Create a Tuya Developer Platform account and an app, with the `AppKey` and `AppSecret` ready. For more information, see [Preparation](https://developer.tuya.com/en/docs/app-development/preparation?id=Ka69nt983bhh5).

   :::info
   The Smart Lock SDK depends on the **Smart Life App SDK**. Implement creating an account and adding a home before incorporating lock-specific features. For more information, see [Quick Start with Smart Life App SDK](https://developer.tuya.com/en/docs/app-development/tutorial-for-ios-final?id=Kaohsbl43lxjb).
   :::

2. Prepare a Tuya-enabled lock. This tutorial demonstrates the process using a lock. Visit [TuyaGo](https://go.tuya.com/) to explore Tuya-enabled products.

3. Integrate the Smart Life App SDK and Smart Lock SDK into your project using CocoaPods. For more information, see [SDK Integration](https://developer.tuya.com/en/docs/app-development/Smart-Lock-SDK-integrated?id=Kdjvwduz53by1).

## Device pairing

Tuya-enabled smart locks support all pairing modes available in the Smart Life App SDK, including Wi-Fi access point (AP) mode and Bluetooth pairing. For more information, see [Device Pairing](https://developer.tuya.com/en/docs/app-development/activator?id=Ka5cgmlzpfig4).


## Connect to a Bluetooth lock

Before connecting, unlocking, or locking the Bluetooth lock, check the lock's Bluetooth connection status.

Query Bluetooth connection status

```ObjC
- (BOOL)isBLEConnected;

- (BOOL)isOnline;
```

Connect to a Bluetooth lock

```ObjC
- (void)autoConnect;
```

## Unlock and lock a Bluetooth lock

Unlock a Bluetooth lock

```ObjC
- (void)bleUnlock:(NSString *)lockUserId
          success:(ThingSuccessHandler)success
          failure:(ThingFailureError)failure;
```

Lock a Bluetooth lock

```ObjC
- (void)bleManualLock:(ThingSuccessHandler)success
              failure:(ThingFailureError)failure;
```

## Unlock a Wi-Fi lock

Unlock a Wi-Fi lock remotely

```ObjC
- (void)replyRemoteUnlock:(BOOL)open
                  success:(nullable ThingSuccessHandler)success
                  failure:(nullable ThingFailureError)failure;
```


## Next step

Review the [lock SDK documentation](https://developer.tuya.com/en/docs/app-development/lock?id=Ka5ztrwq96xht) to explore more features.