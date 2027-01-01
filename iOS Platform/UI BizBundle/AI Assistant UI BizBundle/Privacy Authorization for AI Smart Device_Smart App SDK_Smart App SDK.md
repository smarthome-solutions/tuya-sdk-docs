# Privacy Authorization for AI Smart Device

# Privacy Authorization for AI Smart Device
## Overview

When customizing a device panel, you can trigger an AI privacy agreement check and parental verification as needed, and decide the subsequent device page flow based on the check results. This topic describes the development steps for implementing this capability by integrating the SDK: [integrate the component](#integration), [call the APIs](#invokeapi), and [handle the results](#process).


<a id="integration"></a>

## Integrate with component

This feature relies on the miniapp BizBundle. The following components must be integrated:

- `pod 'ThingSmartMiniAppBizBundle', '~>7.11.0'`
- `pod 'ThingSmartBaseKitBizBundle', '~> 7.11.0'`
- `pod 'ThingSmartBizKitBizBundle', '~> 7.11.0'`
- `pod 'ThingSmartHomeKitBizBundle', '~> 7.11.0'`
- `pod 'ThingSmartDeviceKitBizBundle', '~> 7.11.0'`

<a id="invokeapi"></a>

## Call APIs

Call the APIs once after the custom device panel page is displayed, passing in a non-empty product ID, device ID, and the `UIView` used to display the pop-up (the UIWindow of the current interface).

:::important
- Existing miniapp panels trigger the check on their own.
- Groups do not require this.
   :::

The following is an Objective-C example in the device page controller. The three `handlePrivacy...` methods are implemented by the caller and handle **continuing the device page flow**, **user rejection**, and **service unavailability**, respectively.


```objc
#import <ThingModuleManager/ThingModuleManager.h>
#import <ThingModuleServices/ThingMBoothDeviceGuideProtocol.h>

- (void)checkDevicePrivacyWithProductId:(NSString *)productId deviceId:(NSString *)deviceId {

    id<ThingMBoothDeviceGuideProtocol> service = [ThingModule serviceOfOptionalProtocol:@protocol(ThingMBoothDeviceGuideProtocol)];
    SEL selector = @selector(showDeviceAIAndChildPrivacyIfNeededWithProductId:deviceId:onView:completion:);
    if (![service respondsToSelector:selector]) return;

    __weak typeof(self) weakSelf = self;
    [service showDeviceAIAndChildPrivacyIfNeededWithProductId:productId deviceId:deviceId onView:self.view completion:^(ThingMBoothDevicePrivacyResult result) {
        switch (result) {
            case ThingMBoothDevicePrivacyResultSuccess:
                // Authorization granted
                break;
            case ThingMBoothDevicePrivacyResultDeclined:
                // User authorization not granted. Close the panel
                break;
        }
    }];
}
```


<a id="process"></a>

## Handle the results

Each call receives at most one result callback on the main thread. Subsequent page behavior is handled by the caller.

| Result | Caller handling |
| --- | --- |
| `ThingMBoothDevicePrivacyResultSuccess` | You can continue the device page flow. If the AI query fails, the AI prompt is skipped. This result is still returned after the parental verification check passes. |
| `ThingMBoothDevicePrivacyResultDeclined` | The user explicitly declined on any native prompt. The current pop-up has been dismissed, and the caller decides whether to exit the device page. |

No result callback is received if the parental verification status query fails, if the user returns from the miniapp without completing verification, or if this call is replaced by a subsequent call. If AI agreement submission fails, the native pop-up remains, and the user can retry or decline. Avoid using loading overlays that can only be dismissed by a result callback.