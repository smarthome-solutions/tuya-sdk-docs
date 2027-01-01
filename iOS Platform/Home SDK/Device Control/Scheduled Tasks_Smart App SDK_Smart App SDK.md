# Scheduled Tasks

# Scheduled Tasks
Smart Life App SDK provides basic capabilities to manage scheduled tasks. For example, set scheduled tasks for devices and groups. Supported types of devices include Wi-Fi devices, Bluetooth mesh sub-devices, and Zigbee sub-devices. This SDK encapsulates the API methods to query, add, modify, or delete timers for data points (DPs). The app can be used to set timers based on specific scheduled task API calls. Then, network modules will automatically run predefined tasks.

## Functional description

- Encapsulation class

    | Class name | Description |
    | ---- | ---- |
    | ThingSmartTimer | Encapsulates API methods for scheduled tasks. |

- Multiple API methods require the `taskName` parameter. It can be regarded as a group of timers. Each timer belongs to at most one group. A group is only used for display. Example:

    - A switch might support multiple DPs. A group of timers can be created for each DP.
    - Multiple timers can be added to each group to control the switch status of the DP in different periods.

        A scheduled task can include multiple timers. The following figure shows the architecture of the device, scheduled tasks, and timers.

        ![Scheduled tasks](https://images.tuyacn.com/content-platform/hestia/16375641192fc4df6acad.png)

<!--
## 版本说明

从 3.18.0 版本新增一套定时接口，解决老接口存在的问题，见[旧版接口](https://github.com/TuyaInc/tuyasmart_home_ios_sdk_doc/blob/feature/doc_standard/zh-hans/resource/Timer.md)
新版定时都在 `ThingSmartTimer.h`中，
旧版定时接口在 `ThingSmartTimer+TDeprecatedApi.h`  中

与旧版接口相比，新版接口有以下几点更新：

- 新增或更新定时器接口可以设置定时器开关状态
- 提供批量修改定时器状态接口
- 修复旧版关闭定时分组失效问题
- 提供分组定时删除功能

**升级建议**

旧版接口不再维护，建议升级到新版接口。升级需要将替换整套定时接口，使用旧版接口设置定时仍可以通过新版查询定时器列表查询
-->

## Add a scheduled task

**API description**

Adds a timer to a specified scheduled task specified by `task` for a device or group. The maximum number of timers allowed for each device or group is 30.

```Objc
- (void)addTimerWithTask:(NSString *)task
                   loops:(NSString *)loops
                   bizId:(NSString *)bizId
                 bizType:(NSUInteger)bizType
                    time:(NSString *)time
                     dps:(NSDictionary *)dps
                  status:(BOOL)status
               isAppPush:(BOOL)isAppPush
               aliasName:(NSString *)aliasName
                 success:(ThingSuccessHandler)success
                 failure:(ThingFailureError)failure;
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| task | The name of the scheduled task. |
| loops | The way the scheduled task is repeated. Format: `0000000`. Valid values of each digit:<ul><li>  `0`: disabled</li><li> `1`: enabled</li></ul> The digits represent Sunday, Monday, Tuesday, Wednesday, Thursday, Friday, and Saturday sequentially from left to right. For example, for a scheduled task that repeats each Monday, set the value to `0100000`. |
| bizId | The ID of the device or group. |
| bizType | <ul><li> `0`: device</li><li>  `1`: group of devices</li></ul> |
| time | The scheduled time. Example: `18:00`. |
| dps | The list of DPs to be sent. |
| status | Specifies whether to enable the timer. |
| isAppPush | Specifies whether to enable push notifications. |
| aliasName | The remarks. |
| success | The success callback. |
| failure | The failure callback. |

**Example**

ObjC:

```Objc
- (void)addTimer {
	// self.timer = [[ThingSmartTimer alloc] init];
	  NSDictionary *dps = @{@"1": @(YES)};
    [self.timer addTimerWithTask:@"timer_task_name" loops:@"1000000" bizId:@"device_id" bizType:0 time:@"18:00"  dps:dps status:YES isAppPush:YES aliasName:@"timer for device xxx" success:^{
        NSLog(@"addTimerWithTask success");
    } failure:^(NSError *error) {
        NSLog(@"addTimerWithTask failure: %@", error);
    }];
}
```

Swift:

```swift
func addTimer() {
    let dps = ["1" : true]
    self.timer.add(withTask: "timer_task_name", loops: "1000000", bizId: "device_id", bizType: 0, time: "18:00", dps: dps, status: true, isAppPush: true, aliasName: "timer for device xxx") {
        print("addTimerWithTask success")
    } failure: { (error) in
        if let e = error {
            print("addTimerWithTask failure: \(e)")
        }
    }
}
```

## Modify common timer status or delete timers in bulk

**API description**

```Objc
- (void)updateTimerStatusWithTimerIds:(NSArray<NSString *> *)timerIds
                                bizId:(NSString *)bizId
                              bizType:(NSUInteger)bizType
                           updateType:(int)updateType
                              success:(ThingSuccessHandler)success
                              failure:(ThingFailureError)failure;
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| timerIds | The list of target timer IDs. |
| bizId | The ID of the device or group. |
| bizType | <ul><li> `0`: device</li><li>  `1`: group of devices</li></ul> |
| updateType | The type of update.<ul><li>  `0`: disable timers</li><li>  `1`: enable timers</li><li> `2`: delete timers</li></ul> |
| success | The success callback. |
| failure | The failure callback. |

**Example**

ObjC:

```Objc
    [self.timer updateTimerStatusWithTimerIds:@[@"2222", @"timer_id2"] bizId:@"device_id" bizType:0 updateType:1 success:^{
        NSLog(@"updateTimer success");
    } failure:^(NSError *error) {
        NSLog(@"updateTimer failure: %@", error);
    }];

```

Swift:

```swift
    self.timer.updateTimerStatus(withTimerIds: ["232323", "233"], bizId: "device_id", bizType: 0, updateType: 1) {
        print("updateTimer success")
    } failure: { (error) in
        if let e = error {
            print("updateTimer failure: \(e)")
        }
    }
```

## Modify timer information of a scheduled task

**API description**

Updates the timer information of a scheduled task for a device or group.

```Objc
- (void)updateTimerWithTimerId:(NSString *)timerId
                         loops:(NSString *)loops
                         bizId:(NSString *)bizId
                       bizType:(NSUInteger)bizType
                          time:(NSString *)time
                           dps:(NSDictionary *)dps
                        status:(BOOL)status
                     isAppPush:(BOOL)isAppPush
                     aliasName:(NSString *)aliasName
                       success:(ThingSuccessHandler)success
                       failure:(ThingFailureError)failure;
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| timerId | The target timer ID. |
| loops | The way the scheduled task is repeated. Format: `0000000`. Valid values of each digit:<ul><li>  `0`: disabled</li><li> `1`: enabled</li></ul> The digits represent Sunday, Monday, Tuesday, Wednesday, Thursday, Friday, and Saturday sequentially from left to right. For example, for a scheduled task that repeats each Monday, set the value to `0100000`. |
| bizId | The ID of the device or group. |
| bizType |  <ul><li> `0`: device</li><li>  `1`: group of devices</li></ul> |
| time | The scheduled time. Example: `18:00`. |
| dps | The list of DPs to be sent. |
| status | Specifies whether to enable the timer. |
| isAppPush | Specifies whether to enable push notifications. |
| aliasName | The remarks. |
| success | The success callback. |
| failure | The failure callback. |

**Example**

ObjC:

```Objc
- (void)updateTimer {
	  // self.timer = [[ThingSmartTimer alloc] init];
	  NSDictionary *dps = @{@"1": @(YES)};

    [self.timer updateTimerWithTimerId:@"timer_id" loops:@"1000000" bizId:@"device_id" bizType:0 time:@"18:00" dps:dps status:YES isAppPush:YES aliasName:@"timer for device xxx" success:^{
        NSLog(@"updateTimer success");
    } failure:^(NSError *error) {
        NSLog(@"updateTimer failure: %@", error);
    }];
}
```

Swift:

```swift
func updateTimer() {
    let dps = ["1" : true]
    self.timer.updateTimer(withTimerId: "timer_id", loops: "1000000", bizId: "device_id", bizType: 0, time: "18:00", dps: dps, status: true, isAppPush: true, aliasName: "timer for device xxx") {
        print("updateTimer success")
    } failure: { (error) in
        if let e = error {
            print("updateTimer failure: \(e)")
        }
    }
}
```

## Query all timers of a scheduled task

**API description**

Returns all timers of a scheduled task for a device or group.

```Objc
- (void)getTimerListWithTask:(NSString *)task
                       bizId:(NSString *)bizId
                     bizType:(NSUInteger)bizType
                     success:(void(^)(NSArray<ThingTimerModel *> *list))success
                     failure:(ThingFailureError)failure;
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| task | The name of the scheduled task. |
| bizId | The ID of the device or group. |
| bizType |  <ul><li> `0`: device</li><li>  `1`: group of devices</li></ul> |
| success | The success callback. An array of timers is returned. |
| failure | The failure callback. |

**Example**

ObjC:

```Objc
- (void)getTimer {
	  // self.timer = [[ThingSmartTimer alloc] init];

    [self.timer getTimerListWithTask:@"timer_task_name" bizId:@"device_id" bizType:0 success:^(NSArray<ThingTimerModel *> *list) {
        NSLog(@"getTimer success %@:", list);
    } failure:^(NSError *error) {
        NSLog(@"getTimer failure: %@", error);
    }];
}
```

Swift:

```swift
func getTimer() {

    self.timer.getListWithTask("timer_task_name", bizId: "device_id", bizType: 0, success: { (list) in
        print("getTimer success: \(list)")
    }, failure: { (error) in
        if let e = error {
            print("getTimer failure: \(e)")
        }
    })
}
```

## Query all scheduled tasks for a device or group

**API description**

Returns all timers for a device or group. Each timer is assigned to a scheduled task.

```Objc
- (void)getTimerTaskListWithbizId:(NSString *)bizId
                     bizType:(NSUInteger)bizType
                     success:(void(^)(NSArray<ThingCategoryTimersModel *> *list))success
                     failure:(ThingFailureError)failure
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| bizId | The ID of the device or group. |
| bizType | <ul><li>  `0`: device</li><li>  `1`: group of devices</li></ul> |
| success | The success callback. An array of timers is returned. |
| failure | The failure callback. |

**Example**

ObjC:

```Objc
- (void)getTimer {
	  // self.timer = [[ThingSmartTimer alloc] init];

    [self.timer getTimerTaskListWithBizId:@"device_id" bizType:0 success:^(NSArray<ThingCategoryTimersModel *> *list) {
        NSLog(@"getTimer success %@:", list);
    } failure:^(NSError *error) {
        NSLog(@"getTimer failure: %@", error);
    }];
}
```

Swift:

```swift
func getTimer() {

    self.timer.getTimerTaskListWithBizId("device_id",  bizType: 0, success: { (list) in
        print("getTimer success: \(list)")
    }, failure: { (error) in
        if let e = error {
            print("getTimer failure: \(e)")
        }
    })
}
```

## Modify scheduled task status or delete timers by category

**API description**

```Objc
- (void)updateTimerTaskStatusWithTask:(NSString *)task
                                bizId:(NSString *)bizId
                              bizType:(NSUInteger)bizType
                           updateType:(NSUInteger)updateType
                              success:(ThingSuccessHandler)success
                              failure:(ThingFailureError)failure;
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| task | The name of the scheduled task. |
| bizId | The ID of the device or group. |
| bizType | <ul><li> `0`: device</li><li> `1`: group of devices</li></ul> |
| updateType | The type of update.<ul><li> `0`: disable timers</li><li> `1`: enable timers</li><li> `2`: delete timers</li></ul> |
| success | The success callback. An array of timers is returned. |
| failure | The failure callback. |

**Example**

ObjC:

```Objc
- (void)updateTimerTask {
	  // self.timer = [[ThingSmartTimer alloc] init];

    [self.timer updateTimerTaskStatusWithTask:@"timer_task_name" bizId:@"device_id" bizType:0 updateType:1 success:^{
        NSLog(@"updateTimer success");
    } failure:^(NSError *error) {
        NSLog(@"updateTimer failure: %@", error);
    }];
}
```

Swift:

```swift
func updateTimerTask() {
    self.timer.updateTaskStatus(withTask: "timer_task_name", bizId: "device_id", bizType: 0, updateType: 1) {
        print("updateTimer success: \(list)")
    } failure: { (error) in
         if let e = error {
            print("updateTimer failure: \(e)")
        }
    }
}
```