# Alert List

# Alert List
Smart IP cameras (IPCs) support detection alerts in most cases. This feature can be enabled in the module of device features.

## Functional description

Detection alarms are classified into: **sound detection** and **motion detection**. When sound or motion is detected, an IPC can trigger an alert. If your app supports push notifications, an alert will be sent to the app. For more information, see [Integrate with Push Notifications](https://developer.tuya.com/en/docs/app-development/push?id=Ka5srtq240glp).

- An alert includes a video screenshot in most cases.
- A doorbell connected to mains power supports video messages. For example, if the doorbell is pressed, the device uploads a video message. This message can be queried from alerts. Each video message includes a 6-second encrypted video clip.

## Alert messages

**Classes**

| Class name | Description |
| ---- | ---- |
| ThingSmartCameraMessage | Manage detection alerts from IPCs |

### Initialize alert management class

Initializes the alert management class with the device ID and time zone before a list of alerts can be queried.

**API description**

```objc
- (instancetype)initWithDeviceId:(NSString *)devId timeZone:(NSTimeZone *)timeZone;
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| devId | The device ID. |
| timeZone | The time zone. By default, it is the time zone of a mobile phone system, indicated by `[NSTimeZone systemTimeZone]`. |

### Query alert calendar

Returns the date on which alerts are generated and displays the alert calendar.

**API description**

```objc
- (void)messageDaysForYear:(NSInteger)year
                     month:(NSInteger)month
                   success:(void (^)(NSArray<NSString *> *result))success
                   failure:(void (^)(NSError *error))failure;
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| year | The year, such as `2020`. |
| month | The month, such as `2`. |
| success | The success callback. An array of dates on which alerts are generated is returned. `result` is an array of date strings, such as `01`, `11`, and `30`. |
| failure | The failure callback. An `error` message is returned. |

### Query a list of alerts

Detection alerts are classified into multiple types based on trigger methods. Certain types belong to a specific category. The IPC SDK returns a list of alerts by default category to support queries of alerts based on categories.

**API description**

```objc
- (void)getMessageSchemes:(void (^)(NSArray<ThingSmartCameraMessageSchemeModel *> *result))success
                  failure:(void (^)(NSError *error))failure;
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| success | The success callback. An array of alert category models is returned. |
| failure | The failure callback. An `error` message is returned. |

**Fields of `ThingSmartCameraMessageSchemeModel`**

| Field | Type | Description |
| ---- | ---- | ---- |
| describe | NSString | The description of an alert category. |
| msgCodes | NSArray | The array of alert types included in a category |

:::info
- You can set the alert category property `msgCodes` to query all types of alerts that belong to a specified category.
- A message type represents a trigger method of alerts. It is indicated by the `msgCode` property of the alert data model.
:::

**Description of `msgCodes`**

| Type | Description |
| ---- | ---- |
| ipc_motion | Motion detection |
| ipc_doorbell | Doorbell call |
| ipc_dev_link | Device linkage |
| ipc_passby | Someone passes by |
| ipc_linger | Someone lingers |
| ipc_leave_msg | Leave messages on doorbell |
| ipc_connected | Doorbell answered |
| ipc_unconnected | Doorbell missed |
| ipc_refuse | Doorbell rejected |
| ipc_human | Human shape detection |
| ipc_cat | Pet detection |
| ipc_car | Vehicle detection |
| ipc_baby_cry | Baby cry |
| ipc_bang | Abnormal sound |
| ipc_antibreak | Tamper alarm |
| ipc_low_battery | Low battery alert |

:::info
The types of alerts that can be triggered vary depending on device capabilities. Alert categories and alert types are distinguished in the following ways:
- An alert type represents a trigger method of an alert.
- An alert category is a collection of one or more message types. For example, `ipc_passby`, `ipc_linger`, and `ipc_motion` can belong to the alert category of motion detection.
:::

### Query a list of detection alerts

Returns and deletes detection alerts based on the IPC SDK.

**API description**

```objc
- (void)messagesWithMessageCodes:(NSArray *)msgCodes
                          Offset:(NSInteger)offset
                           limit:(NSInteger)limit
                       startTime:(NSInteger)startTime
                         endTime:(NSInteger)endTime
                         success:(void (^)(NSArray<ThingSmartCameraMessageModel *> *result))success
                         failure:(void (^)(NSError *error))failure;
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| msgCodes | The type of message. Set the value to `nil` to return all types of alerts. |
| offset | The position starting from which alerts are returned. A value of `0` represents the first alert. |
| limit | The number of entries to be returned per page. Maximum value: `200`. |
| startTime | The `start Unix timestamp` of the period in which target alerts were reported. Set the value to `0` to ignore the start time. |
| endTime | The `end Unix timestamp` of the period in which target alerts were reported. |
| success | The success callback. An array of alert models is returned. |
| failure | The failure callback. An `error` message is returned. |

### Delete alerts in bulk

**Parameters**

```objc
- (void)removeMessagesWithMessageIds:(NSArray *)msgIds
                             success:(void (^)(void))success
                             failure:(void (^)(NSError *))failure;
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| msgIds | The list of IDs for the alerts to be deleted. |
| success | The success callback. |
| failure | The failure callback. An `error` message is returned. |

**Fields of `ThingSmartCameraMessageModel`**

| Field | Type | Description |
| ---- | ---- | ---- |
| dateTime | NSString | The string date on which an alert was reported. |
| msgTypeContent | NSString | The description of an alert type. |
| attachPic | NSString | The URL of an attached image. |
| attachVideos | NSArray | The array of URLs for attached video footage. |
| msgSrcId | NSString | The ID of the device that triggers an alert. |
| msgContent | NSString | The content of an alert. |
| msgTitle | NSString | The title of the alert. |
| msgId | NSString | The alert ID. |
| msgCode | NSString | The type of alert. |
| time | NSInteger | The Unix timestamp when an alert was reported. |

The following attached content might be returned depending on different message types:
- URL of attached images indicated by the `attachPic` property.
- URLs of attached video footage indicated by the `attachVideos` property. Typically, this property has only one element.

### Enable alert image encryption

:::important
- Currently, this API has been deprecated. To protect the data privacy and security, you must use the encrypted images, and the image encryption is enabled by default.
- Image encryption is enabled by default in SDK v6.0.0 and above.
:::


**API description**

After it is enabled, alert images will be encrypted. You must use the component `ThingEncryptImage` to display the images. For more information, see [Encrypted Image](https://developer.tuya.com/en/docs/app-development/encryptimage?id=Ka5vox6oo19tt).

```objc
@property (nonatomic, assign) BOOL enableEncryptedImage;
```