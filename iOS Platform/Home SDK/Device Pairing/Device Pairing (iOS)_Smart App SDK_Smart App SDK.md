# Device Pairing (iOS)

# Device Pairing (iOS)
Tuya Smart Life App SDK empowers smart devices to be paired through routers or gateways. The typical pairing mode is Wi-Fi Easy Connect (EZ). In this mode, the SDK gets the pairing token from the cloud and enables the app to broadcast the pairing information. The router ID, password, and pairing token are published. Then, the smart device receives the pairing information and starts the activation process. The activated device is connected to both the app and the cloud. Now, you have kicked off your journey with smart control in the cloud.

> **Note**: Before you get started on the development of device pairing, you must get to know the basic logic of the Smart Life App SDK. Basic operations such as login and home creation are finished based on the SDK.

## Functional description

Device pairing supports the following features:

- Wi-Fi device pairing, including the following modes:
   - Wi-Fi EZ mode
   - Access point (AP) mode, also known as the hotspot mode
- Wired pairing
- Sub-device pairing
- Device paring in QR code mode
- Smart camera pairing in QR code mode
   > **Note**: This mode is only available to smart cameras. For more information, see [QR code mode](https://developer.tuya.com/en/docs/app-development/activitor?id=Ka5vox88n9csq#title-0-QR%20code%20mode).
- Lightning search and pairing
- HomeKit device pairing
- NB-IoT device pairing
- Bluetooth device pairing

   > **Note**: For more information about Bluetooth device pairing, see [Bluetooth Low Energy on iOS Platform](https://developer.tuya.com/en/docs/app-development/ble?id=Ka5vcxzbglphd).

## Terms

The following table lists specific terms and definitions that are used in this topic. For more information, see [Glossary](https://developer.tuya.com/en/docs/iot/terms?id=K914joq6tegj4).

| Term | Definition |
| ---- | ---- |
| Wi-Fi device | A smart device that uses a Tuya Wi-Fi module to connect to a router and interact with apps and the cloud. |
| Wi-Fi Easy Connect | Also known as the EZ mode. This pairing mode is implemented through the following steps:<ol><li>The app encapsulates the pairing data into the specified section of an IEEE 802.11 packet and sends the packet to the network.</li><li> The Wi-Fi module of a smart device runs in promiscuous mode and listens for and captures all packets over the network.</li><li> The Wi-Fi mode parses the packets that carry the pairing data from the app into the data format specified by the protocol.</li></ol> |
| AP pairing | Also known as the hotspot mode or access point (AP) mode. A mobile phone acts as a station (STA) and connects to the hotspot of a smart device. Then, both devices are paired to establish a socket connection between them and exchange data through the specified ports. |
| Smart camera pairing in QR code mode | A smart camera scans the QR code on the app to get the pairing data. |
| Wired device | A device that connects to a router over a wired network. For example, a wired device can be a Zigbee wired gateway or a wired camera. |
| Sub-device | A device that interacts with apps and the cloud through a gateway. For example, a Zigbee sub-device is such a device. |
| Zigbee | Zigbee is a short-range, simple, low-power, low-data-rate, cost-efficient, and two-way wireless communication technology. <br> It applies to short-range, low-power, and low-rate data transfers between various electronic devices, periodic data transfers, intermittent data transfers, and data transfers at a long interval. |
| Zigbee gateway | The device that integrates the coordinator with Wi-Fi features on a Zigbee network. The gateway is responsible to formulate the Zigbee network and store data. |
| Zigbee sub-device | A router or a terminal on a Zigbee network. Each Zigbee sub-device is responsible to forward data, or responds to terminal control commands. |

## Functional description

| Class name | Description | Scenario |
| :---- | :---- | :---- |
| ThingSmartActivator | Supports multiple pairing modes, such as Wi-Fi EZ mode, hotspot mode, wired pairing, and sub-device pairing. | This class is called in the main thread. |

## Version compatibility

### iOS 14

Starting from iOS 14, when users implement device pairing or control over a local area network (LAN), the **local network privacy setting** dialog box is triggered.

- The app can send data to the LAN only after users tap **OK**.
- Otherwise, if users tap **Don't Allow**, the app cannot access the LAN.

Currently, Apple does not provide APIs to process this privacy setting. We recommend that you guide users to allow the app to access LAN data when features that require LAN connection cannot work. Specifically, go to **Settings**, choose **Privacy** > **Local Network**, and then allow the app to access the LAN.

### iOS 13

Starting from iOS 13, if users do not allow the app to access location data, when the Wi-Fi feature is enabled, `[ThingSmartActivator currentWifiSSID]` cannot get a valid Wi-Fi service set identifier (SSID) or basic service set identifier (BSSID). In this case, iOS returns the following default values:

- SSID: `WLAN` or `Wi-Fi`. `WLAN` is returned for users in mainland China.
- BSSID: `00:00:00:00:00:00`.

<!--
**Wi-Fi 权限变化**，以下是 Apple 的官方邮件说明:

>  * *As we announced at WWDC19, we're making changes to further protect user privacy and prevent unauthorized location tracking. Starting with iOS 13, the CNCopyCurrentNetworkInfo API will no longer return valid Wi-Fi SSID and BSSID information. Instead, the information returned by default will be:*
> * *SSID: "Wi-Fi" or "WLAN" ("WLAN" will be returned for the China SKU)*
> * *BSSID: "00:00:00:00:00:00"*
-->

If the Wi-Fi feature cannot be used as expected, the following troubleshooting methods are recommended:

1. Check whether the app can access location data.
2. If the returned BSSID is `00:00:00:00:00:00`, it is the default system value. Then, you can guide users to manually enter the Wi-Fi name.

## Get the SSID of the connected Wi-Fi network

**API description**

```objc
/// Get the SSID of the current Wi-Fi asynchronously.
/// @see ThingSmartActivator::currentWifiSSID
/// @param success Called when the task finishes successfully. ThingSuccessString will be returned.
/// @param failure Called when the task is interrupted by an error.
+ (void)getSSID:(ThingSuccessString)success
        failure:(ThingFailureError)failure;
```

**Examples**

Objective-C:

```objc
[ThingSmartActivator getSSID:^(NSString *result) {

} failure:^(NSError *error) {

}];
```

Swift:

```swift
ThingSmartActivator.getSSID { (_: String?) in

} failure: { (Error) in

}
```

## Set the device's latitude and longitude information

If you need to set the device's latitude and longitude information, you must first update the user's current location. After the pairing is completed, the set latitude and longitude information will be synchronized to the device. Then, you can obtain the latitude and longitude information through the device model `ThingSmartDeviceModel` using the latitude and longitude properties.


**API description**

```objective-c
- (void)updateLatitude:(double)latitude longitude:(double)longitude;
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| latitude | The user's latitude. |
| longitude | The user's longitude. |

**Examples**

**Objective-C**

```objc
- (void)updateLocation {
  double latitude = 30.000;
  double longitude = 120.000;
  [[ThingSmartSDK sharedInstance] updateLatitude:latitude longitude:longitude];
}
```

**Swift**

```swift
func updateLocation() {
  ThingSmartSDK.sharedInstance()?.updateLatitude(latitude, longitude: longitude);
}
```