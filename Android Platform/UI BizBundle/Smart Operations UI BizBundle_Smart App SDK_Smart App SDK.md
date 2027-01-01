# Smart Operations UI BizBundle

# Smart Operations UI BizBundle
A range of UI components for marketing is provided to support [operational plans](https://developer.tuya.com/en/docs/iot/operation-plan?id=Kb6xsbbtkydd5), including pop-ups, banners, splash screens, review requests, and app push.

You can deliver targeted marketing messages to the right audience using the smart operations platform while monitoring your efforts in real time, enhancing key metrics and overall performance.

Features

- Splash screen: Display ads when the app is launching.

    <img src="https://images.tuyacn.com/content-platform/hestia/172119907123392949d2b.png" width="">

- Banner: Display banner ads.

    <img src="https://images.tuyacn.com/content-platform/hestia/17216426427dbdbf3fe30.png" width="">

- Pop-up: Display pop-up ads with customizable titles, content, and buttons.

    <img src="https://images.tuyacn.com/content-platform/hestia/1721198907a1b20cbc391.png" width="">

- Review request: Encourage users to rate and review the app.

    <img src="https://images.tuyacn.com/content-platform/hestia/1721199112c735eda823d.png" width="">

- App push: Push advertising.

    <img src="https://images.tuyacn.com/content-platform/hestia/17211991982b54f403854.png" width="">

## Integrate with the UI BizBundle

### Create a project

Integrate Smart Life App SDK for Android into your project with Android Studio and add the [BizBundle framework](https://developer.tuya.com/en/docs/app-development/integration?id=Ka8qhzk13vkfq) to your project.

### Configure `build.gradle` of module

```gradle
dependencies {
    api enforcedPlatform("com.thingclips.smart:thingsmart-BizBundlesBom:${biz_bom_version}")
    api "com.thingclips.smart:thingsmart-bizbundle-marketing"
    implementation 'com.thingclips.smart:thingsmart-analysis-sdk:6.7.0'
    api "com.thingclips.smart:thingsmart:${sdk_version}}"
}
```

## Methods

The SDK capabilities described in this topic must be used alongside the smart operations platform.
- For more information about the platform, see [Manage Operational Plan](https://developer.tuya.com/en/docs/iot/operation-plan?id=Kb6xsbbtkydd5).
- For more information about the app development, see the [demo](https://github.com/tuya/tuya-ui-bizbundle-android-demo/tree/main/marketing).

:::important
Use the marketing feature only after the user has agreed to the app's privacy policy and permitted the Tuya Developer Platform to collect and analyze their data.
:::

### Manage access to user data

After the user agrees to the privacy policy, proactively call the data analytics authorization API to request the necessary permission. This section describes operations related to user data authorization.

#### Enable data analytics authorization

```java
PrivacyAuthorizationManager.getInstance().openAuthorization(new IStatusChangeCallback() {
            @Override
            public void onSuccess() { }

            @Override
            public void onError(String errorCode, String errorMsg) { }
        });
```

#### Disable data analytics authorization

```java
PrivacyAuthorizationManager.getInstance().closeAuthorization(new IStatusChangeCallback() {
            @Override
            public void onSuccess() { }

            @Override
            public void onError(String errorCode, String errorMsg) { }
        });
```

#### Request authorization status

```java
PrivacyAuthorizationManager.getInstance().checkAuthorization(new IAuthorizationStatusCheckCallback() {
            @Override
            public void onSuccess(boolean hasAlreadyOperation, boolean authorizationStatus) {

            }

            @Override
            public void onError(String errorCode, String errorMessage) {

            }
        });
```

`IAuthorizationStatusCheckCallback` callback parameters:

| Parameter | Description |
| ---- | ---- |
| hasAlreadyOperation | <ul><li>`false`: The user has not operated the authorization. You need to prompt them to grant permission.</li><li> `true`: The user has operated the authorization.</li></ul> |
| authorizationStatus | User authorization status recorded on the server. |

#### Get authorization status cached locally

```java
boolean status = PrivacyAuthorizationManager.getInstance().currentAuthorizationStatus();
```

### Initialize marketing ad data

Pull marketing ad data during the initialization of the smart operations platform, including splash screen and banner ads.

:::important
Advertising data can only be accessed if the user has granted permission for data analytics.
:::

```java
AdvertisementManager.initData();
```

### Destroy marketing ad data

When the marketing ad service is no longer needed, such as when the account logs out, it is recommended to perform a destroy operation.

```java
AdvertisementManager.unInit();
```

### Splash screen ads

After initializing the marketing ad data, you can display the splash screen view using the following method.

**Get splash screen ads**

```java
IAdSplashView view  =  AdvertisementManager.getAdSplashView(activity);
```

| Parameter | Description |
| ---- | ---- |
| activity | The `activity` for the target splash screen ad. |

**Display splash screen ads**

```java
view.showSplashView(this, new OnADSplashViewActionListener() {
            @Override
            public void onADSplashImageClick(String actionUrl) {
                if (TextUtils.isEmpty(actionUrl)) {
                    return;
                }
                //Set your app's scheme when initializing the app
                //UrlRouter.setScheme("smartlife");
                AdRoute.multiRoute(SplashActivity.this, actionUrl);
            }

            @Override
            public void onADSplashViewDismiss(boolean initiativeDismiss) {
                //Do something by yourself
                finish();
            }
        });
```

| Parameter | Description |
| ---- | ---- |
| actionUrl | The URL that redirects users when they tap the splash screen. |

### Banner ads

After initializing the marketing ad data, you can get the marketing banner view using the following method.

```java
View bannerView = AdvertisementManager.getADBannerView(context, pushTarget);
```

| Parameter | Description |
| ---- | ---- |
| context | The context. |
| pushTarget | The page type that supports banners, for example, the **Me**, **Home**, and **Scene** pages. You can customize the banner display on the target page. |

**How to set up ads**

<img src="https://images.tuyacn.com/content-platform/hestia/1721200310c81e4598469.png" width="">

**How to display banner ads**

Add the `bannerView` to the target view container.

### Pop-up ads

The pop-ups display marketing ads and app review requests, but they only function after users grant permission for data analytics. After the marketing push services are configured on the smart operations platform, pop-ups and review requests will automatically appear without needing to implement the UI view.

#### Initialize marketing push service

```java
MarketingPushManager.init();
```

#### Specify the target page for ads

```java
MarketingPushManager.pushTargetActivity(pushTarget, activity);
```

| Parameter | Description |
| ---- | ---- |
| pushTarget | The page type that supports pop-up ads, for example, the **Me**, **Home**, and **Scene** pages. You can customize the banner display on the target page. |
| activity | The context of the target page for displaying the pop-up ad. When this page is shown in the foreground, it will check for pop-up ads to display. |

#### Destroy marketing push service

When the marketing push service is no longer needed, such as when the account logs out, it is recommended to perform a destroy operation.

```java
MarketingPushManager.unInit();
```

### App push ads

The app push ads can work properly after users grant permission for data analytics. For more information about the push channels, see [Integrate with Push Notifications](https://developer.tuya.com/en/docs/app-development/push?id=Ka6ki8ipunvb8).

#### Parse push messages

The push messages configured in the smart operations platform are strings. This method converts the string into an object for easier content comprehension.

```java
MarketingPushBean pushBean = MarketingPushManager.parsePushNotificationMessage(message);
```

| Parameter | Description |
| ---- | ---- |
| message | The message content. |

#### Handle ad tap event

You can navigate using this method if you configure links or redirections for ads on the smart operations platform.

```java
MarketingPushManager.clickPushNotification(context, pushBean);
```

| Parameter | Description |
| ---- | ---- |
| context | The context. |
| pushBean | The parsed object of the push message. |

**How to configure app push**

<img src="https://images.tuyacn.com/content-platform/hestia/172129051567c5cf98713.png" width="">