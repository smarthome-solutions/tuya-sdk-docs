# Message Content Management

# Message Content Management
This topic introduces how to manage message content.

:::info
The `ThingSmartBusinessExtensionKit` component offers more features than the `ThingSmartMessage`. If you are still using `ThingSmartMessage`, please refer to [this document](https://developer.tuya.com/docs/app-development/activator?id=Kaj0t5zaofjfd).
:::

## Query the message list

**API description**

```objc
- (void)fetchMessageListWithListRequestModel:(ThingSmartMessageListRequestModel *)listRequestModel
                                     success:(void (^)(NSArray<ThingSmartMessageListModel *> *messageList))success
                                     failure:(ThingFailureError)failure;
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| listRequestModel | The request model for querying the message list. |
| success | The success callback, which returns an array of messages. |
| failure | The failure callback, which returns a failure reason. |

Data model of `ThingSmartMessageListRequestModel` 

| Field | Description |
| ---- | ---- |
| msgType | The message type. Valid values:<ul><li> `ThingMessageTypeAlarm`: alert </li><li> `ThingMessageTypeFamily`: home message </li><li> `ThingMessageTypeNotice`: notification </li></ul> |
| limit | The maximum number of messages that can be requested from the message list. |
| offset | The total number of messages that have been requested from the message list. |

**Sample code**

Objective-C:

```objc
ThingSmartMessageListRequestModel *requestModel = [[ThingSmartMessageListRequestModel alloc] init];
requestModel.msgType = ThingMessageTypeAlarm;
requestModel.offset = 0;
requestModel.limit = 15;

ThingSmartMessage *message = [[ThingSmartMessage alloc] init];
[message fetchMessageListWithListRequestModel:requestModel success:^(NSArray<ThingSmartMessageListModel *> * _Nonnull messageList) {

 } failure:^(NSError *error) {

 }];
```

Swift:

```swift
let requesModel = ThingSmartMessageListRequestModel()
requesModel.msgType = .alarm
requesModel.limit = 15
requesModel.offset = 0

let message = ThingSmartMessage()
message.fetchList(with: requesModel) { list in

} failure: { error in

}
```

## Query the message details list

**API description**

```objectivec
- (void)fetchEncryptMessageDetailListWithListRequestModel:(ThingSmartMessageDetailListRequestModel *)detailListRequestModel
                                                  success:(void (^)(NSArray<ThingSmartMessageListModel *> *messageList))success
                                                  failure:(ThingFailureError)failure;
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| detailListRequestModel | The request model for querying message details. |
| success | The success callback, which returns an array of message details. |
| failure | The failure callback, which returns a failure reason. |

Data model of `ThingSmartMessageDetailListRequestModel` 

| Field | Description |
| ---- | ---- |
| msgType | The message type. Only alert (`ThingMessageTypeAlarm`) is supported. |
| limit | The maximum number of messages whose details can be requested from the details list. |
| offset | The total number of messages whose details have been requested from the details list. |
| msgSrcId | The ID of the device that sent the alert. |

**Sample code**

Objective-C:

```objc
ThingSmartMessageDetailListRequestModel *listRequestModel = [[ThingSmartMessageDetailListRequestModel alloc] init];
listRequestModel.msgType = ThingMessageTypeAlarm;
listRequestModel.limit = 15;
listRequestModel.offset = 0;
listRequestModel.msgSrcId = @"xxx";

ThingSmartMessage *message = [[ThingSmartMessage alloc] init];
[message fetchEncryptMessageDetailListWithListRequestModel:listRequestModel success:^(NSArray<ThingSmartMessageListModel *> * _Nonnull messageList) {

} failure:^(NSError *error) {

}];
```

Swift:

```swift
let requesModel = ThingSmartMessageDetailListRequestModel()
requesModel.msgType = .alarm
requesModel.limit = 15
requesModel.offset = 0
requesModel.msgSrcId = ""

let message = ThingSmartMessage()
message.fetchEncryptMessageDetailList(with: requesModel) { list in

} failure: { error in

}
```

### Difference and values of alarmType and msgType

`msgType`: Used in request parameters to specify the type of messages to query.
  - `ThingMessageTypeNotice`(3): Notification messages
  - `ThingMessageTypeFamily`(2): Family messages
  - `ThingMessageTypeAlarm`(1): Alarm messages

- `ThingSmartMessageListModel.msgType`: The message subtype in callbacks. Indicates the specific business type that a message belongs to.

    | Value | Description |
    |-------|-------------|
    | 0 | System message |
    | 1 | New device added |
    | 2 | New friend added |
    | 4 | Device alarm |

- `ThingSmartMessageListModel.alarmType`: The alarm subtype. Only valid when the message is an **alarm message**, used to distinguish the source of the alarm.

    | Value | Description |
    |-------|-------------|
    | 1 | Device alarm (alarm message) |
    | 2 | Automation alarm (alarm triggered by automation) |

:::info
- When making a request, use `ThingMessageType` (`Notice`/`Family`/`Alarm`) to determine which list to query: **notification**, **family**, or **alarm**.
- In callbacks, each message uses `msgType` to distinguish between **system**, **new device**, **new friend**, and **device alarm**. For alarm messages, `alarmType` further distinguishes between **device alarm** and **automation alarm**.
:::



## Query message keys

**API description**

```objc
- (void)fetchMessageDecryptKeyWithEncryptRequestModel:(NSArray<ThingSmartMessageEncryptRequestModel *> *)encryptRequestListModel
                                              success:(void (^)(NSArray<ThingSmartMessageDecryptModel *> *messageList))success
                                              failure:(ThingFailureError)failure;
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| encryptRequestListModel | The request model for querying message keys. |
| success | The success callback, which returns an array of message keys. |
| failure | The failure callback, which returns a failure reason. |

Data model of `ThingSmartMessageEncryptRequestModel` 

| Field | Description |
| ---- | ---- |
| businessNo | The ID of the message.|
| deviceId | The ID of the device that sent the alert. |
| homeId | The ID of the home. |
| time | The timestamp of the message.|

Data model of `ThingSmartMessageDecryptModel` 

| Field | Description |
| ---- | ---- |
| businessNo | The ID of the message.|
| businessKey | The key of the message.|

**Sample code**

Objective-C:

```objc
ThingSmartMessageEncryptRequestModel *requestModel = [[ThingSmartMessageEncryptRequestModel alloc] init];
requestModel.businessNo = message.msgId;
requestModel.deviceId = message.msgSrcId;
requestModel.time = message.time;
requestModel.homeId = message.homeID;

ThingSmartMessage *message = [[ThingSmartMessage alloc] init];
[messagefetchMessageDecryptKeyWithEncryptRequestModel:@[requestModel] success:^(NSArray<ThingSmartMessageDecryptModel *> * _Nonnull decryptList) {

} failure:^(NSError *error) {

}];
```

Swift:

```swift
let requesModel = ThingSmartMessageEncryptRequestModel()
requestModel.businessNo = message.msgId
requestModel.deviceId = message.msgSrcId
requestModel.time = message.time
requestModel.homeId = message.homeID

let message = ThingSmartMessage()
message.fetchDecryptKey(withEncryptRequestModel: [requesModel]) { list in

} failure: { error in

}
```

## Batch delete messages

**API description**

```objc
- (void)deleteMessageWithDeleteRequestModel:(ThingSmartMessageListDeleteRequestModel *)deleteRequestModel
                                    success:(ThingSuccessBOOL)success
                                    failure:(ThingFailureError)failure;
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| deleteRequestModel | The request model for deleting messages. |
| success | The success callback. |
| failure | The failure callback, which returns a failure reason. |

Data model of `ThingSmartMessageListDeleteRequestModel` 

| Field | Description |
| ---- | ---- |
| msgType | The message type. Valid values:<ul><li> `ThingMessageTypeAlarm`: alert </li><li> `ThingMessageTypeFamily`: home message </li><li> `ThingMessageTypeNotice`: notification </li></ul> |
| msgIds | The list of messages to delete. |
| msgSrcId | The list of alerts to delete. |

:::Important
- To delete messages from the alert **list**, set the parameter `msgSrcIds`.
- To delete messages from the alert **details list**, set the parameter `ids`.
- To delete messages from the home message or notification **list**, set the parameter `msgIds`.

Do not set the `msgSrcIds` and `ids` parameters at the same time. Otherwise, messages in the **details list** cannot be deleted.
:::

**Sample code**

Objective-C:

```objc
ThingSmartMessageListDeleteRequestModel *requestModel = [[ThingSmartMessageListDeleteRequestModel alloc] init];
requestModel.msgType = ThingMessageTypeAlarm;
requestModel.msgSrcIds = @[@"xx", @"xx"];

ThingSmartMessage *message = [[ThingSmartMessage alloc] init];
[message deleteMessageWithDeleteRequestModel:requestModel success:^(BOOL result) {

} failure:^(NSError *error) {

}];
```

Swift:

```swift
let requesModel = ThingSmartMessageListDeleteRequestModel()
requesModel.msgType = .alarm
requesModel.msgSrcIds = ["xx", "xx"]

let message = ThingSmartMessage()
message.delete(with: requesModel) { result in

} failure: { error in

}
```

## Check for new messages

**API description**

```objc
- (void)getLatestMessageWithSuccess:(ThingSuccessDict)success failure:(ThingFailureError)failure
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| success | The success callback, which returns a dictionary that contains the following keys:<ul><li> `alarm`: alert </li><li> `family`: home message </li><li> `notification`: notification </li></ul> |
| failure | The failure callback, which returns a failure reason. |

:::Important
The logic for determining whether a new message arises varies with the `msgType` parameter that you specify in `ThingSmartMessageListRequestModel`.

- For home messages or notifications, if you call `getLatestMessageWithSuccess:failure:` when a new message arises, `true` is returned. If you call `getLatestMessageWithSuccess:failure:` again after calling the API for **querying the message list**, the status result is set to `false`.

- For alerts, if you call the API for **querying the message list** after calling `readMessageWithReadRequestModel:success:failure:`, the `hasNotRead` field in `ThingSmartMessageListModel` is set to `false`.

:::

**Sample code**

Objective-C:

```objc
//      self.smartMessage = [[ThingSmartMessage alloc] init];
    [self.smartMessage getLatestMessageWithSuccess:^(NSDictionary *result) {
        NSLog(@"get latesMessage success:%@", result);
    } failure:^(NSError *error) {
        NSLog(@"get message max time failure:%@", error);
    }];
```

Swift:

```swift
    smartMessage?.getLatestMessageWithSuccess({ (result) in
        print("get message max time success :\(result)")
    }, failure: { (error) in
        if let e = error {
            print("get message max time failure: \(e)")
        }
    })
```

## Mark a message as read

**API description**

```objc
- (void)readMessageWithReadRequestModel:(ThingSmartMessageListReadRequestModel *)readRequestModel
                                success:(ThingSuccessBOOL)success
                                failure:(ThingFailureError)failure;
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| readRequestModel | The request model for marking a message as read. |
| success | The success callback. |
| failure | The failure callback, which returns a failure reason. |

Data model of `ThingSmartMessageListReadRequestModel` 

| Field | Description |
| ---- | ---- |
| msgType | The message type. Only alert (`ThingMessageTypeAlarm`) is supported. |
| msgIds | The list of read messages. |

**Sample code**

Objective-C:

```objc
ThingSmartMessageListReadRequestModel *requestModel = [[ThingSmartMessageListReadRequestModel alloc] init];
requestModel.msgType = ThingMessageTypeAlarm;
requestModel.msgIds = @[@"xx", @"xx"];

ThingSmartMessage *message = [[ThingSmartMessage alloc] init];
[message readMessageWithReadRequestModel:requestModel success:^(BOOL result) {

} failure:^(NSError *error) {

}];
```

Swift:

```swift
let requesModel = ThingSmartMessageListReadRequestModel()
requesModel.msgType = .alarm
requesModel.msgIds = ["xx", "xx"]

let message = ThingSmartMessage()
message.read(with: requesModel) { result in

} failure: { error in

}
```