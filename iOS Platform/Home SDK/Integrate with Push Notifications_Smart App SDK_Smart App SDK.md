# Integrate with Push Notifications

# Integrate with Push Notifications
The apps developed based on **Smart Life App SDK** support push notifications. You can integrate with this feature to send push notifications respecting promotional operations and product alerts to app users.

## Configure a project

1. Create a project in Xcode.

2. Choose **TARGETS** > **Capabilities** and set **Push Notifications** to **ON**.

    ![Push Notifications](https://images.tuyacn.com/content-platform/hestia/1639364056c59c812009e.png)

3. Log in to the Tuya Developer Platform and go to the [SDK Development](https://platform.tuya.com/oem/optional-sdk) page. On the Certificates tab, you can configure and upload a **push certificate**.

    <img src="https://images.tuyacn.com/content-platform/hestia/16412766156d2e9ef02dd.png" alt="ios-push-setting" style="zoom:50%;" />

## Initialize `Push`

Call the API method `didFinishLaunchingWithOptions` to initialize `Push`.

**Example**

Objective-C:

```objc
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {

    [application registerForRemoteNotifications];
    [application registerUserNotificationSettings:[UIUserNotificationSettings settingsForTypes:UIUserNotificationTypeAlert|UIUserNotificationTypeBadge|UIUserNotificationTypeSound categories:nil]];

    if ([[[UIDevice currentDevice] systemVersion] floatValue] >= 10.0) {
        // Adds the following code block for iOS 10.
        UNUserNotificationCenter *center = [UNUserNotificationCenter currentNotificationCenter];
        center.delegate = self;
        UNAuthorizationOptions types10 = UNAuthorizationOptionBadge|UNAuthorizationOptionAlert|UNAuthorizationOptionSound;
        [center requestAuthorizationWithOptions:types10 completionHandler:^(BOOL granted, NSError * _Nullable error) {
            if (granted) {
                // Allows this authorization.
            } else {
                // Rejects this authorization.
            }
        }];
    }

}
```
Swift:
```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    application.registerForRemoteNotifications()
    application.registerUserNotificationSettings(UIUserNotificationSettings(types: [.alert, .badge, .sound], categories: nil))
    if #available(iOS 10.0, *) {
    // Adds the following code block for iOS 10.
        let center = UNUserNotificationCenter.current()
        center.delegate = self as? UNUserNotificationCenterDelegate
        let options: UNAuthorizationOptions = [.alert, .badge, .sound]
        center.requestAuthorization(options: options) { (granted, error) in
            if granted {
                // Allows this authorization.
            } else {
               // Rejects this authorization.
            }
        }
    }
}
```

## Register a push notification ID

Registers `pushId` to Smart Life App SDK in `didRegisterForRemoteNotificationsWithDeviceToken`.

**Example**

Objective-C:

```objc
- (void)application:(UIApplication *)application didRegisterForRemoteNotificationsWithDeviceToken:(NSData *)deviceToken {
    [ThingSmartSDK sharedInstance].deviceToken = deviceToken;
}
```
Swift:
```swift
func application(_ application: UIApplication, didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
    ThingSmartSDK.sharedInstance().deviceToken = deviceToken
}
```

## Receive push notifications

Receives remote push notifications by calling the delegate method `didReceiveRemoteNotification`.

**Example**

Objective-C:

```objc
- (void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo fetchCompletionHandler:(void(^)(UIBackgroundFetchResult))completionHandler {

}
```
Swift:
```swift
func application(_ application: UIApplication, didReceiveRemoteNotification userInfo: [AnyHashable : Any], fetchCompletionHandler completionHandler: @escaping (UIBackgroundFetchResult) -> Void) {
        
}
```

## Send push notifications

After you integrate with the capabilities of push notifications, you can configure push notifications on the Tuya Developer Platform.

### Create an operation push notification

To create a marketing push notification, log in to the **Tuya Developer Platform** and go to the [Marketing push](https://platform.tuya.com/operation/pushManage) page. Then, users can receive your in-app message regarding new arrivals, trending information, and more. This can help to build user engagement.

![Marketing push](https://images.tuyacn.com/content-platform/hestia/1641277471662d11ef1fa.png)

### Create a device push notification

To create a device push notification, log in to the **Tuya Developer Platform**, and in the left-side navigation pane, choose [Product > Notifications](https://platform.tuya.com/device/equipment). For more information, see [Configure Push Notification](https://developer.tuya.com/en/docs/iot/configure-in-platform/advanced-features/alarm?id=K93ixsmlff32o).

![Notifications](https://images.tuyacn.com/content-platform/hestia/164127766959f4dc58a46.png)