# Value-Added Services v2.0

# Value-Added Services v2.0
The Value-Added Services (VAS) UI BizBundle offers a range of IP camera (IPC) value-added services within the framework of IPC Value-Added Services v2.0. This BizBundle provides all the features needed by end users when purchasing and using value-added services, such as product display, placing orders, checking service details, and viewing order status.

By connecting to the IPC VAS BizBundle, you can easily integrate and use various value-added services, including IPC cloud storage, managed services, video inspection, 4G data plans, and AI event services.

:::important
- Before using the VAS UI BizBundles, please carefully read [Integrate with Framework](https://developer.tuya.com/en/docs/app-development/framework?id=Ka8j2895qdvtj).
- To use Value-Added Services v2.0, you need to update the SDK and UI BizBundle to version 5.17.0 or later.
:::

## Import header files

Import the required header files:

Objective-C

```objc
#import <UIKit/UIKit.h>
#import <ThingSmartCameraKit/ThingSmartCameraVAS.h>
#import <ThingSmartCameraKit/ThingSmartCameraMessageModel.h>
#import <ThingModuleManager/ThingModule.h> 
```

Swift

Add the following code to the `xxx_Bridging-Header.h` file:

```objc
#import <UIKit/UIKit.h>
#import <ThingSmartCameraKit/ThingSmartCameraVAS.h>
#import <ThingSmartCameraKit/ThingSmartCameraMessageModel.h>
#import <ThingModuleManager/ThingModule.h> 
```

### Things to note

- Make sure end users are logged in to your app before calling any interface.
- Check whether your device supports the specific value-added service before using the service. If you have any questions, contact your Tuya account manager.
- Navigate to the returned URL using `[ThingModule.routeService openRoute:response.url withParams:nil]`.
- Shared devices cannot purchase value-added services.

## Value-added services

**API description**

```objc
- (void)fetchValueAddedServiceUrlWithParams: (ThingSmartCameraVASParams *)params success: (nullable ThingSmartCameraVASSuccess)success failure: (nullable ThingSmartCameraVASFailure)failure
```

| Parameter | Type | Description |
| ---- | ---- | ---- |
| params | ThingSmartCameraVASParams | The request parameters. |
| success | ThingSmartCameraVASSuccess | The success callback. |
| failure | ThingSmartCameraVASFailure | The failure callback. |

**ThingSmartCameraVASParams**

| Field | Type | Description |
| ---- | ---- | ---- |
| spaceId | long long | The space ID, passing `homeId`. |
| languageCode | NSString | The standard language code. |
| hybridType | ThingCameraVASHybridType | The program type. |
| devId | NSString | The ID of the device. |
| categoryCode | ThingCameraVASCategoryCode | The VAS category code. |
| extInfo | NSDictionary | The extended information. |

**ThingCameraVASCategoryCode**

| Enum value| Description |
| ---- | ---- |
| ThingCameraVASCategoryCodeCloud | The cloud storage. |
| ThingCameraVASCategoryCodeAI | The intelligent services. |
| ThingCameraVASCategoryCodeInspection | The video inspection. |
| ThingCameraVASCategoryCodeTraffic | The 4G data traffic. |

## Inspection report page

**API description**

```objc
- (void)fetchInspectionDetailUrlWithParams: (ThingSmartCameraVASInspectionParams *)params success: (nullable ThingSmartCameraVASSuccess)success failure: (nullable ThingSmartCameraVASFailure)failure
```

| Parameter | Type | Description |
| ---- | ---- | ---- |
| params | ThingSmartCameraVASInspectionParams | The request parameters. |
| success | ThingSmartCameraVASSuccess | The success callback. |
| failure | ThingSmartCameraVASFailure | The failure callback. |

**ThingSmartCameraVASInspectionParams**

| Field | Type | Description |
| ---- | ---- | ---- |
| spaceId | long long | The space ID, passing `homeId`. |
| devId | NSString | The ID of the device. |
| time | NSInteger | The time, retrieved from `ThingSmartCameraMessageModel`. |
| reportId | NSString | The report ID, which is `inspectionReportId` in `extendParams` of `ThingSmartCameraMessageModel`. |
| languageCode | NSString | The standard language code such as `en`. |
| hybridType | ThingCameraVASHybridType | The program type. For more information, see below. |
| extInfo | NSDictionary | The extended information. |

**ThingCameraVASHybridType**

| Enum value | Description |
| ---- | ---- |
| ThingCameraVASHybridTypeH5 | The H5 page, **which is no longer updated. Use the miniapp.** |
| ThingCameraVASHybridTypeMiniApp | The miniapp. |
| ThingCameraVASHybridTypeUnknown | The unknown type, which indicates a service error. |

:::important
The H5 VAS BizBundle is no longer updated. Use the miniapp UI BizBundle for better performance and experience.
:::

**Sample code**

The following examples use the ID of the home where the device is located. When opening an inspection report, pass in the message model you actually received.

Objective-C

```objc
static void OpenVASRoute(NSString * _Nullable url) {
    if (url.length == 0) {
        return;
    }

    dispatch_async(dispatch_get_main_queue(), ^{
        [[ThingModule routeService] openRoute:url withParams:nil];
    });
}

static void OpenVASHome(long long homeId, NSString *devId) {
    ThingSmartCameraVASParams *params = [[ThingSmartCameraVASParams alloc]
        initWithSpaceId:homeId languageCode:@"zh"
             hybridType:ThingCameraVASHybridTypeMiniApp
           categoryCode:ThingCameraVASCategoryCodeCloud devId:devId extInfo:nil];

    [[ThingSmartCameraVAS new] fetchValueAddedServiceUrlWithParams:params
        success:^(id<ThingSmartCameraVASResponse> _Nullable response) {
            OpenVASRoute(response.url);
        } failure:^(NSError * _Nullable error) {
            // Handle the request failure in the app.
        }];
}

static void OpenInspectionReport(long long homeId, NSString *devId,
                                 ThingSmartCameraMessageModel *message) {
    id reportId = message.extendParams[@"inspectionReportId"];
    if (![reportId isKindOfClass:NSString.class] || [reportId length] == 0) {
        return;
    }

    ThingSmartCameraVASInspectionParams *params = [[ThingSmartCameraVASInspectionParams alloc]
        initWithSpaceId:homeId devId:devId languageCode:@"zh"
             hybridType:ThingCameraVASHybridTypeMiniApp
               reportId:reportId time:message.time extInfo:nil];

    [[ThingSmartCameraVAS new] fetchInspectionDetailUrlWithParams:params
        success:^(id<ThingSmartCameraVASResponse> _Nullable response) {
            OpenVASRoute(response.url);
        } failure:^(NSError * _Nullable error) {
            // Handle the request failure in the app.
        }];
}
```

Swift

```swift
func openVASRoute(_ url: String?) {
    guard let url, !url.isEmpty else { return }
    DispatchQueue.main.async {
        ThingModule.routeService()?.openRoute(url, withParams: nil)
    }
}

func openVASHome(homeId: Int64, devId: String) {
    let params = ThingSmartCameraVASParams(
        spaceId: homeId, languageCode: "zh", hybridType: .miniApp,
        categoryCode: .cloud, devId: devId, extInfo: nil
    )

    ThingSmartCameraVAS().fetchValueAddedServiceUrl(with: params, success: { response in
        openVASRoute(response?.url)
    }, failure: { error in
        // Handle the request failure in the app.
    })
}

func openInspectionReport(homeId: Int64, devId: String, message: ThingSmartCameraMessageModel) {
    guard let reportId = message.extendParams?["inspectionReportId"] as? String,
          !reportId.isEmpty else { return }

    let params = ThingSmartCameraVASInspectionParams(
        spaceId: homeId, devId: devId, languageCode: "zh", hybridType: .miniApp,
        reportId: reportId, time: message.time, extInfo: nil
    )

    ThingSmartCameraVAS().fetchInspectionDetailUrl(with: params, success: { response in
        openVASRoute(response?.url)
    }, failure: { error in
        // Handle the request failure in the app.
    })
}
```

## Cloud storage

### Check cloud storage support

Before proceeding to the cloud storage purchase page, verify whether your device supports the cloud storage service. For more information, see [Support for cloud storage](https://developer.tuya.com/en/docs/app-development/cloudstorage?id=Ka5vox6w0qiim#title-1-%E6%94%AF%E6%8C%81%E4%BA%91%E5%AD%98%E5%82%A8).

### View and play cloud videos

After activating cloud storage, you can view and play videos stored in the cloud. For more information about APIs, see [Cloud Storage](https://developer.tuya.com/en/docs/app-development/cloudstorage?id=Ka5vox6w0qiim).

## Get value-added service page (New)

With iOS IPC SDK (`ThingSmartCameraKit`) v7.6.0 or later, you can use `ThingSmartCameraVAS` to obtain the navigation URL by service category and page scenario. Before integration, complete the configuration of the iOS UI BizBundle framework and `ThingSmartCloudServiceBizBundle`. For more information, see [Value-Added Services UI BizBundle](https://developer.tuya.com/en/docs/app-development/cloudservice?id=Ka8qf8lis6dz9).

The pages actually available depend on device capabilities and platform configuration.

| Service | Mall homepage | Product page | Application page | Settings page |
| --- | --- | --- | --- | --- |
| Cloud Storage | Supported | Supported | — | Supported |
| AI Alert | Supported | Supported | Supported | Supported |
| AI Bird Identify | Supported | Supported | — | Supported |
| AI Device Patrol | Supported | Supported | Supported | Supported |
| AI Highlight Moments | Supported | Supported | Supported | Supported |
| Data Package Service | Supported | Supported | — | — |

**My Services**, **My Orders**, and **Redemption Code** are common entries and are available for all services in the table above.

### API description

```objc
- (void)fetchValueAddedServiceUrlV2WithParams:(ThingSmartCameraVASParamsV2 *)params
                                     success:(nullable ThingSmartCameraVASSuccess)success
                                     failure:(nullable ThingSmartCameraVASFailure)failure;
```


| Parameter | Type | Description |
| --- | --- | --- |
| `params` | `ThingSmartCameraVASParamsV2 *` | The page request parameters. |
| `success` | `ThingSmartCameraVASSuccess` | The success callback. Read the navigation URL from `response.url`. |
| `failure` | `ThingSmartCameraVASFailure` | The failure callback. An `NSError` is received. |

The SDK encodes the returned miniapp URL and assembles the route. Pass `response.url` directly to `ThingModule` route service to open it.

### Request parameters

Use `initWithHomeId:devId:categoryCode:sceneCode:extInfo:` to create `ThingSmartCameraVASParamsV2`. The initializer writes `homeId` into the parameter object's `spaceId`.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `homeId` | `long long` (`Int64` in Swift) | Yes | The ID of the home that a device belongs to. |
| `devId` | `NSString *` | Yes | The device ID. |
| `categoryCode` | `ThingCameraVASCategoryCode` | Yes | The service category code. |
| `sceneCode` | `ThingCameraVASSceneCode` | Yes | The page scene code. |
| `extInfo` | `NSDictionary *` | No | The page extension parameters. Pass `nil` if there are none. |

### Service category code

| iOS constant | Code value | Service |
| --- | --- | --- |
| `ThingCameraVASCategoryCodeCloud` | `security_cloud_service` | Cloud Storage |
| `ThingCameraVASCategoryCodeAIAlert` | `ai_alert` | AI Alert |
| `ThingCameraVASCategoryCodeAI` | `ai_service` | AI Bird Identify |
| `ThingCameraVASCategoryCodeInspection` | `ai_inspection_service` | AI Device Patrol |
| `ThingCameraVASCategoryCodeHighlightMoments` | `ai_highlight_moments` | AI Highlight Moments |
| `ThingCameraVASCategoryCodeTraffic` | `traffic_service` | Data Package Service |

### Page scene code

| iOS constant | Code value | Page |
| --- | --- | --- |
| `ThingCameraVASSceneCodeHomePage` | `homePage` | VAS mall homepage |
| `ThingCameraVASSceneCodeCommodityPage` | `commodityPage` | VAS mall product page |
| `ThingCameraVASSceneCodeApplicationPage` | `applicationPage` | Application page |
| `ThingCameraVASSceneCodeSetupPage` | `setupPage` | Settings page |
| `ThingCameraVASSceneCodeServicePage` | `servicePage` | My services |
| `ThingCameraVASSceneCodeOrderPage` | `orderPage` | My orders |
| `ThingCameraVASSceneCodeRedeemPage` | `redeemPage` | Redemption code |
| String-based scene code | `subscribePage` | The subscription page. Its availability depends on platform configuration. |

When opening **My Orders**, you can pass the string parameter `activityKey` in `extInfo`. Pass `order` to display the **Orders** tab, or pass `sub` to display the **Subscription Plans** tab. If omitted, the **Orders** tab is displayed by default.

### Example

The following example opens the Cloud Storage mall homepage. To go directly to the **Subscription Plans** tab of **My Orders**, set the scene to `ThingCameraVASSceneCodeOrderPage` (`.orderPage` in Swift) and pass a dictionary with `activityKey` set to `sub` in `extInfo`. The example uses the route helper method described earlier.


**Objective-C**

```objc
static void OpenCloudStorageHome(long long homeId, NSString *devId) {
    ThingSmartCameraVASParamsV2 *params = [[ThingSmartCameraVASParamsV2 alloc]
        initWithHomeId:homeId
                 devId:devId
          categoryCode:ThingCameraVASCategoryCodeCloud
             sceneCode:ThingCameraVASSceneCodeHomePage
               extInfo:nil];

    ThingSmartCameraVAS *vas = [[ThingSmartCameraVAS alloc] init];
    [vas fetchValueAddedServiceUrlV2WithParams:params
        success:^(id<ThingSmartCameraVASResponse> _Nullable response) {
            OpenVASRoute(response.url);
        } failure:^(NSError * _Nullable error) {
            // Handle the request failure in the app.
        }];
}
```

**Swift**

```swift
func openCloudStorageHome(homeId: Int64, devId: String) {
    let params = ThingSmartCameraVASParamsV2(
        homeId: homeId,
        devId: devId,
        categoryCode: .cloud,
        sceneCode: .homePage,
        extInfo: nil
    )

    let vas = ThingSmartCameraVAS()
    vas.fetchValueAddedServiceUrlV2(withParams: params, success: { response in
        openVASRoute(response?.url)
    }, failure: { error in
        // Handle the request failure in the app.
    })
}
```