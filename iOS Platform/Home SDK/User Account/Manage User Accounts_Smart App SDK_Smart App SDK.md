# Manage User Accounts

# Manage User Accounts
## Manage account information

### Change user avatar

:::info
Compliance issues and risks might be caused if users are allowed to upload a custom avatar. To protect you from these potential problems, this API method is deprecated. Adjust your app features accordingly and avoid using this API method.
:::

**Parameter description**

| Parameters | Description |
| ---- | ---- |
| headIcon | The image of the avatar. |
| success | The success callback. |
| failure | The failure callback. An `error` message is returned to indicate the cause. |

**Example**

**Objective-C:**

```objc
- (void)updateHeadIcon:(UIImage *)headIcon {
	[[ThingSmartUser sharedInstance] updateHeadIcon:headIcon success:^{
		NSLog(@"update head icon success");
	} failure:^(NSError *error) {
		NSLog(@"update head icon failure: %@", error);
	}];
}
```

**Swift:**

```swift
func updateHeadIcon(_ headIcon: UIImage) {
    ThingSmartUser.sharedInstance()?.updateHeadIcon(headIcon, success: {
        print("update head icon success")
    }, failure: { (error) in
        if let e = error {
            print("update head icon failure: \(e)")
        }
    })
}
```

### Set temperature unit

**API description**

```objective-c
- (void)updateTempUnitWithTempUnit:(NSInteger)tempUnit
                           success:(nullable ThingSuccessHandler)success
                           failure:(nullable ThingFailureError)failure;
```

**Parameter description**

| Parameters | Description |
| ---- | ---- |
| tempUnit | The unit of temperature.<ul><li>`1`: °C</li><li>`2`: °F</li></ul> |
| success | The success callback. |
| failure | The failure callback. An `error` message is returned to indicate the cause. |

**Example**

**Objective-C:**

```objc
- (void)updateTempUnitWithTempUnit:(NSInteger)tempUnit {
	[[ThingSmartUser sharedInstance] updateTempUnitWithTempUnit:tempUnit success:^{
		NSLog(@"update temp unit success");
	} failure:^(NSError *error) {
		NSLog(@"update temp unit failure: %@", error);
	}];
}
```

**Swift:**

```swift
func updateTempUnit(withTempUnit tempUnit: Int) {
    ThingSmartUser.sharedInstance().updateTempUnit(withTempUnit: tempUnit, success: {
        print("update temp unit success")
    }, failure: { error in
        if let error = error {
            print("update temp unit failure: \(error)")
        }
    })
}
```

### Modify user nickname

**API description**

```objective-c
- (void)updateNickname:(NSString *)nickName
               success:(nullable ThingSuccessHandler)success
               failure:(nullable ThingFailureError)failure;
```

**Parameter description**

| Parameters | Description |
| ---- | ---- |
| nickName | The nickname. |
| success | The success callback. |
| failure | The failure callback. An `error` message is returned to indicate the cause. |

**Example**

**Objective-C:**

```objc
- (void)modifyNickname:(NSString *)nickname {
	[[ThingSmartUser sharedInstance] updateNickname:nickname success:^{
		NSLog(@"updateNickname success");
	} failure:^(NSError *error) {
		NSLog(@"updateNickname failure: %@", error);
	}];
}
```

**Swift:**

```swift
func modifyNickname(_ nickName: String) {
    ThingSmartUser.sharedInstance()?.updateNickname(nickName, success: {
        print("updateNickname success")
    }, failure: { (error) in
        if let e = error {
            print("updateNickname failure: \(e)")
        }
    })
}
```

### Update user time zone

**API description**

```objective-c
- (void)updateTimeZoneWithTimeZoneId:(NSString *)timeZoneId
                             success:(nullable ThingSuccessHandler)success
                             failure:(nullable ThingFailureError)failure;
```

**Parameter description**

| Parameters | Description |
| ---- | ---- |
| timeZoneId | The time zone ID. Example: `Asia/Shanghai`. |
| success | The success callback. |
| failure | The failure callback. An `error` message is returned to indicate the cause. |

**Example**

**Objective-C:**

```objc
- (void)updateTimeZoneId:(NSString *)timeZoneId {
	[[ThingSmartUser sharedInstance] updateTimeZoneWithTimeZoneId:timeZoneId success:^{
		NSLog(@"update timeZoneId success");
	} failure:^(NSError *error) {
		NSLog(@"update timeZoneId failure: %@", error);
	}];
}
```

**Swift:**

```swift
func updateTimeZoneId(_ timeZoneId: String) {
    ThingSmartUser.sharedInstance()?.updateTimeZone(withTimeZoneId: timeZoneId, success: {
        print("update timeZoneId success")
    }, failure: { (error) in
        if let e = error {
            print("update timeZoneId failure: \(e)")
        }
    })
}
```

### Update user location

**API description**

```objective-c
- (void)updateLatitude:(double)latitude longitude:(double)longitude;
```

**Parameter description**

| Parameters | Description |
| ---- | ---- |
| latitude | The latitude of the user. |
| longitude | The longitude of the user. |

**Example**

**Objective-C:**

```objc
- (void)updateLocation {
  double latitude = 30.000;
  double longitude = 120.000;
  [[ThingSmartSDK sharedInstance] updateLatitude:latitude longitude:longitude];
}
```

