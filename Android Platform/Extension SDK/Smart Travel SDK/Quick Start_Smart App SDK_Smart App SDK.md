# Quick Start

# Quick Start
This tutorial will walk you through the basic features of a smart travel app, enabling you to kickstart the development process easily.
- [x] Unlock a vehicle using the app.
- [x] Unlock a vehicle automatically without launching the app.

## Quick start

You can go to GitHub and download the sample code. This tutorial is broken down into sections based on features, making it easy for you to quickly locate the code.

<p style="text-align:left">
    <a href="https://developer.tuya.com/en/docs/app-development/outdoor_sdk?id=Kbgr937xj16xq" target="_blank" id="copyPid" style="display:inline-block;padding:10px 18px;background:#409eff;color:#fff; text-decoration: none;border-radius: 4px;border: 1px solid #409eff;">App SDK Development</a>
    <a href="https://github.com/tuya/tuya-outdoor-android-sdk-sample-java" target="_blank" id="goGithub" style="display: inline-block; padding: 10px 18px 10px 36px; background: url(https://images.tuyacn.com/smart_res/iconfont-github.png) 14px center no-repeat #fff; color: #333; text-decoration: none; border-radius: 4px; border: 1px solid #ddd;">GitHub Sample</a>
</p>

### Preview

The UI is built using the API from the Smart Travel SDK.

<video width="246" controls loop>
               <source src="https://images.tuyacn.com/content-platform/hestia/1719283453b1beba90876.mov" type="video/mp4" />
 </video>
<video width="300" controls loop>
               <source src="https://images.tuyacn.com/content-platform/hestia/17192848211c49b5370db.mov" type="video/mp4" />
 </video>

### Preparation

Before starting, ensure you have the following prepared.

1. Create a Tuya Developer Platform account and an app, with the `AppKey` and `AppSecret` ready. For more information, see [Preparation](https://developer.tuya.com/en/docs/app-development/preparation?id=Ka69nt983bhh5).

   :::info
   The Smart Travel SDK depends on the **Smart Life App SDK**. Implement creating an account and adding a home before incorporating travel-specific features. For more information, see [Quick Start with Smart Life App SDK](https://developer.tuya.com/en/docs/app-development/tutorial-for-android-final?id=Kapicb0k79vrg).
   :::

2. Prepare a Tuya-enabled travel product. This tutorial demonstrates the process using a two-wheeler. Visit [TuyaGo](https://go.tuya.com/) to explore Tuya-enabled products.

3. Integrate the Smart Life App SDK and Smart Travel SDK into your project using CocoaPods. For more information, see [SDK Integration](https://developer.tuya.com/en/docs/app-development/smart-travel-sdk-integrated?id=Kdjvwtxldcwej).

### Device pairing

Tuya-enabled travel devices support pairing over Bluetooth or Cat.1. You can select the pairing mode that best suits your needs. For more information, see [Device Pairing](https://developer.tuya.com/en/docs/app-development/wifinetwork?id=Ka6ki8lbwu82c).

### DP control

Tuya-enabled devices are controlled through bidirectional communication regarding a range of data points (DPs). The Smart Travel SDK is built using the DP methods from `ThingSmartDevice`. It is recommended to use the following methods for controlling all travel-related DPs. If you are unfamiliar with the concept of DP, check out [Device Control](https://developer.tuya.com/en/docs/app-development/andoird_device_control?id=Kaixh4pfm8f0y) and [Product Functions](https://developer.tuya.com/en/docs/iot/define-product-features?id=K97vug7wgxpoq).

```java
public interface IThingDevice {
  /**
   * Distributed according to the specified channel sequence
   *
   * @param dps
   * @param orders
   * @param callback
   */
  void publishDps(String dps, String orders, IResultCallback callback);
}
```

Methods

```java
IThingDevice thingDevice = ThingHomeSdk.newDeviceInstance(deviceId)
thingDevice.publishDps(xx,xx,xx)
```

## Example of automatic unlocking

This example demonstrates how to use the basic APIs for automatic unlocking over Bluetooth. See [Automatic Unlocking](https://developer.tuya.com/en/docs/app-development/outdoor_sdk_inductive_unlock?id=Kcie0d5bwelfn) for details.

### Interaction

<video width="300" controls loop>
               <source src="https://images.tuyacn.com/content-platform/hestia/171928475021a448ae6f1.mov" type="video/mp4" />
 </video>

**Core methods**

| Class | Method | Description |
| ---- | ---- | ---- |
| IODBtInductiveUnlock | boolean isInductiveUnlockTurnOn(); | Get automatic unlocking on/off status |
| IODBtInductiveUnlock | void turnOnInductiveUnlock(InductiveUnlockCallback callback); | Enable automatic unlocking |
| IODBtInductiveUnlock | void turnOffInductiveUnlock(IResultCallback callback); | Disable automatic unlocking |

### Suggestions

Automatic unlocking requires a Bluetooth connection. Verify if the app has permission to access the phone's Bluetooth and the current connection status. If necessary, ask the user to enable it.

### Example

Check the pairing status for automatic unlocking:

```java
boolean isTurnOn = getInductiveUnlock().isInductiveUnlockTurnOn();
```

Enable automatic unlocking:

```java
getInductiveUnlock().turnOnInductiveUnlock(new InductiveUnlockCallback() {
        @Override
        public boolean interceptBluetoothPairing(String bluetoothName) {
          // Intercept pairing. The pairing mode varies by mobile phone, which may require manual operations. See the documentation for details.
          return super.interceptBluetoothPairing(bluetoothName);
        }

        @Override
        public void onError(String code, String error) {
          // Failed to enable.
        }

        @Override
        public void onSuccess() {
          // Enabled successfully.
        }
 });
```

Disable automatic unlocking:

```java
getInductiveUnlock().turnOffInductiveUnlock(new IResultCallback() {
      @Override
      public void onError(String code, String error) {
        // Failed to disable.
      }

      @Override
      public void onSuccess() {
        // Disabled successfully.
      }
  });
```