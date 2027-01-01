# Smart Operations UI BizBundle

# Smart Operations UI BizBundle

If you have never integrated a UI BizBundle, see [Integrate with Framework](https://developer.tuya.com/en/docs/app-development/framework?id=Ka8j2895qdvtj) for the prerequisites.

## Features

A range of UI components for marketing is provided to support [operational plans](https://developer.tuya.com/en/docs/iot/operation-plan?id=Kb6xsbbtkydd5). These components include pop-ups, banners, splash screens, review requests, and app push.

You can deliver targeted marketing messages to the right audience using the smart operations platform while monitoring your efforts in real time, enhancing key metrics and overall performance.


- Pop-up: Display pop-up ads with customizable titles, content, and buttons.

    <img src="https://images.tuyacn.com/content-platform/hestia/1721100685d51d105b048.png" width="">

- Banner: Display banner ads.

    <img src="https://images.tuyacn.com/content-platform/hestia/17216426427dbdbf3fe30.png" width="">

- Splash screen: Display ads when the app is launching.

    <img src="https://images.tuyacn.com/content-platform/hestia/17211007309b8a39b3eea.png" width="">

- Review request: Encourage users to rate and review the app.

    <img src="https://images.tuyacn.com/content-platform/hestia/172110075415c41560d3b.png" width="">

- App push: Push advertising.

    <img src="https://images.tuyacn.com/content-platform/hestia/1721100763461ed836b24.png" width="">

## Integrate BizBundle

Add the components of the Device Control UI BizBundle to the `Podfile` and run the command `pod update`.

```ruby
source "https://github.com/tuya/tuya-pod-specs"
source 'https://cdn.cocoapods.org/'

platform :ios, '11.0'

target 'your_target_name' do
  pod 'ThingSmartMarketingBizBundle'
end
```

## Things to note

The SDK capabilities described in this topic must be used alongside the smart operations platform. For more information about the platform, see [Manage Operational Plan](https://developer.tuya.com/en/docs/iot/operation-plan?id=Kb6xsbbtkydd5).

You can set up various types of advertising using the smart operations platform.

<img src="https://images.tuyacn.com/content-platform/hestia/1721101118000006f3d7d.png" width="">

## Methods

### Initialization

The initialization is used to launch the required services to ensure the app can respond to MQTT messages from the platform in real time.

Call the `prepareWithConfig:` method in `ThingSmartMarketingServiceProtocol` to initialize. See the [demo](https://github.com/tuya/tuya-bizbundle-ios-sdk-sample-objc/blob/main/tuya-bizbundle-ios-sample-objc/ViewController/Marketing/MarketingDemoHomeViewController.m) for details. The input parameter is `[ThingSmartMarketingServiceConfig sdkConfig]` to launch the module.

**Stop real-time response**

You can stop receiving MQTT messages using the `endFetchData` method in `ThingSmartMarketingServiceProtocol` and resume them with `startFetchDataWithCompletion:`. This method is used when users log out.

### Manage access to user data

:::important
The app's marketing features, such as pop-ups and banners, as well as the smart operations platform features such as statistics, will function properly after you have the user's permission. To ensure compliance, you must implement a UI that prompts the user to confirm authorization.
:::

See the [demo](https://github.com/tuya/tuya-bizbundle-ios-sdk-sample-objc/blob/main/tuya-bizbundle-ios-sample-objc/ViewController/Marketing/MarketingDemoHomeViewController.m) code and call `setAuthorityManagementStatusWithDataAuthorization:completion:` to enable authorization. You can revoke the authorization and check its status.

### Display page

If your app has multiple tabs, you can display ads in each tab separately. Call the `togglesSelectedPage:` method in `ThingSmartMarketingServiceProtocol` to switch ads.

For example, when you switch to the **Home** page, call `togglesSelectedPage:ThingMarketingNativePageHome`. When switching to the **Me** page, call `togglesSelectedPage:ThingMarketingNativePageMine`. You can currently configure up to three separate tabs for ads.

<img src="https://images.tuyacn.com/content-platform/hestia/172111111667ad66e2203.png" width="">

### Ad UI components

- For the banner, see the [demo](https://github.com/tuya/tuya-bizbundle-ios-sdk-sample-objc/blob/main/tuya-bizbundle-ios-sample-objc/ViewController/Marketing/MarketingDemoHomeViewController.m) code. Call `getBannerViewController` in `ThingSmartMarketingServiceProtocol` to get `ThingMarketingBannerViewControllerProtocol` and then retrieve `UIView` using `marketingBanner`.

- For the splash screen, see the [demo](https://github.com/tuya/tuya-bizbundle-ios-sdk-sample-objc/blob/main/tuya-bizbundle-ios-sample-objc/ViewController/Marketing/MarketingDemoHomeViewController.m) code. Call `getSplashModel` in `ThingSmartMarketingServiceProtocol` and then get `UIViewController` using `ThingSmartSplashViewControllerProtocol`.


- For the app push, see the [demo](https://github.com/tuya/tuya-bizbundle-ios-sdk-sample-objc/blob/main/tuya-bizbundle-ios-sample-objc/AppDelegate.m#L122) code. The method `trackPushNotificationClickWithUserInfo:` in `ThingSmartMarketingServiceProtocol` enables the smart operations platform to detect when a push notification is tapped and subsequently open a pre-configured page, as shown below:

    <img src="https://images.tuyacn.com/content-platform/hestia/1721108042be56f8459cc.png" width="">

### Pop-up ads

The app push, pop-ups, and review requests are displayed passively without the need for any proactive method calls. After `startFetchDataWithCompletion` is called, the SDK will respond in real time. By default, the SDK automatically displays pop-up ads when in real-time response mode.