**Swift:**

```swift
func updateLocation() {
  ThingSmartSDK.sharedInstance()?.updateLatitude(latitude, longitude: longitude);
}
```

### Update account-associated phone or email

**API description**

```objc
/// Change to bind a mobile phone number or an email address.
/// @param account A mobile phone number or an email address.
/// @param countryCode The country code.
/// @param code The verification code.
/// @param success Called when the task is finished.
/// @param failure Called when the task is interrupted by an error.
- (void)changBindAccount:(NSString *)account
                      countryCode:(NSString *)countryCode
                                  code:(NSString *)code
                             success:(nullable ThingSuccessHandler)success
                             failure:(nullable ThingFailureError)failure;
```

**Parameter description**

| Parameters | Description |
| ---- | ---- |
| account | The account, which can be a phone number or email address. |
| countryCode | The country code. |
| code | The verification code. |
| success | The success callback. |
| failure | The failure callback. An `error` message is returned to indicate the cause. |

**Example**

**Objective-C:**

```objc
[[ThingSmartUser sharedInstance] changBindAccount:@"example@example.com"
         countryCode:@"001"
                code:@"123456"
             success:^(id result) {
                 NSLog(@"Success: %@", result);
             } failure:^(NSError *error) {
                 NSLog(@"Error: %@", error.localizedDescription);
             }];
```

**Swift:**

```swift
ThingSmartUser.sharedInstance().changBindAccount("example@example.com",
                     countryCode: "001",
                     code: "123456",
                     success: { result in
                         print("Success: \(result)")
                     }, failure: { error in
                         print("Error: \(error.localizedDescription)")
                     })
```

## Log out or switch between accounts

**API description**

```objective-c
- (void)loginOut:(nullable ThingSuccessHandler)success
         failure:(nullable ThingFailureError)failure;
```

**Parameter description**

| Parameters | Description |
| ---- | ---- |
| success | The success callback. |
| failure | The failure callback. An `error` message is returned to indicate the cause. |

**Example**

**Objective-C:**

```objc
- (void)loginOut {
	[ThingSmartUser sharedInstance] loginOut:^{
		NSLog(@"logOut success");
	} failure:^(NSError *error) {
		NSLog(@"logOut failure: %@", error);
	}];
}
```

**Swift:**

```swift
func loginOut() {
    ThingSmartUser.sharedInstance()?.loginOut({
        print("logOut success")
    }, failure: { (error) in
        if let e = error {
            print("logOut failure: \(e)")
        }
    })
}
```

## Deactivate or delete account

**API description**

Deletes a user account. During the week following this delete operation, if the user is logged in again, the delete request is canceled. If not, the user is permanently disabled and all its information is deleted after this week.

```objective-c
- (void)cancelAccount:(nullable ThingSuccessHandler)success
              failure:(nullable ThingFailureError)failure;
```

**Parameter description**

| Parameters | Description |
| ---- | ---- |
| success | The success callback. |
| failure | The failure callback. An `error` message is returned to indicate the cause. |

**Example**

**Objective-C:**

```objc
- (void)cancelAccount {
	[ThingSmartUser sharedInstance] cancelAccount:^{
		NSLog(@"cancel account success");
	} failure:^(NSError *error) {
		NSLog(@"cancel account failure: %@", error);
	}];
}
```

**Swift:**

```swift
func cancelAccount() {
    ThingSmartUser.sharedInstance()?.cancelAccount({
        print("cancel account success")
    }, failure: { (error) in
        if let e = error {
            print("cancel account failure: \(e)")
        }
    })
}
```

<a id="session"></a>

## Handle session expiration

To ensure a good user experience, it is crucial to properly handle session expiration issues. Here are some common scenarios that might lead to session expiration:
- No activity for an extended period, exceeding 45 days without making any data requests.
- The account password is changed on another device while logged in.
- A single account is logged in on multiple devices, and exceeding the device limit will result in the earliest session being logged out.

In these situations, you need to listen for the `ThingSmartUserNotificationUserSessionInvalid` notification and guide the user to the login page for re-authentication.


:::info
When a session expires, SDKs earlier than v5.1 will receive multiple `ThingSmartUserNotificationUserSessionInvalid` notifications, causing your callback to be invoked multiple times and resulting in issues. It is recommended to implement **processing the notification only once** by using boolean variables or time windows.
:::

**Objective-C:**

```objc
- (void)loadNotification {
	[[NSNotificationCenter defaultCenter] addObserver:self selector:@selector(sessionInvalid) name:ThingSmartUserNotificationUserSessionInvalid object:nil];
}

- (void)sessionInvalid {
		NSLog(@"sessionInvalid");
		// Navigate to login page
		MyLoginViewController *vc = [[MyLoginViewController alloc] init];
		self.window.rootViewController = vc;
	  [self.window makeKeyAndVisible];
}
```

**Swift:**

```swift
func loadNotification() {
    NotificationCenter.default.addObserver(self, selector: #selector(sessionInvalid), name: NSNotification.Name(rawValue: "ThingSmartUserNotificationUserSessionInvalid"), object: nil)
}

@objc func sessionInvalid() {
    print("sessionInvalid")
    //Navigate to login page
		let vc = MyLoginViewController()
		window.rootViewController = vc
		window.makeKeyAndVisible()
}
```