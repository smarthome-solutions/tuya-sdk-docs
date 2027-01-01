# Custom Third-Party Voice Skill Interface

# Custom Third-Party Voice Skill Interface
Tuya provides BizBundles for integrating third-party voice skills. Currently, UI BizBundles are available for **Amazon Alexa** and **Google Assistant** voice skills and UI pages. 

<img src="https://images.tuyacn.com/content-platform/hestia/17240383777afebdf3bfc.PNG" height="450"  style="display:inline;">  <img src="https://images.tuyacn.com/content-platform/hestia/17240383776859b1407b5.PNG" height="450" style="display:inline;">

## Authorization process

A complete authorization process goes through four interfaces: pre-authorization, authorization confirmation, authorization completion, and accounting unlinking.

<img src="https://images.tuyacn.com/content-platform/hestia/17240383777afebdf3bfc.PNG" height="450"  style="display:inline;"> <img src="https://images.tuyacn.com/content-platform/hestia/1724038377d4740f18c8b.PNG" height="450"  style="display:inline;"> 

<img src="https://images.tuyacn.com/content-platform/hestia/17240383789b2f876f095.PNG" height="450"  style="display:inline;"> <img src="https://images.tuyacn.com/content-platform/hestia/17240383786d37b362596.PNG" height="450"  style="display:inline;">

Tuya has developed a configuration plugin particularly for users to customize UI elements as needed. The following section describes the plugin and presents a demo.

## API

```swift
enum ThingVoiceServiceType {
  case amazonAlexa
  case googleHome
}

public protocol ThingValueAddedServicePlugAPIProtocol {

    optional func preAuthorizationIcon(_ type: ThingVoiceServiceType) -> UIImage?
    optional func preAuthorizationImage(_ type: ThingVoiceServiceType) -> UIImage?
    optional func preAuthorizationDetail(_ type: ThingVoiceServiceType) -> String?

    optional func authorizationConfirmIcon(_ type: ThingVoiceServiceType) -> UIImage?
    optional func authorizationConfirmAppName(_ type: ThingVoiceServiceType) -> String?
    optional func authorizationConfirmTitle(_ type: ThingVoiceServiceType) -> String?
    optional func authorizationConfirmTipsTitle(_ type: ThingVoiceServiceType) -> String?
    optional func authorizationConfirmTipsDetail(_ type: ThingVoiceServiceType) -> String?

    optional func didAuthorizationIcon(_ type: ThingVoiceServiceType) -> UIImage?
    optional func didAuthorizationTitle(_ type: ThingVoiceServiceType) -> String?
    optional func didAuthorizationTipsTitle(_ type: ThingVoiceServiceType) -> String?
    optional func didAuthorizationTipsDetail(_ type: ThingVoiceServiceType) -> String?

    optional func authorizationUnbindIcon(_ type: ThingVoiceServiceType) -> UIImage?
    optional func authorizationUnbindTitle(_ type: ThingVoiceServiceType) -> String?
    optional func authorizationUnbindTipsTitle(_ type: ThingVoiceServiceType) -> String?
    optional func authorizationUnbindTipsDetails(_ type: ThingVoiceServiceType) -> [String]?
}

```

### Pre-authorization

Three UI elements can be configured.

<img src="https://images.tuyacn.com/content-platform/hestia/1724039470feed414aa23.png" height="450">

```swift
    optional func preAuthorizationIcon(_ type: ThingVoiceServiceType) -> UIImage?
    optional func preAuthorizationImage(_ type: ThingVoiceServiceType) -> UIImage?
    optional func preAuthorizationDetail(_ type: ThingVoiceServiceType) -> String?
```

### Authorization confirmation

Five UI elements can be configured.

<img src="https://images.tuyacn.com/content-platform/hestia/172403947024c35bb6f33.png" height="450">

```swift
    optional func authorizationConfirmIcon(_ type: ThingVoiceServiceType) -> UIImage?
    optional func authorizationConfirmAppName(_ type: ThingVoiceServiceType) -> String?
    optional func authorizationConfirmTitle(_ type: ThingVoiceServiceType) -> String?
    optional func authorizationConfirmTipsTitle(_ type: ThingVoiceServiceType) -> String?
    optional func authorizationConfirmTipsDetail(_ type: ThingVoiceServiceType) -> String?
```

### Authorization completion

Four UI elements can be configured.

<img src="https://images.tuyacn.com/content-platform/hestia/172403947086a01edb312.png" height="450">

```swift
    optional func didAuthorizationIcon(_ type: ThingVoiceServiceType) -> UIImage?
    optional func didAuthorizationTitle(_ type: ThingVoiceServiceType) -> String?
    optional func didAuthorizationTipsTitle(_ type: ThingVoiceServiceType) -> String?
    optional func didAuthorizationTipsDetail(_ type: ThingVoiceServiceType) -> String?
```

### Account unlinking

Four UI elements can be configured.

