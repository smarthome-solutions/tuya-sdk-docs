# Hey Tuya BizBundle

# Hey Tuya BizBundle
The Hey Tuya BizBundle adds an AI assistant chat interface to your app. Users can interact through text, voice input, images, and file attachments, and use device control, scene operations, knowledge Q&A, and information queries based on the services enabled for the app.

## Billing

:::info
**The Hey Tuya BizBundle has no separate integration fee. AI chat is billed in credits based on actual usage.** Brands and developers can choose a payment model that suits their business:

- **Brand/developer pays:** Purchase Hey Tuya credit packs as needed on the [Tuya Value-Added Services platform](https://www.tuya.com/vas/commodity/POINTS_PLAN_ON_DEMAND) to top up the account. Credits consumed by end users' AI chat requests are deducted from the account balance based on actual usage.
- **End user pays:** Users purchase subscriptions in the app. Tuya and the brand or developer share subscription revenue at the agreed ratio.

The BizBundle is currently in limited testing. To participate, contact your Tuya business or operations representative.
:::

## Features

You can open the AI chat page from custom entry points, prefill or automatically send content, and pass a product ID (PID) for product-specific conversations. You can also customize assistant images, welcome text, input placeholders, the Plus subscription entry, and the AIBar display style on device panels.

### Chat interactions

| Capability | Description |
| --- | --- |
| Text chat | Ask questions in natural language, continue multi-turn conversations with context, and view AI responses. |
| Voice input | Speak a question on the chat page. The recognized text is used in the conversation. Microphone permission is required. |
| Image attachments | Select images from the photo library or take photos, then ask questions with accompanying text. Camera and photo library access require the permissions specified by the operating system. |
| File attachments | Upload files as conversation material and ask questions about their content. Availability, supported formats, file counts, and size limits depend on the current service configuration and on-screen guidance. |
| Chat history | View past conversations and reopen them to continue chatting. |
| Response display | Display text or cards for devices, scenes, and other features based on the response. View sources when web search responses include citations. |

Voice input submits questions to the conversation. Live real-time voice calls are not available in this release.

### Smart home capabilities

| Capability | Description | Example |
| --- | --- | --- |
| Device queries and control | Query device information and status, and perform supported control operations on devices the user can access in the current home. | “What lights are in the living room?” “Turn off the bedroom lights.” |
| Device usage Q&A | Answer device usage questions using product context and associated knowledge content. Configured device panel skills are supported. | “How do I use this device?” |
| Scene control | Find and run existing tap-to-run scenes through chat. | “Run the Arrive Home scene.” |
| Scene creation | Help create automation scenes from natural-language descriptions of trigger conditions and actions. | “Turn off the living room lights at 10 PM every day.” |

These examples illustrate how users interact with the assistant. Supported operations depend on device capabilities, user permissions, scene capabilities, and the AI services enabled for the app.

Device and scene capabilities require the corresponding SDKs or BizBundles, a logged-in user, and the current home context. The AI assistant reuses the app's existing device, home, and scene capabilities. Integrating the AI chat interface alone does not integrate these capabilities.

### Knowledge Q&A and information queries

| Capability | Description | Example |
| --- | --- | --- |
| Knowledge Q&A | Answer general knowledge questions and use knowledge base content associated with the app on the platform. | “Explain how to use this product.” |
| Web search | Search the internet during a conversation and display sources when citations are returned. | “Find the latest energy-saving tips.” |
| Weather queries | Get weather information for a specified location. | “What's the weather in Hangzhou today?” |
| Location queries | Find places or location-related information. Using the current location requires the user's location permission. | “What parks are nearby?” |

These capabilities are provided by platform services. Availability depends on the services enabled for the app and the cloud configuration. Knowledge base creation, content maintenance, and association are configured on the platform, not through this BizBundle's UI configuration APIs.

## Entry points and customization

The BizBundle supports the following entry points and UI settings. Parameters and examples are provided below.

| Setting | Supported configuration |
| --- | --- |
| Custom entry points | Open the AI chat page from your app's buttons, list items, or other entry points. |
| Initial question | Prefill the input field or automatically send valid initial content when the page opens. |
| Product context | Pass a product PID for product-specific conversations. A PID identifies a product, not a device. It neither selects a specific device nor grants permission to operate devices. |
| Assistant images | Set the assistant entry logo and the chat title logos for light and dark modes. |
| Localized text | Set localization keys for the introductory welcome animation and input placeholder. |
| Plus subscription entry | Control the BizBundle's subscription entry and replace the subscription entry and membership badges. Visibility remains subject to service availability. |
| Device panel AIBar | Append AIBar at the bottom of supported device panels or display it as a floating entry, with display exceptions configured by product PID. |

AIBar applies to device panels that support it. The BizBundle does not automatically add AIBar to arbitrary custom pages. Use the page navigation API to add your own chat entry points.

## Add dependencies

In an iOS project that already integrates **SmartLife App SDK** and the UI BizBundle framework, add the Hey Tuya BizBundle to your `Podfile`, then run `pod update`:

```ruby
source 'https://github.com/tuya/tuya-pod-specs.git'
source 'https://cdn.cocoapods.org/'
platform :ios, '14.0'

target 'your_target_name' do
  # Tuya SDK
  pod 'ThingSmartHomeKit'
  # AI chat UI BizBundle
  pod 'ThingAIRecomBizBundle'
end
```

Use a BizBundle version compatible with your project's SDK, and open the project through the generated `.xcworkspace` file.

## Service protocol

The Hey Tuya BizBundle implements `ThingAIRecomModuleProtocol` to provide its services. See `ThingAIRecomModuleProtocol.h` in `ThingModuleServices` for the public models and APIs. The main methods are:

```objc
#import <UIKit/UIKit.h>

@class ThingAIRecomBizConfig;
@class ThingAIRecomPageOptions;

@protocol ThingAIRecomModuleProtocol <NSObject>

/// Configure AIRecom before presenting its UI. Pass nil to use the defaults.
- (void)configureAIRecomWithConfig:(nullable ThingAIRecomBizConfig *)aiRecomConfig;

/// Open the AI chat page. Pass nil for a generic page with an empty input box.
- (void)gotoAIRecomPageWithOptions:(nullable ThingAIRecomPageOptions *)options;

@end
```

:::info
Neither method returns a value.
:::

## Usage notes

- Plus is a paid in-app subscription. Users can subscribe through the subscription entry when it is enabled and the current service supports subscriptions.
- The BizBundle uses fixed, built-in theme colors. Custom theme colors are not supported.
- Call configuration and navigation methods on the main thread.
- For the default appearance and behavior, no configuration call is needed. Apply custom configuration before first displaying the AI chat page or AIBar.
- The configuration method copies the supplied model. Later changes to that model do not update the configuration automatically. Pass the complete custom configuration on each subsequent call. Views already displayed do not refresh automatically.

## Open the AI chat page

Get the service through `ThingSmartBizCore`. Call `gotoAIRecomPageWithOptions:` to open the AI chat page. Pass `nil` to open a generic page with no product context or prefilled input.

**Objective-C**

```objc
#import <ThingModuleServices/ThingAIRecomModuleProtocol.h>
#import <ThingSmartBizCore/ThingSmartBizCore.h>

id<ThingAIRecomModuleProtocol> impl = [[ThingSmartBizCore sharedInstance] serviceOfProtocol:@protocol(ThingAIRecomModuleProtocol)];
if ([impl respondsToSelector:@selector(gotoAIRecomPageWithOptions:)]) {
    [impl gotoAIRecomPageWithOptions:nil];
}
```

**Swift**

```swift
import ThingModuleServices
import ThingSmartBizCore

guard let impl = ThingSmartBizCore.sharedInstance().service(of: ThingAIRecomModuleProtocol.self) as? ThingAIRecomModuleProtocol else {
    return
}
impl.gotoAIRecomPage(with: nil)
```

### Add content and product context

Use `ThingAIRecomPageOptions` to prefill content, control automatic sending, and optionally pass a product PID. All fields are optional.

| Field | Type | Default value | Description |
| --- | --- | --- | --- |
| `content` | `NSString *` | `nil` | Text to prefill in the input field. `nil` or an empty string leaves the field unfilled. |
| `send` | `BOOL` | `NO` | Indicates whether to send automatically. Automatic sending occurs only when this is `YES` and `content` contains non-whitespace characters. |
| `pid` | `NSString *` | `nil` | Product PID for product context when accessed from a device panel, not a device ID. `nil` or an empty string opens the generic page. |

The following examples reuse the retrieved `impl`.

**Objective-C**

```objc
ThingAIRecomPageOptions *options = [ThingAIRecomPageOptions new];
options.content = @"Hello";
options.send = YES;

if ([impl respondsToSelector:@selector(gotoAIRecomPageWithOptions:)]) {
    [impl gotoAIRecomPageWithOptions:options];
}
```

**Swift**

```swift
let options = ThingAIRecomPageOptions()
options.content = "Hello"
options.send = true

impl.gotoAIRecomPage(with: options)
```

## Customize images and text

Set images, text, and the Plus subscription entry through `ThingAIRecomBizConfig`, then call `configureAIRecomWithConfig:` to apply it. Pass `nil` to restore defaults.

### Configuration fields

All fields in `ThingAIRecomBizConfig` are optional and initially `nil`. The table describes the behavior when no custom value is set.

| Field | Type | Behavior when unset | Description |
| --- | --- | --- | --- |
| `is_plus_open` | `NSNumber *` | Plus subscription entry allowed | `@NO` disables it; `@YES` allows it. Actual visibility still depends on service conditions. |
| `aibar` | `ThingAIRecomAIBarConfig *` | AIBar enabled, appended at the bottom, with no PID exceptions | Device panel AIBar configuration. See the AIBar configuration below. |
| `input_placeholder` | `NSString *` | Default input placeholder | Localization key for the input placeholder. An empty string also uses the default text. |
| `welcome_content` | `NSString *` | Default introductory welcome text | Localization key for the introductory welcome animation. An empty string also uses the default text. |
| `logo` | `UIImage *` | Built-in assistant logo | Square assistant image shared by device panels and other entry points. Recommended @3x size: 108 × 108 pixels. |
| `chat_title_logo_light` | `UIImage *` | Placeholder image | Black logo centered at the top of the chat page in light mode, shared across languages. Recommended @3x size: 285 × 60 pixels. |
| `chat_title_logo_dark` | `UIImage *` | Placeholder image | White logo centered at the top of the chat page in dark mode, shared across languages. Recommended @3x size: 285 × 60 pixels. |
| `plus_badge_light` | `UIImage *` | Built-in light-mode image | Plus badge for the subscription entry at the top right of the AI chat page in light mode. Recommended @3x size: 150 × 78 pixels. |
| `plus_badge_dark` | `UIImage *` | Built-in dark-mode image | Plus badge for the subscription entry at the top right of the AI chat page in dark mode. Recommended @3x size: 150 × 78 pixels. |
| `plus_star_badge` | `UIImage *` | Built-in membership badge | Plus membership badge shown on the settings page after subscription, shared by light and dark modes. Recommended @3x size: 234 × 105 pixels. |

### Image resources

- Use local or downloaded `UIImage` objects. Image URLs are not accepted. Set the correct image scales in the Asset Catalog, or use `@2x` and `@3x` filename suffixes.
- Set light-mode and dark-mode images separately. Unset fields use their corresponding default images. Theme-specific fields never use the opposite theme's field as a fallback. Chat title logos automatically scale to fit the display size.

### Text and localization

- Set `welcome_content` and `input_placeholder` to localization keys, and define their translations in the app's localization resources. If a translation is found, it is displayed; otherwise, the key itself is displayed.
- `welcome_content` applies to the chat page's introductory welcome animation. It does not replace greeting content returned by the server.

`is_plus_open` controls the Plus subscription entry within the AI BizBundle, not the Plus badge on the home page. Replacing images does not enable the corresponding entry.

### Apply configuration

These examples use image and localization resources already in the app. The names are examples only.

**Objective-C**

```objc
#import <ThingModuleServices/ThingAIRecomModuleProtocol.h>
#import <ThingSmartBizCore/ThingSmartBizCore.h>

ThingAIRecomBizConfig *config = [ThingAIRecomBizConfig new];
config.is_plus_open = @YES;
config.input_placeholder = @"my_ai_input_placeholder";
config.welcome_content = @"my_ai_welcome";
config.logo = [UIImage imageNamed:@"my_ai_logo"];
config.chat_title_logo_light = [UIImage imageNamed:@"my_ai_title_black"];
config.chat_title_logo_dark = [UIImage imageNamed:@"my_ai_title_white"];
config.plus_badge_light = [UIImage imageNamed:@"my_ai_plus_light"];
config.plus_badge_dark = [UIImage imageNamed:@"my_ai_plus_dark"];
config.plus_star_badge = [UIImage imageNamed:@"my_ai_membership"];

id<ThingAIRecomModuleProtocol> impl = [[ThingSmartBizCore sharedInstance] serviceOfProtocol:@protocol(ThingAIRecomModuleProtocol)];
if ([impl respondsToSelector:@selector(configureAIRecomWithConfig:)]) {
    [impl configureAIRecomWithConfig:config];
}
```

**Swift**

```swift
import UIKit
import ThingModuleServices
import ThingSmartBizCore

let config = ThingAIRecomBizConfig()
config.is_plus_open = NSNumber(value: true)
config.input_placeholder = "my_ai_input_placeholder"
config.welcome_content = "my_ai_welcome"
config.logo = UIImage(named: "my_ai_logo")
config.chat_title_logo_light = UIImage(named: "my_ai_title_black")
config.chat_title_logo_dark = UIImage(named: "my_ai_title_white")
config.plus_badge_light = UIImage(named: "my_ai_plus_light")
config.plus_badge_dark = UIImage(named: "my_ai_plus_dark")
config.plus_star_badge = UIImage(named: "my_ai_membership")

guard let impl = ThingSmartBizCore.sharedInstance().service(of: ThingAIRecomModuleProtocol.self) as? ThingAIRecomModuleProtocol else {
    return
}
impl.configureAIRecom(with: config)
```

## Configure device panel AIBar

AIBar configuration applies to device panels that support this capability. It does not automatically create an AIBar on your custom pages.

### AIBar configuration fields

Set `ThingAIRecomBizConfig.aibar` to a `ThingAIRecomAIBarConfig` object. All fields are optional.

| Field | Type | Initial value | Description |
| --- | --- | --- | --- |
| `is_support_aibar` | `BOOL` | `YES` | Base AIBar switch. `YES` shows AIBar; `NO` hides it. Its value is inverted for PIDs in the exception list. |
| `type` | `ThingAIRecomAIBarShowStyle` | `ThingAIRecomAIBarShowStyleAppend` | `Append` appends AIBar at the bottom; `Float` provides a floating entry. In Swift, use `.append` and `.float`. |
| `pid_blacklist` | `NSArray<NSString *> *` | `nil` | Product PID exception list. `nil` or an empty array means no exceptions. Each item must be a nonempty PID. |

When `aibar = nil`, the BizBundle uses its default AIBar configuration. When a `ThingAIRecomAIBarConfig` object is supplied, the entire object is used. Unset fields use the initial values listed above.

### PID exception rules

`pid_blacklist` lists PIDs for which the **base switch is inverted**:

| `is_support_aibar` | PID in the list | PID not in the list |
| --- | --- | --- |
| `YES` | Disabled | Enabled |
| `NO` | Enabled | Disabled |

The following examples enable AIBar and disable it only for the specified product.

**Objective-C**

```objc
#import <ThingModuleServices/ThingAIRecomModuleProtocol.h>
#import <ThingSmartBizCore/ThingSmartBizCore.h>

ThingAIRecomAIBarConfig *aibar = [ThingAIRecomAIBarConfig new];
aibar.is_support_aibar = YES;
aibar.type = ThingAIRecomAIBarShowStyleAppend;
aibar.pid_blacklist = @[@"product_pid_to_disable"];

ThingAIRecomBizConfig *config = [ThingAIRecomBizConfig new];
config.aibar = aibar;
// Include any custom images or text in this config object.
id<ThingAIRecomModuleProtocol> impl = [[ThingSmartBizCore sharedInstance] serviceOfProtocol:@protocol(ThingAIRecomModuleProtocol)];
if ([impl respondsToSelector:@selector(configureAIRecomWithConfig:)]) {
    [impl configureAIRecomWithConfig:config];
}
```

**Swift**

```swift
import ThingModuleServices
import ThingSmartBizCore

let aibar = ThingAIRecomAIBarConfig()
aibar.is_support_aibar = true
aibar.type = .append
aibar.pid_blacklist = ["product_pid_to_disable"]

let config = ThingAIRecomBizConfig()
config.aibar = aibar
// Include any custom images or text in this config object.
guard let impl = ThingSmartBizCore.sharedInstance().service(of: ThingAIRecomModuleProtocol.self) as? ThingAIRecomModuleProtocol else {
    return
}
impl.configureAIRecom(with: config)
```

- **Allow only specified products:** Set `is_support_aibar` to `NO` and add the allowed PIDs to `pid_blacklist`.
- **Disable AIBar for all products:** Set `is_support_aibar` to `NO` and leave the list empty.