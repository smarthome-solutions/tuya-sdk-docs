# Quick Start with SmartLife App SDK for iOS

# Quick Start with SmartLife App SDK for iOS
SmartLife App SDK for iOS supports the comprehensive and flexible development of smart apps. This tutorial walks you through a few steps to get started with the SDK and develop a preferred smart app within two hours. You will learn how to implement the following features:

- [X] Register for an account of the app with a mobile phone number and log in to the app with the account.
- [X] Create a home for a logged-in account and view and modify details of the home.
- [X] Use a smart light as an example and pair the light with the app.
- [X] Use the app to switch on or off the light and adjust its brightness.

You can go to GitHub and download the sample code for the different features mentioned in this tutorial. Then, you can integrate the required sample code into your SDK development on the [Thing Developer Platform](https://platform.tuya.com/).

<p style="text-align:left">
    <a href="https://platform.tuya.com/oem/sdkList" target="_blank" id="copyPid" style="display:inline-block;padding:10px 18px;background:#409eff;color:#fff; text-decoration: none;border-radius: 4px;border: 1px solid #409eff;">App SDK Development</a>
    <a href="https://github.com/tuya/tuya-home-ios-sdk-sample-objc" target="_blank" id="goGithub" style="display: inline-block; padding: 10px 18px 10px 36px; background: url(https://images.tuyacn.com/smart_res/iconfont-github.png) 14px center no-repeat #fff; color: #333; text-decoration: none; border-radius: 4px; border: 1px solid #ddd;">GitHub Sample</a>
</p>

## Preview

This tutorial, along with specific panel development, helps you create the following sample app for iOS.

<p> <img src="https://images.tuyacn.com/rms-static/230898c0-decd-11eb-bb1c-dd1a7461f245-1625625820236.gif?tyName=Sample.gif" height = "400"  style='vertical-align:top; display:inline;'>   <img src="https://images.tuyacn.com/smart/docs/Light-change-by-mobile-iphone.gif" height = "400" style='vertical-align:middle; display:inline;'> </p>

## Preparation

Before you start, the following requirements must be met:

1. An account of the Tuya Developer Platform is registered, an app is built on the platform, and the values of `AppKey` and `AppSecret` of the SmartLife App SDK service are obtained. For more information, see [Preparation](https://developer.tuya.com/en/docs/app-development/preparation?id=Ka69nt983bhh5).
2. A `Powered by Thing` product, such as a smart light, is created. To get the product, visit [ThingGo](https://go.tuya.com/).
3. The SmartLife App SDK for iOS is integrated into your project with CocoaPods. For more information, see [Fast Integration](https://developer.tuya.com/en/docs/app-development/integrate-sdk?id=Ka5d52ewngdoi).

<!--    :::info
    如果您在集成 SDK 后，使用模拟器编译报错，请参考 [环境报错排查](#troubleshooting)。
    :::
-->

## Step 1: Register a user account

In this section, only registration and login with a mobile phone number are described. The SDK also supports registration and login with email addresses, third-party accounts, and anonymous accounts. For more information, see [User Account Management (iOS)](https://developer.tuya.com/en/docs/app-development/user?id=Ka5cgmm97jlt2).

To implement registration, you must:

- Set the `countryCode` parameter to specify the country code. This way, the data center closest to the users' location can be selected to serve workloads in the cloud. For example, `countryCode` for America is `1` and that for mainland China is `86`. For more information, see [Cloud Services](https://developer.tuya.com/en/docs/iot/tuya-smart-cloud-platform-overview?id=K914joiyhhf7r#title-6-%E9%80%8F%E6%9E%90%E6%B6%82%E9%B8%A6%E4%BA%91)
    :::info
   The data in different data centers is isolated from each other. Therefore, an account that is registered in **America (1)** cannot be used in **mainland China (86)**. Otherwise, an error message is returned to indicate that the account does not exist.
    :::
- Frequently call the `ThingSmartUser` object. This object is a singleton that stores all data of the current user, including login and registration methods. For more information, see [User Account Management (iOS)](https://developer.tuya.com/en/docs/app-development/user?id=Ka5cgmm97jlt2#title-0-%E7%94%A8%E6%88%B7%E6%95%B0%E6%8D%AE%E6%A8%A1%E5%9E%8B).

### Query areas for the verification code service

To strengthen data security, Tuya has optimized the verification code service and placed limits on accounts. The verification code service is available only in limited areas. We recommend that you query the areas in which the verification code service is enabled on the Tuya Developer Platform for your account.

```ObjC
[[ThingSmartUser sharedInstance] getWhiteListWhoCanSendMobileCodeSuccess:^(NSString *regions) {

} failure:^(NSError *error) {

}];
```

The return value of `regions` indicates one or more countries or areas that are separated with commas `(,)`. For example, `86,01` can be returned. For more information, see [Global deployment](https://developer.tuya.com/en/docs/iot/tuya-smart-cloud-platform-overview?id=K914joiyhhf7r#title-0-Global%20deployment).

:::info
Currently, the verification code service is activated by default in mainland China. If you want to launch your application in other countries or areas, you must verify that the verification code service is available in a specific country or area and contact your account manager of Tuya or [submit a ticket](https://service.console.tuya.com/8/2/list?source=content_feedback) to activate the service.
:::

<a id="obtainVerification"></a>

### Get a verification code to register with a mobile phone number

Registration with a mobile phone number is similar to other common registration methods. To proceed with the registration, users must get a verification code. You can use the same API method to send verification codes to an account that might be registered with a mobile phone number or an email address. The verification codes are required in multiple operations. For example, register an account, modify a password, log in to the app, or complete account information.

<!-- 在智能家居 App SDK 最新版本中，邮箱注册原有的发送验证码接口 `sendVerifyCodeByRegisterEmail:` 已经废弃。涂鸦将发送验证码的接口重新整合，现在，-->

```ObjC
NSString * region = [[ThingSmartUser sharedInstance] getDefaultRegionWithCountryCode:countryCode];

[[ThingSmartUser sharedInstance] sendVerifyCodeWithUserName:userName // The phone number or email address.
                                            region:region
                                                 countryCode:countryCode // NSString, like `86` or `01`.
                                                           type:1     // The type of verification code. Set the value to `1` to mean the registration verification code.
                                            success:^{
                                                      // The request is successful.
                                            } failure:^(NSError *error) {
                                                 // The request failed.
                                                 // The error message is returned by `error.localizedDescription`.
    }];
```

:::info
The `type` parameter must be set to `1`. Otherwise, the registration failed.
:::

### Register an account with a mobile phone number

To register an account with a mobile phone number, users must provide the country code, mobile phone number, password, and the returned verification code. For more information, see [Register with the mobile phone number and password](https://developer.tuya.com/en/docs/app-development/iOS-user-phonelogin?id=Kaixrrhmyknwt#title-1-Register%20with%20the%20mobile%20phone%20number%20and%20password).

```ObjC
[[ThingSmartUser sharedInstance] registerByPhone:countryCode // The country code, like `86` or `1`.
                            phoneNumber:phone
                                password:password
                                            code:code  // The verification code.
                                success:^{

                                        // The registration request is successful.

                                } failure:^(NSError *error) {

                              // The registration failed.
                                  // The error message is returned by `error.localizedDescription`.
                                        }

];
```

### Log in to the app with a mobile phone number

After users register an account with mobile phone numbers, they can log in to the app with their mobile phone numbers. For more information, see [Login with phone number and password](https://developer.tuya.com/en/docs/app-development/iOS-user-phonelogin?id=Kaixrrhmyknwt#title-4-Log%20in%20to%20app%20with%20phone%20number%20and%20password).

```ObjC
[[ThingSmartUser sharedInstance] loginByPhone:countryCode
                            phoneNumber:phone
                            password:password
                                success:^{

                                   // The login request is successful.

                            } failure:^(NSError *error) {

                                   // The login failed.

    }];
```

## Step 2: Create and manage homes

The SmartLife App SDK helps you implement smart scenes for specific homes. This allows users to add, edit, and remove smart devices based on homes. You can also listen for device status changes in the homes. Users create an unlimited number of homes for each user account. One or more rooms or home members can be added and managed for a specific home.

In this section, the objects `ThingSmartHomeModel` and `ThingSmartHome` are frequently called.

| Object | Description |
|----|----|
| ThingSmartHomeModel | Stores basic information of a home, such as the ID, name, and location. |
| ThingSmartHome | Stores data of all features that are supported by a home. For example, a single home and the home members and rooms of the home can be managed with this object. `ThingSmartHome` must be initialized with the correct value of `homeId`. |

:::important
Make sure that `ThingSmartHome` in `ViewController` or other objects is declared as a global variable (@property). Otherwise, a temporary variable of `ThingSmartHome` might be released during initialization due to the scope limit, and thus `nil` is returned.
:::

### Create homes

Users can create one or more homes for each logged-in account. Then, rooms, members, and devices can be managed based on the homes. To create a home, call the API method [addHomeWithName](https://developer.tuya.com/en/docs/app-development/iOS_family?id=Kaixeor409hck#title-1-Create%20a%20home) in `ThingSmartHomeManager`.

```ObjC
[self.homeManager addHomeWithName:name
                  geoName:city
                  rooms:@[@""]  // we could add rooms after creating the home , so pass a null list firstly .
                  latitude:self.latitude
                  longitude:self.longitude
                  success:^(long long result) {

                                              // Added successfully. The value of `homeID` is returned.

                  } failure:^(NSError *error) {

                                                // Failed to add a home.

                  }];
```

### Query a list of homes

You can get a list of homes for a logged-in account. If no home is created for the account, an **empty array** is returned.

```ObjC
    // Returns a list of homes and refreshes the TableView.
    [self.homeManager getHomeListWithSuccess:^(NSArray<ThingSmartHomeModel *> *homes) {
      // The request is successful and the UI is refreshed.
      //  [self.tableView reloadData];
    } failure:^(NSError *error) {

        // The request failed.

    }];
```

### Best practices

After a home is created, subsequent operations are implemented based on the home. For example, rooms, members, and device pairing can be managed for the home. Therefore, we recommend that you store the home data as a global variable for the app. You can locally switch the current home as needed. The Tuya Developer Platform does not record this change. In the sample code for this tutorial, the first home in the list is specified as the current home by default.

```ObjC
+ (ThingSmartHomeModel *)getCurrentHome {

    NSUserDefaults *defaults = [NSUserDefaults standardUserDefaults];
    if (![defaults valueForKey:@"CurrentHome"]) {
        return nil;
    }

    long long homeId = [[defaults valueForKey:@"CurrentHome"] longLongValue];

    if (![ThingSmartHome homeWithHomeId:homeId]) {
        return nil;
    }

    return [ThingSmartHome homeWithHomeId:homeId].homeModel;
}

+ (void)setCurrentHome:(ThingSmartHomeModel *)homeModel {

    NSUserDefaults *defaults = [NSUserDefaults standardUserDefaults];
    [defaults setValue:[NSString stringWithFormat:@"%lld", homeModel.homeId] forKey:@"CurrentHome"];

}
```

The preceding code block allows you to simplify the following home operations:

- Query a list of homes:

    ```ObjC
    self.home = [ThingSmartHome homeWithHomeId:[ThingHome getCurrentHome].homeId];
    ```

- Set a home ID:

    ```ObjC
    [ThingHome setCurrentHome:xxx];
    ```

## Step 3: Pair devices

After users pair a device with the app, the device is connected and registered to the cloud and can communicate with the cloud. The SmartLife App SDK empowers smart devices to be paired in multiple pairing modes. For example, they can be paired over Wi-Fi and Bluetooth. For more information, see [Device Pairing (iOS)](https://developer.tuya.com/en/docs/app-development/activator?id=Ka5cgmlzpfig4) and [Bluetooth LE on iOS](https://developer.tuya.com/en/docs/app-development/ble?id=Ka5vcxzbglphd).

### Pairing modes

In this section, the Wi-Fi pairing modes are used as an example to describe how to integrate the SDK and register a device to the cloud.

Wi-Fi pairing modes include: [Wi-Fi Easy Connect (EZ)](https://developer.tuya.com/en/docs/app-development/iOS-network-ez?id=Kaixvcn8gy8o0), [Access Point (AP)](https://developer.tuya.com/en/docs/app-development/iOS-network-host?id=Kaixw35qn5d1l), and QR code. In the later versions of the SmartLife App SDK for iOS, we recommend that you use the **AP** mode instead of the **Wi-Fi EZ** mode. The former trumps the latter when it comes to the following aspects:

- Compared with the Wi-Fi EZ mode, the AP mode results in a higher success rate, optimal reliability, and fewer compatibility requirements for mobile phones and routers.
- The app built with Xcode 12.5 cannot send the EZ pairing data packets from iPhone that runs iOS 14.5 or later. In this case, the permission **com.apple.developer.networking.multicast** must be enabled for the app. This permission must be approved by Apple before it can be enabled. As a temporary solution, you can use an earlier Xcode version, but the AP mode is still recommended.

### Get the pairing token

Before the AP pairing process, the SDK must [get a pairing token](https://developer.tuya.com/en/docs/app-development/iOS-network-host?id=Kaixw35qn5d1l#title-0-Get%20token) from the cloud in the networked state. The token is valid for 10 minutes and expires immediately after the device is paired. A new token must be generated if the device needs to be paired again. To get a token, the current value of `homeId` must be provided. Therefore, during this process, the account must be in the logged-in state and at least one home is created for the account.

```ObjC
[[ThingSmartActivator sharedInstance] getTokenWithHomeId:homeId
                                                success:^(NSString *token) {
                                            //  NSLog(@"getToken success: %@", token);
                                                                               // You can start ConfigWiFi now.
                                          } failure:^(NSError *error) {
                                         //NSLog(@"getToken failure: %@", error.localizedDescription);
                                         }
];
```

### Compatibility with iOS

**iOS 14**

Starting from iOS 14, when users implement device pairing or control over a local area network (LAN), the **local network privacy setting** dialog box is triggered.

- The app can send data to the LAN only after users tap **OK**.
- Otherwise, if users tap **Don't Allow**, the app cannot access the LAN.

Currently, Apple does not provide APIs to process this privacy setting. We recommend that you guide users to allow the app to access LAN data when features that require LAN connection cannot work. Specifically, go to **Settings**, choose **Privacy** > **Local Network**, and then allow the app to access the LAN.

**iOS 13**

Starting from iOS 13, if users do not allow the app to access location data, when the Wi-Fi feature is enabled, `[[ThingSmartActivator sharedInstance] currentWifiSSID]` cannot get a valid Wi-Fi service set identifier (SSID) or basic service set identifier (BSSID). In this case, iOS returns the following default values:

- SSID: `WLAN` or `Wi-Fi`. `WLAN` is returned for users in mainland China.
- BSSID: `00:00:00:00:00:00`.

### Start pairing

Before the pairing process is started, the device must keep a state pending pairing. To set the device to this state, you can guide users to follow the device user manual.

To call the API method [startConfigWiFi](https://developer.tuya.com/en/docs/app-development/iOS-network-ez?id=Kaixvcn8gy8o0#title-1-Start%20pairing), you must provide the SSID of the router (the Wi-Fi name), password, and the token obtained from the cloud.

```ObjC
[ThingSmartActivator sharedInstance].delegate = self;
[[ThingSmartActivator sharedInstance] startConfigWiFi:ThingActivatorModeAP
                                                ssid:ssid
                                            password:password
                                               token:token
                                             timeout:100];

```

:::info
The `timeout` parameter is set to `100` by default. Unit: seconds. You can specify any preferred value. However, a small value is not recommended. A proper value can ensure the optimal pairing performance.
:::

In AP pairing mode, you must implement the protocol `ThingSmartActivatorDelegate` and listen for the callback of the pairing result.

```ObjC
@interface xxxViewController () <ThingSmartActivatorDelegate>
```

```ObjC
- (void)activator:(ThingSmartActivator *)activator didReceiveDevice:(ThingSmartDeviceModel *)deviceModel error:(NSError *)error {
    if (deviceModel && error == nil) {
             // The request is successful.
            // NSLog(@"connected success: %@", deviceModel.name);
    }

    if (error) {
        // The request failed.
    }

      // Stops the pairing process.
}
```

### (Optional) Stop pairing

After the pairing process is started, the app continuously broadcasts the pairing data until a device is paired or the process times out. To allow users to cancel or complete pairing during the process, you must call the API method [stopConfigWiFi](https://developer.tuya.com/en/docs/app-development/iOS-network-host?id=Kaixw35qn5d1l#title-4-Stop%20pairing).

```ObjC
 [ThingSmartActivator sharedInstance].delegate = nil;
 [[ThingSmartActivator sharedInstance] stopConfigWiFi];
```

## Step 4: Control devices

In this section, the objects `ThingSmartDeviceModel` and `ThingSmartDevice` are used.

| Object | Description | Reference |
|----|----|----|
| ThingSmartDeviceModel | <ul><li> Similar to `ThingSmartHomeModel` and `ThingSmartHome`, `ThingSmartDeviceModel` stores the basic information about a device, such as the ID, name, and icon.</li><li> The `dps` property of `NSDictionary` type for the class `ThingSmartDeviceModel` defines the current device status. The status is known as one or more data points (DPs). Each DP stores the features of a device. A DP can define a switch of Boolean type or the brightness of Value type. To enable device control, you can get and modify the DPs.</li></ul> | [Device DPs](https://developer.tuya.com/en/docs/app-development/iOS-device-control?id=Kaiyeu0xukcuc#title-0-Device%20DPs) |
| ThingSmartDevice | `ThingSmartDevice` stores all data of device features, such as device control and firmware management. You must use the correct value of `deviceId` to initialize `ThingSmartDevice`. | [Device Management (iOS)](https://developer.tuya.com/en/docs/app-development/device?id=Ka5cgmmjr46cp) |

:::important
Make sure that `ThingSmartDevice` in `ViewController` or other objects is declared as a global variable (@property). Otherwise, a temporary variable of `ThingSmartDevice` might be released during initialization due to the scope limit, and thus nil is returned.
:::

### Query a list of devices

After a device is paired, users can query a list of devices that are created for a specific home.

```ObjC
self.home = [ThingSmartHome homeWithHomeId:#your homeId];
self.deviceList = [self.home.deviceList copy];
```

:::important
You must call the API method [getHomeDetailInfo](https://developer.tuya.com/en/docs/app-development/iOS_family?id=Kaixeor409hck#title-5-Query%20home%20details) first to enable the query. Otherwise, the query will fail even after the device is paired.
:::

### View device information

- DP data is stored in `schemaArray` of `deviceModel`.

    ```ObjC
    ThingSmartDevice *device = self.device;
    NSArray *schemas = device.deviceModel.schemaArray;
    ```

- All DP data is stored in `schemaArray`. Each DP is encapsulated as the `ThingSmartSchemaModel` object.

  ![image.png](https://images.tuyacn.com/content-platform/hestia/168178932988fe37bd27c.png)

- Certain complex DPs are further encapsulated in `property` of `ThingSmartSchemaModel`. Example:

    ```ObjC
    NSString *type = [schema.type isEqualToString:@"obj"] ? schema.property.type : schema.type;

        if ([type isEqualToString:@"bool"]) {

            SwitchTableViewCell *cell = [tableView dequeueReusableCellWithIdentifier:@"switchCell"];
            if (cell == nil){
                cell = [[[NSBundle mainBundle] loadNibNamed:@"SwitchTableViewCell" owner:self options:nil] lastObject];

                cell.label.text = schema.name;
                [cell.switchButton setOn:[dps[schema.dpId] boolValue]];

                };

            }
            return cell;

        }

    else if ([type isEqualToString:@"value"]) {

            SliderTableViewCell *cell = [tableView dequeueReusableCellWithIdentifier:@"valueCell"];
            if (cell == nil){
                cell = [[[NSBundle mainBundle] loadNibNamed:@"SliderTableViewCell" owner:self options:nil] lastObject];

                cell.label.text = schema.name;
                cell.detailLabel.text = [dps[schema.dpId] stringValue];
                cell.slider.minimumValue = schema.property.min;
                cell.slider.maximumValue = schema.property.max;
                cell.slider.value = [dps[schema.dpId] floatValue];

                };
            };
            return cell;

        }

        else if ([type isEqualToString:@"enum"]) {
            //...
        }

        //...
    ```

In the preceding code block, the DPs of a smart light are displayed in `TableView`. The following settings are applied:

- The switch data is displayed in `cell` for which `type` is set to **bool**.
- The brightness data is displayed in `cell` for which `type` is set to **value**.

### Control a device

To enable device control, you must call the [device control API method](https://developer.tuya.com/en/docs/app-development/iOS-device-control?id=Kaiyeu0xukcuc#title-1-Device%20control) and send DPs in the `NSDictionary` format to change device status or features.

:::important
The parameter `dps` can define one or more DPs. Thus, multiple states of a device can be changed in the same call.
:::

In the following code block, a smart light is used as an example to change its switch status and brightness value.

```ObjC
if ([type isEqualToString:@"bool"]) {

        SwitchTableViewCell *cell = [tableView dequeueReusableCellWithIdentifier:@"switchCell"];
        if (cell == nil){
            cell = [[[NSBundle mainBundle] loadNibNamed:@"SwitchTableViewCell" owner:self options:nil] lastObject];

            cell.label.text = schema.name;
            [cell.switchButton setOn:[dps[schema.dpId] boolValue]];
            cell.isReadOnly = isReadOnly;
           // The light is switched on or off after a tapping event of `UISwitch`.
            cell.switchAction = ^(UISwitch *switchButton) {
                [weakSelf publishMessage:@{schema.dpId: [NSNumber numberWithBool:switchButton.isOn]}];
            };

        }
        return cell;

    }

else if ([type isEqualToString:@"value"]) {

        SliderTableViewCell *cell = [tableView dequeueReusableCellWithIdentifier:@"valueCell"];
        if (cell == nil){
            cell = [[[NSBundle mainBundle] loadNibNamed:@"SliderTableViewCell" owner:self options:nil] lastObject];

            cell.label.text = schema.name;
            cell.detailLabel.text = [dps[schema.dpId] stringValue];
            cell.slider.minimumValue = schema.property.min;
            cell.slider.maximumValue = schema.property.max;
            [cell.slider setContinuous:NO];
            cell.slider.value = [dps[schema.dpId] floatValue];

                        // The value is changed after a tapping event of `UISlider`.
            cell.sliderAction = ^(UISlider * _Nonnull slider) {
                float step = schema.property.step;
                float roundedValue = round(slider.value / step) * step;
                [weakSelf publishMessage:@{schema.dpId : [NSNumber numberWithInt:(int)roundedValue]}];
            };
         };
        return cell;

    }
```

```ObjC
- (void)publishMessage:(NSDictionary *) dps {
    [self.device publishDps:dps success:^{
            // The value is changed successfully.
    }
    failure:^(NSError *error) {
         // Failed to change the value.
    }];
}
```

To listen for changes in device status, such as getting online, removal notifications, and DP data changes, you must implement the protocol `ThingSmartDeviceDelegate`.

```ObjC
self.device = [ThingSmartDevice deviceWithDeviceId:## your deviceId];
self.device.delegate = self;
```

```ObjC
#pragma mark - ThingSmartDeviceDelegate

/// Device information updates, such as the name and online status.
/// @param device The device instance.
- (void)deviceInfoUpdate:(ThingSmartDevice *)device;

/// Device online status updates
/// @param device The device instance.
- (void)deviceOnlineUpdate:(ThingSmartDevice *)device;

/// Indicates whether the device is removed.
/// @param device The device instance.
- (void)deviceRemoved:(ThingSmartDevice *)device;

/// The DP data updates.
/// @param device The device instance.
/// @param dps The command dictionary.
- (void)device:(ThingSmartDevice *)device dpsUpdate:(NSDictionary *)dps;

/// The DP data updates.
/// @param device The device instance.
/// @param dpCodes The DP codes.
- (void)device:(ThingSmartDevice *)device dpCommandsUpdate:(NSDictionary *)dpCodes;

/// The group OTA task progress.
/// @param device The gateway instance.
/// @param groupId group OTA task id.
/// @param type The firmware type.
/// @param progress The update progress.
- (void)device:(ThingSmartDevice *)device groupOTAId:(long)groupId firmwareType:(NSInteger)type progress:(double)progress;

/// The group OTA task status.
/// @param device The gateway device instance.
/// @param upgradeStatusModel The model of the update status.
- (void)device:(ThingSmartDevice *)device
    groupOTAStatusModel:(ThingSmartFirmwareUpgradeStatusModel *)upgradeStatusModel;

/// The callback of Wi-Fi signal strength.
/// @param device The device instance.
/// @param signal The signal strength.
- (void)device:(ThingSmartDevice *)device signal:(NSString *)signal;

/// Receives MQTT custom messages.
/// @param device The device instance.
/// @param message The custom message.
- (void)device:(ThingSmartDevice *)device didReceiveCustomMessage:(ThingSmartMQTTMessageModel *)message;

/// Receives LAN custom messages.
- (void)device:(ThingSmartDevice *)device didReceiveLanMessage:(ThingSmartLanMessageModel *)message;

/// The delegate of warning information updates.
/// @param device The device instance.
/// @param warningInfo The warning information.
- (void)device:(ThingSmartDevice *)device warningInfoUpdate:(NSDictionary *)warningInfo;

/// The delegate of changes in device normal firmware/pid version update's status/progress
/// Notice: sometimes the progress may <0, when it occured please ignore the progress.
/// @param device The device instance.
/// @param statusModel status/progress model.
- (void)device:(ThingSmartDevice *)device otaUpdateStatusChanged:(ThingSmartFirmwareUpgradeStatusModel *)statusModel;

/// The tuya message data update.
/// Example:
///     type == property:
///         payload = {
///           "code_name1": {
///             "value": "code_value1",
///             "time": 1234567890
///           },
///           "code_name2": {
///             "value": 50,
///             "time": 1234567890
///           }
///         }
///     type == action:
///         payload = {
///            "actionCode": "testAction",
///            "outputParams": {
///              "outputParam1":"outputValue1",
///              "outputParam2":50
///            }
///         }
///     type == event:
///         payload = {
///            "eventCode": "testEvent",
///            "outputParams": {
///              "outputParam1":["outputValue1", "outputValue2"],
///              "outputParam2":false
///            }
///         }
/// @param device The device instance.
/// @param thingMessageType The message type.
/// @param payload The message payload.
- (void)device:(ThingSmartDevice *)device didReceiveThingMessageWithType:(ThingSmartThingMessageType)thingMessageType payload:(NSDictionary *)payload;

```

### (Optional) Remove a device

You can call the API method [removeDevice](https://developer.tuya.com/en/docs/app-development/device?id=Ka5cgmmjr46cp#title-5-Remove%20a%20device) to remove a device from a specific home.

```ObjC
[self.device remove:^{
        NSLog(@"remove success");
      } failure:^(NSError *error) {
        NSLog(@"remove failure: %@", error);
      }];
```

## Practice result

Now, your smart app can be built through the preceding steps. The app supports multiple features. For example, register a user account, create and query homes, and pair and control devices.

## Next step

To ensure development efficiency, Tuya has abstracted features and encapsulated UI BizBundles from the SDK. You can integrate any of the comprehensive [UI BizBundles ](https://developer.tuya.com/en/docs/app-development/introduction?id=Ka8j28bal9erw)to meet different business requirements.