<img src="https://images.tuyacn.com/content-platform/hestia/172403947071339af4f60.png" height="450">

```swift
    optional func authorizationUnbindIcon(_ type: ThingVoiceServiceType) -> UIImage?
    optional func authorizationUnbindTitle(_ type: ThingVoiceServiceType) -> String?
    optional func authorizationUnbindTipsTitle(_ type: ThingVoiceServiceType) -> String?
    optional func authorizationUnbindTipsDetails(_ type: ThingVoiceServiceType) -> [String]?
```

## Customization

* Customize a new class to implement the protocol `ThingValueAddedServicePlugAPIProtocol`:

    ```swift
    import ThingValueAddedServicePlugAPI

    class ThingValueAddedServicePlugAPIProtocolImpl: NSObject {
    }

    extension ThingValueAddedServicePlugAPIProtocolImpl: ThingValueAddedServicePlugAPIProtocol {
    }
    ```

* Register service:

    ```swift
    ThingSmartBizCore.sharedInstance().registerService(ThingValueAddedServicePlugAPIProtocol.self, with: ThingValueAddedServicePlugAPIProtocolImpl.self)
    ```

* Implement method as needed:

    ```swift
    extension ThingValueAddedServicePlugAPIProtocolImpl: ThingValueAddedServicePlugAPIProtocol {

        func preAuthorizationIcon(_ type: ThingVoiceServiceType) -> UIImage? {
            if (type == .amazonAlexa) {
                return UIImage(named: "icon");
            }else{
                return UIImage(named: "bannerBanner");
            }
        }

        func preAuthorizationImage(_ type: ThingVoiceServiceType) -> UIImage? {
            if (type == .amazonAlexa) {
                return UIImage(named: "banner");
            }else{
                return UIImage(named: "iconGoogle");
            }
        }

        func preAuthorizationDetail(_ type: ThingVoiceServiceType) -> String? {
            if (type == .amazonAlexa) {
                return "preAuthorizationDetail alexa";
            }else{
                return "preAuthorizationDetail google";
            }
        }

        func authorizationConfirmIcon(_ type: ThingVoiceServiceType) -> UIImage? {
            if (type == .amazonAlexa) {
                return UIImage(named: "icon");
            }else{
                return UIImage(named: "iconGoogle");
            }
        }

        func authorizationConfirmAppName(_ type: ThingVoiceServiceType) -> String? {
            if (type == .amazonAlexa) {
                return "alexa";
            }else{
                return "google";
            }
        }

        func authorizationConfirmTitle(_ type: ThingVoiceServiceType) -> String? {
            if (type == .amazonAlexa) {
                return "alexa";
            }else{
                return "google";
            }
        }

        func authorizationConfirmTipsTitle(_ type: ThingVoiceServiceType) -> String? {
            if (type == .amazonAlexa) {
                return "alexa tips";
            }else{
                return "google tips";
            }
        }

        func authorizationConfirmTipsDetail(_ type: ThingVoiceServiceType) -> String? {
            if (type == .amazonAlexa) {
                return "alexa detail";
            }else{
                return "google detail";
            }
        }

        func didAuthorizationIcon(_ type: ThingVoiceServiceType) -> UIImage? {
            if (type == .amazonAlexa) {
                return UIImage(named: "icon");
            }else{
                return UIImage(named: "iconGoogle");
            }
        }

        func didAuthorizationTitle(_ type: ThingVoiceServiceType) -> String? {
            if (type == .amazonAlexa) {
                return "alexa title";
            }else{
                return "google title";
            }
        }

        func didAuthorizationTipsTitle(_ type: ThingVoiceServiceType) -> String? {
            if (type == .amazonAlexa) {
                return "alexa tips title";
            }else{
                return "google tips title";
            }
        }

        func didAuthorizationTipsDetail(_ type: ThingVoiceServiceType) -> String? {
            if (type == .amazonAlexa) {
                return "alexa tips detail";
            }else{
                return "google tips detail";
            }
        }

        func authorizationUnbindIcon(_ type: ThingVoiceServiceType) -> UIImage? {
            if (type == .amazonAlexa) {
                return UIImage(named: "icon");
            }else{
                return UIImage(named: "iconGoogle");
            }
        }

        func authorizationUnbindTitle(_ type: ThingVoiceServiceType) -> String? {
            if (type == .amazonAlexa) {
                return "alexa";
            }else{
                return "google";
            }
        }

        func authorizationUnbindTipsTitle(_ type: ThingVoiceServiceType) -> String? {
            if (type == .amazonAlexa) {
                return "alexaTipsTitle";
            }else{
                return "googleTipsTitle";
            }
        }

        func authorizationUnbindTipsDetails(_ type: ThingVoiceServiceType) -> [String]? {
            if (type == .amazonAlexa) {
                return ["authorizationUnbindTipsDetails"];
            }else{
                return ["authorizationUnbindTipsDetails", "authorizationUnbindTipsDetails"];
            }
        }
    }
    ```