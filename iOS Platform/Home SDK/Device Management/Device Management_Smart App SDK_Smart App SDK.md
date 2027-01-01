# Device Management

# Device Management
The SDK supports operations to manage devices after they are paired. For example, listen for changes in device status, rename devices, update device firmware, remove devices, and restore default settings.

Before performing device operations, ensure that you have successfully [retrieved devices and groups in a home](https://developer.tuya.com/docs/app-development/iOS_family?id=Kaixeor409hck#title-0-%E5%8A%9F%E8%83%BD%E8%AF%B4%E6%98%8E).

## Functional description

- The following table lists the classes for device management.

   | Class name | Description |
   | ---- | ---- |
   | ThingSmartDevice | The device management class. |
   | ThingSmartDeviceModel | The device data model class. |

- The following table describes the data model specified by `ThingSmartDeviceModel`.

   | Property | Type | Description |
   | ---- | ---- | ---- |
   | devId | NSString | The unique ID of a device. |
   | name | NSString | The name of a device. |
   | iconUrl | NSString | The URL of a device icon. |
   | isOnline | Boolean | Indicates whether a device is online. The device is online when it is connected to a Wi-Fi network, a local area network (LAN), or a Bluetooth network. |
   | isCloudOnline | Boolean | Indicates whether a device is connected to a Wi-Fi network. |
   | isLocalOnline | Boolean | Indicates whether a device is connected to a LAN. |
   | isShare | Boolean | Indicates whether a device is a shared device. |
   | dps | NSDictionary | The data points (DPs) of a device. |
   | dpCodes | NSDictionary | The DPs in the `code-value` format. |
   | schemaArray | NSArray | The schema array of DP rules. |
   | productId | NSString | The product ID (PID) of a device. |
   | capability | NSUInteger | The product capability of a device. |
   | deviceType | ThingSmartDeviceModelType | The type of device. |
   | supportGroup | Boolean | Indicates whether groups can be created. |
   | gwType | NSString | A value of `v` indicates a virtual device, and an empty value indicates a real device for pairing. |
   | pv | NSString | The protocol version of a device. A Wi-Fi protocol version or a Bluetooth protocol version are supported. |
   | lpv | NSString | The LAN protocol version of a device. By default, this parameter is empty. The value is specified after the device is connected to a LAN. |
   | latitude | NSString | The latitude of the home. |
   | longitude | NSString | The longitude of the home. |
   | localKey | NSString | The key that a device uses for communication. |
   | uuid | NSString | The universally unique identifier (UUID) of a device. |
   | homeId | LongLong | The ID of the home that a device belongs to. |
   | roomId | LongLong | The ID of the room that a device belongs to. |
   | upgrading | Boolean | Indicates whether an update is in progress. |
   | timezoneId | NSString | The time zone of a device. |
   | nodeId | NSString | The short URL of a device. This parameter is empty for non-sub-devices. Each sub-device of a gateway is assigned a unique short URL. |
   | parentId | NSString | The ID of a parent device. This parameter is empty for non-sub-devices. Sub-devices search for the gateway ID by this parameter. For Bluetooth mesh sub-devices, this parameter means the mesh ID or gateway ID. |
   | isMeshBleOnline | Boolean | Indicates whether a Bluetooth mesh device is connected to a LAN. |
   | devKey | NSString | The Bluetooth communication key for a standard Bluetooth mesh device. |
   | standard | Boolean | Indicates whether a device is a standard device. Standard DPs are available to standard devices. |
   | standSchemaModel | ThingSmartStandSchemaModel | The schema array of standard DP rules. |
   | activeTime | NSTimeInterval | The time when a device is activated. |
   | homeDisplayOrder | NSInteger | The serial number of a device. When a list of devices is returned for a home, the devices can be sorted by this parameter. |
   | sharedTime | LongLong | The time when a device is shared. |
   | accessType | NSInteger | The method that is used to connect devices:<ul><li>`0`: Tuya's DP</li><li>`1`: Matter</li><li>`2`: TuyaLink</li></ul> |
   | thingModel | ThingSmartThingModel | The things data model of the device. This parameter is required when `accessType` is set to `2`. <br />You can call `- getThingModelWithSuccess:failure:` or `+ getThingModelWithProductId:productVersion:success:failure:` to get the things data model. |
    | category | NSString | The device category code. For example, `dj` means light. For more information, see the [List of category code](https://developer.tuya.com/en/docs/iot/standarddescription?id=K9i5ql6waswzq#title-6-List%20of%20category%20code). |

## Initialize a device

Initializes the device control class by device ID.

- You must use `ThingSmartHome` to initialize a `home` instance and call `getHomeDetailWithSuccess:failure:` to get home details. The device is initialized only after home details are synchronized.

- An incorrect device ID might cause failed initialization. In this case, the device instance returns `nil`.

**API description**

```objc
/**
* Get ThingSmartDevice instance. If current user don't have this device, a nil will be return.
* Returns the device instance. If the current user does not have the device, `nil` is returned. *
*
* @param devId Device ID
* @return instance
*/
+ (nullable instancetype)deviceWithDeviceId:(NSString *)devId;
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| devId | The device ID. |

**Example**

```objc
ThingSmartDevice *device = [ThingSmartDevice deviceWithDeviceId:devId];
device.delegate = self;
```

<a id="ThingSmartDeviceDelegate"></a>

## Listen for a device delegate

After you implement the delegate protocol `ThingSmartDeviceDelegate`, you can process the callback of changes in device status and refresh the UI of the control panel on your app.

**Example**

Objective-C:

```objc
- (void)initDevice {
    self.device = [ThingSmartDevice deviceWithDeviceId:@"your_device_id"];
    self.device.delegate = self;
}

#pragma mark - ThingSmartDeviceDelegate

- (void)device:(ThingSmartDevice *)device dpsUpdate:(NSDictionary *)dps {
    // The UI is refreshed when device DPs are changed.
}

- (void)deviceInfoUpdate:(ThingSmartDevice *)device {
    // The current device data such as the device name and online or offline status is updated.
}

- (void)deviceRemoved:(ThingSmartDevice *)device {
    // The current device is removed.
}

- (void)device:(ThingSmartDevice *)device signal:(NSString *)signal {
    // The Wi-Fi signal strength.
}

- (void)device:(ThingSmartDevice *)device otaUpdateStatusChanged:(ThingSmartFirmwareUpgradeStatusModel *)statusModel {
    // The callback for the status and progress of the firmware update.
    // Recommended for use with `-startFirmwareUpgrade:`
}

- (void)device:(ThingSmartDevice *)device firmwareUpgradeProgress:(NSInteger)type progress:(double)progress {
    // The progress of the firmware update.
    // Will be deprecated and recommended for use with `-upgradeFirmware:success:failure:`.
}

- (void)device:(ThingSmartDevice *)device firmwareUpgradeStatusModel:(ThingSmartFirmwareUpgradeStatusModel *)upgradeStatusModel {
    // The callback for the device update status.
    // Will be deprecated and recommended for use with `-upgradeFirmware:success:failure:`.
}
```

Swift:

```swift
func initDevice() {
    device = ThingSmartDevice(deviceId: "your_device_id")
    device?.delegate = self
}

// MARK: - ThingSmartDeviceDelegate

func device(_ device: ThingSmartDevice?, dpsUpdate dps: [AnyHashable : Any]?) {
    // The UI is refreshed when device DPs are changed.
}

func deviceInfoUpdate(_ device: ThingSmartDevice?) {
    // The current device data such as the device name and online or offline status is updated.
}

func deviceRemoved(_ device: ThingSmartDevice?) {
    // The current device is removed.
}

func device(_ device: ThingSmartDevice?, signal: String?) {
    // The Wi-Fi signal strength.
}

func device(_ device: ThingSmartDevice?, otaUpdateStatusChanged statusModel: ThingSmartFirmwareUpgradeStatusModel) {
    // The callback for the status and progress of the firmware update. Generic firmware update and PID-specific firmware update are supported. Bluetooth Low Energy (LE) and Bluetooth mesh sub-devices can be updated in this way.
    // Recommended for use with `-startFirmwareUpgrade:`
    // For more information about OTA updates, see the documentation on firmware update.
}

func device(_ device: ThingSmartDevice?, firmwareUpgradeProgress type: Int, progress: Double) {
    // The progress of the generic firmware update. Bluetooth LE and Bluetooth mesh sub-devices are not involved.
    // Will be deprecated and recommended for use with `-upgradeFirmware:success:failure:`.
}

func device(_ device: ThingSmartDevice?, firmwareUpgradeStatusModel upgradeStatusModel: ThingSmartFirmwareUpgradeStatusModel?) {
    // The status of the generic firmware update. Bluetooth LE and Bluetooth mesh sub-devices are not involved.
    // Will be deprecated and recommended for use with `-upgradeFirmware:success:failure:`.
}
```

## Query device information

Queries the data of a single DP. The response is returned by the callback of the delegate `- (void)device:(ThingSmartDevice *)device dpsUpdate:(NSDictionary *)dps`.

:::important
- This API method applies to DPs that do not initiate data transmission. For example, query countdown information. For regular DP queries, we recommend that you call `ThingSmartDeviceModel.dps`.
- About the specific format, see the example.
:::


**Example**

Objective-C:

```objc
- (void)queryDP {
    // self.device = [ThingSmartDevice deviceWithDeviceId:@"your_device_id"];
    // Query the data of DPID 1.
    NSDictionary *queryDpInfo = @{
         @"1": [NSNull null]
    };
    [self.device publishDps:queryDpInfo mode:ThingDevicePublishModeAuto success:^{
        NSLog(@"query dp success");
    } failure:^(NSError *error) {
        NSLog(@"query dp failure: %@", error);
    }];
}
```

Swift:

```swift
func queryDP() {
    // self.device = [ThingSmartDevice deviceWithDeviceId:@"your_device_id"];
    // Query the data of DPID 1.
    let queryDpInfo = [
        "1": NSNull()
    ]
    device.publishDps(queryDpInfo, mode: ThingDevicePublishModeAuto, success: {
        print("query dp success")
    }, failure: { error in
        if let error = error {
            print("query dp failure: \(error)")
        }
    })
}
```

## Rename a device

**API description**

```objc
- (void)updateName:(NSString *)name success:(nullable ThingSuccessHandler)success failure:(nullable ThingFailureError)failure;
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| name | The device name. |
| success | The success callback. |
| failure | The failure callback. |

**Example**

Objective-C:

```objc
- (void)modifyDeviceName:(NSString *)name {
    // self.device = [ThingSmartDevice deviceWithDeviceId:@"your_device_id"];

    [self.device updateName:name success:^{
        NSLog(@"updateName success");
    } failure:^(NSError *error) {
        NSLog(@"updateName failure: %@", error);
    }];
}
```

Swift:

```swift
func modifyDeviceName(_ name: String) {
    device?.updateName(name, success: {
        print("updateName success")
    }, failure: { (error) in
        if let e = error {
            print("updateName failure: \(e)")
        }
    })
}
```

<a id="removal"></a>

## Remove a device

After a device is removed, it enters the state ready for pairing. <!-- Wi-Fi 设备 -->By default, the device enters the Wi-Fi Easy Connect (EZ) mode.

**API description**

```objc
- (void)remove:(nullable ThingSuccessHandler)success failure:(nullable ThingFailureError)failure;
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| success | The success callback. |
| failure | The failure callback. |

**Example**

Objective-C:

```objc
- (void)removeDevice {
    // self.device = [ThingSmartDevice deviceWithDeviceId:@"your_device_id"];

    [self.device remove:^{
        NSLog(@"remove success");
    } failure:^(NSError *error) {
        NSLog(@"remove failure: %@", error);
    }];
}
```

Swift:

```swift
func removeDevice() {
    device?.remove({
        print("remove success")
    }, failure: { (error) in
        if let e = error {
            print("remove failure: \(e)")
        }
    })
}
```

## Restore to factory defaults

After default settings are restored for a device, it enters the state ready for pairing. By default, the Wi-Fi device enters the Wi-Fi EZ mode. In this case, device data is cleared.

**API description**

```objc
- (void)resetFactory:(nullable ThingSuccessHandler)success failure:(nullable ThingFailureError)failure;
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| success | The success callback. |
| failure | The failure callback. |

**Example**

Objective-C:

```objc
- (void)removeDevice {
    // self.device = [ThingSmartDevice deviceWithDeviceId:@"your_device_id"];

    [self.device resetFactory:^{
        NSLog(@"reset success");
    } failure:^(NSError *error) {
        NSLog(@"reset failure: %@", error);
    }];
}
```

Swift:

```swift
func removeDevice() {
    device?.resetFactory({
        print("reset success")
    }, failure: { (error) in
        if let e = error {
            print("reset failure: \(e)")
        }
    })
}
```

## Query the Wi-Fi signal strength

After the Wi-Fi signal of a device is queried, the response is returned by the callback of the method `device:signal:` of `ThingSmartDeviceDelegate`.

**API description**

```objc
- (void)getWifiSignalStrengthWithSuccess:(nullable ThingSuccessHandler)success failure:(nullable ThingFailureError)failure;
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| success | The success callback. |
| failure | The failure callback. |

**Example**

Objective-C:

```objc
- (void)getWifiSignalStrength {
    // self.device = [ThingSmartDevice deviceWithDeviceId:@"your_device_id"];
    // self.device.delegate = self;

    [self.device getWifiSignalStrengthWithSuccess:^{
        NSLog(@"get wifi signal strength success");
    } failure:^(NSError *error) {
        NSLog(@"get wifi signal strength failure: %@", error);
    }];
}

#pragma mark - ThingSmartDeviceDelegate

- (void)device:(ThingSmartDevice *)device signal:(NSString *)signal {
    NSLog(@" signal : %@", signal);
}
```

Swift:

```swift
func getWifiSignalStrength() {
    self.device?.getWifiSignalStrength(success: {
        print("get wifi signal strength success")
    }, failure: { (error) in
        if let e = error {
            print("get wifi signal strength failure: \(e)")
        }
    })
}

// MARK: - ThingSmartDeviceDelegate
func device(_ device: ThingSmartDevice!, signal: String!) {
    print(" signal : \(signal)")
}
```

## Query a list of sub-devices for a gateway

Returns a list of sub-devices for a specific gateway.

**API description**

```objc
- (void)getSubDeviceListFromCloudWithSuccess:(nullable void (^)(NSArray <ThingSmartDeviceModel *> *subDeviceList))success failure:(nullable ThingFailureError)failure;
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| success | The success callback. A list of sub-devices for the gateway is returned. |
| failure | The failure callback. |

**Example**

Objective-C:

```objc
- (void)getSubDeviceList {
    // self.device = [ThingSmartDevice deviceWithDeviceId:@"your_device_id"];

    [self.device getSubDeviceListFromCloudWithSuccess:^(NSArray<ThingSmartDeviceModel *> *subDeviceList) {
        NSLog(@"get sub device list success");
    } failure:^(NSError *error) {
        NSLog(@"get sub device list failure: %@", error);
    }];
}
```

Swift:

```swift
func getSubDeviceList() {
    device?.getSubDeviceListFromCloud(success: { (subDeviceList) in
        print("get sub device list success")
    }, failure: { (error) in
        if let e = error {
            print("get sub device list failure: \(e)")
        }
    })
}
```

## Wake up low-power devices

For some low-power devices, it is necessary to wake them up before they can be controlled. You can use the following API to attempt to wake up the device.

:::important
The wake-up process for a low-power device takes some time (typically 3-5 seconds, though this can vary by device). It is recommended to call this method in advance at an appropriate time.
:::

**API description**

```objc
- (void)lowPowerDeviceAwakeWithTimeout:(NSInteger)timeout handler:(nullable void(^)(ThingSmartLowPowerAwakeRsp awakeRsp))handler;
```

**Parameters**

| Parameter | Description |
| --------- | ----------- |
| `timeout` | The timeout period. |
| `handler` | The callback that returns the wake-up result. |

**Enum definition**

`ThingSmartLowPowerAwakeRsp`

| Enum value | Description |
| --- | --- |
| `ThingSmartLowPowerAwakeRspUnsupport` | The wake-up feature is not supported (a wake-up packet will still be sent). |
| `ThingSmartLowPowerAwakeRspSuccess` | Wake-up was successful, or the device was already awake. |
| `ThingSmartLowPowerAwakeRspTimeout` | The wake-up attempt timed out. |

**Sample code**

Objective-C:

```objc
- (void)tryAwakeLowPowerDevice {
    // self.device = [ThingSmartDevice deviceWithDeviceId:@"your_device_id"];

    [self.device lowPowerDeviceAwakeWithTimeout:10 handler:^(ThingSmartLowPowerAwakeRsp awakeRsp) {
        NSLog(@"awake result: %i", awakeRsp);
    }];
}
```

Swift:

```swift
func tryAwakeLowPowerDevice() {
    device?.lowPowerDeviceAwakeWithTimeout(10, handler: { (awakeRsp) in
        print("awake result: \(awakeRsp)")
    })
}
```


## Export device information

In accordance with the requirements of the EU's Data Act, starting from September 12, 2025, IoT companies must support users in exporting device data and allow users to request data holders to share data with third parties within the EU. To meet this requirement, Tuya provides relevant API for device information export.

**API description**

```objc
    /**
    * Export user device list information.
    *
    * @param deviceIDs List of device IDs.
    * @param success Export success callback, returning device info
    * @param failure Export failure callback
    */
    - (void)exportDeviceDataForPrivacyWithDeviceIDs:(NSArray<NSString *> *)deviceIDs success:(void(^)(NSURL *fileURL))success failure:(void(^)(NSError *error))failure;
```

**Parameters**

| Parameter        | Description                                                         |
|-------------|-------------------------------------------------------------|
| deviceIDs   | Array of device IDs, representing the list of devices whose data needs to be exported.   |
| success     | Successful callback, returning device info.                            |
| failure     | Failed callback, returning error information when the export fails.                          |

An array of device information will be returned after a successful callback.

```json
[
    {
        "activeTime": 1698842659,
        "devId": "6c0c70209d00d999f7jhwy",
        "dps":
        [
            {
                "dpCode": "switch_1",
                "dpName": "Switch1",
                "dpStatus": "true"
            },
            {
                "dpCode": "switch_2",
                "dpName": "Switch2",
                "dpStatus": "true"
            }
        ],
        "firmwareVersion": "1.1.8",
        "ip": "172.10.10.235",
        "mac": "e82f126407d4",
        "name": "socket",
        "status": "offline"
    }
]
```

**Sample code**

Objective-C:

```objc
    - (void)exportDeviceData {
        NSArray *deviceIDs = @[@"device_id_1", @"device_id_2"];
        [self.device exportDeviceDataForPrivacyWithDeviceIDs:deviceIDs success:^(NSArray *devices) {
            NSLog(@Export succeeded.  %@", devices);
        } failure:^(NSError *error) {
            NSLog(@"Export failed: %@", error);
        }];
    }
```

Swift:

```swift
    func exportDeviceData() {
        let deviceIDs = ["device_id_1", "device_id_2"]
        device?.exportDeviceDataForPrivacy(withDeviceIDs: deviceIDs) { devices in
            print("Export succeeded. File URL: \(fileURL)")
        }, failure: { (error) in
            if let error = error {
                print("Export failed: \(error)")
            }
        })
    }
```

:::important
- When exporting device information, please adhere to the limit of exporting no more than 10 devices at a time to ensure the export operation is completed successfully.
- Please control the frequency of export operations, and ensure that there is an interval of at least 1 minute between each export to comply with the restriction requirements.
:::