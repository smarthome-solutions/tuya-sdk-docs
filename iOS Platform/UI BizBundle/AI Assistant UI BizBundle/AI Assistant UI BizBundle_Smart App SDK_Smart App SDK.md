# AI Assistant UI BizBundle

# AI Assistant UI BizBundle
## Overview

AI Assistant UI BizBundle provides capabilities related to AI assistant voice recognition, content generation, and command execution.

## Integration

**Version requirement**: v6.0.0 or later.

Add the components of this UI BizBundle to the `Podfile` and run the command `pod update`.

```ruby
source 'https://github.com/tuya/tuya-pod-specs.git'
source "https://github.com/TuyaInc/TuyaPublicSpecs.git"
source 'https://github.com/CocoaPods/Specs.git'

target 'your_target_name' do
  # Depends on the AI ​​Assistant UI BizBundle
  pod "ThingSmartAIAssistantBizBundle"
  # Depends on the AI Base BizBundle, it supports the new agent miniapp with SDK baseline version v7.8.0 or above.
  pod 'ThingsmartAIstreamKitBizBundle'
  # Depends on the Panel BizBundle
  pod 'ThingSmartPanelBizBundle'
end
```

## Things to note

To use the voice recognition feature, you need to set `NSMicrophoneUsageDescription` in `info.plist`.

```xml
<key>NSMicrophoneUsageDescription</key>
<string>Chat with AI</string>
```

## Usage

1. Generate an AI assistant miniapp. For more information on how to create an agent, see [AI Agent Dev Platform](https://developer.tuya.com/en/docs/iot/ai-agent-management?id=Kdxr4v7uv4fud).

2. Open the AI assistant miniapp.


    ``` swift
    import ThingModuleManager

    func gotoAIAssistant() {
        let link: String = "your ai assistant miniapp url"
        let impl = ThingSmartBizCore.sharedInstance().service(of: ThingModuleRouteBlueprint.self)
        let _ = (impl as AnyObject).openRoute(link, withParams: nil)
    }
    ```

:::info
- Please confirm that the configuration of `thingAppKey` has been completed in the `thing_custom_config.json` file. For details, you can refer to [Integrate with Framework](https://developer.tuya.com/en/docs/app-development/framework?id=Ka8j2895qdvtj).
- The **Home** function will be used within the AI assistant miniapp. Therefore, you need to create a **Home** first to avoid permission error.
- You can obtain the miniapp path when deploying an agent as shown below:
    ![Deploy agents.png](https://images.tuyacn.com/content-platform/hestia/17640607968e028d88c3d.png)![Miniapp path.png](https://images.tuyacn.com/content-platform/hestia/1764060966c2fe5ccb107.png)

:::