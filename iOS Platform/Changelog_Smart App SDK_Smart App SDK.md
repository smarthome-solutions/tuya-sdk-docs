# Changelog

# Changelog
This topic provides a changelog for **Smart Life App SDK** for iOS.

## Announcement

:::important
Configure your [privacy manifest file](https://developer.tuya.com/en/docs/app-development/PrivacyInfo?id=Kdgwv9p6ual8m) before May 1, 2024.
:::

## v7.11.0
- Release Date: Oct 29, 2026

- Compatibility Adjustments
  - The minimum supported OS version for iOS UI BizBundle is adjusted to iOS 14.

- Feature Enhancements
  - Added [Hey Tuya BizBundle](https://developer.tuya.com/en/docs/app-development/AIRecom?id=Kg1yddhg2681v) (`ThingAIRecomBizBundle`).

- Bug Fixes
  - Fixed compilation errors in the simulator environment.

- Dependency Versions
```ruby
 # Family
  pod 'ThingSmartFamilyBizBundle', '~> 7.11.0'

  # Device pairing
  pod 'ThingSmartActivatorBizBundle', '~> 7.11.0'

  # Device pairing extension
  pod 'ThingSmartActivatorExtraBizBundle', '~> 7.11.0'

  # Device panel (RN)
  pod 'ThingSmartPanelBizBundle', '~> 7.11.0'
  pod 'ThingSmartSpeakExtendBizBundle', '~> 7.11.0'
  pod 'ThingSmartSceneExtendBizBundle', '~> 7.11.0'
  pod 'ThingSmartSweeperExtendBizBundle', '~> 7.11.0'
  pod 'ThingSmartHealthExtendBizBundle', '~> 7.11.0'
  pod 'ThingSmartLangsExtraBizBundle', '~> 7.11.0'

  # Device panel module
  pod 'ThingSmartPanelModuleBizBundle', '~> 7.11.0'

  # Device panel (Miniapp)
  pod 'ThingSmartMiniAppBizBundle', '~> 7.11.0'
  pod 'ThingSmartBaseKitBizBundle', '~> 7.11.0'
  pod 'ThingSmartBizKitBizBundle', '~> 7.11.0'
  pod 'ThingSmartDeviceKitBizBundle', '~> 7.11.0'
  pod 'ThingSmartHomeKitBizBundle', '~> 7.11.0'
  pod 'ThingSmartMediaKitBizBundle', '~> 7.11.0'
  pod 'ThingSmartP2PKitBizBundle', '~> 7.11.0'
  pod 'ThingSmartIPCKitBizBundle', '~> 7.11.0'

  # Device details
  pod 'ThingSmartDeviceDetailBizBundle', '~> 7.11.0'

  # Group management
  pod 'ThingSmartGroupHandleBizBundle', '~> 7.11.0'

  # Multi-control association
  pod 'ThingSmartDeviceSyncBizBundle', '~> 7.11.0'

  # Device OTA updates
  pod 'ThingSmartOTABizBundle', '~> 7.11.0'

  # Scene
  pod 'ThingSmartSceneBizBundle', '~> 7.11.0'

  # Message center
  pod 'ThingSmartMessageBizBundle', '~> 7.11.0'

  # Sharing
  pod 'ThingSmartShareBizBundle', '~> 7.11.0'

  # Camera
  pod 'ThingSmartCameraPanelBizBundle', '~> 7.11.0'
  pod 'ThingSmartCameraRNPanelBizBundle', '~> 7.11.0'
  pod 'ThingSmartCameraSettingBizBundle', '~> 7.11.0'
  pod 'ThingSmartCloudServiceBizBundle', '~> 7.11.0'

  # Help
  pod 'ThingSmartHelpCenterBizBundle', '~> 7.11.0'

  # Theme
  pod 'ThingSmartThemeManagerBizBundle', '~> 7.11.0'

  # Settings
  pod 'ThingSmartSettingBizBundle', '~> 7.11.0'

  # Fingerprint unlock
  pod 'ThingSmartLocalAuthKit', '~> 7.11.0'

  #################
  # Advanced features
  #################

  # Voice skill
  pod 'ThingSmartSkillQuickBindBizBundle', '~> 7.11.0'

  # WeChat
  pod 'ThingSocialWeChat', '~> 7.11.0'

  # QQ
  pod 'ThingSocialQQ', '~> 7.11.0'

  # Light scene
  pod 'ThingSmartLightSceneBizBundle', '~> 7.11.0'

  # Map
  pod 'ThingSmartMapKitBizBundle', '~> 7.11.0'

  # Marketing
  pod 'ThingSmartMarketingBizBundle', '~> 7.11.0'

  # Mall
  pod 'ThingSmartMallBizBundle', '~> 7.11.0'

  # Value-added services
  pod 'ThingAdvancedFunctionsBizBundle', '~> 7.11.0'

  # AI voice
  pod 'ThingSmartAIVoiceBizBundle', '~> 7.11.0'

  # Hey Tuya
  pod 'ThingAIRecomBizBundle', '~> 7.11.0'


  #################
  # SDK
  #################

  # [Required] Basic
  pod 'ThingSmartHomeKit', '~> 7.11.0'
  pod 'ThingSmartBusinessExtensionKit', '~> 7.11.0'

  # BizBundle core
  pod 'ThingSmartBizCore', '~> 7.11.0'

  # [Optional] Bluetooth
  pod 'ThingSmartBusinessExtensionKitBLEExtra', '~> 7.11.0'

  # [Optional] Matter
  pod 'ThingSmartMatterKit', '~> 7.11.0'
  pod 'ThingSmartMatterExtensionKit', '~> 7.11.0'
  pod 'ThingSmartBusinessExtensionKitMatterExtra', '~> 7.11.0'

  # [Optional] HomeKit device
  pod 'ThingSmartAppleDeviceKit', '~> 7.11.0'

  # [Optional] Special category
  pod 'ThingSmartCameraKit', '~> 7.11.0'
  pod 'ThingSmartOutdoorKit', '~> 7.11.0'
  pod 'ThingSmartSweeperKit', '~> 7.11.0'
  pod 'ThingSmartLockKit', '~> 7.11.0'

  # [Optional] AI
  pod 'ThingSmartBusinessExtensionKitAIStreamExtra', '~> 7.11.0'

  # AI foundation
  pod 'ThingSmartAIStreamKitBizBundle', '~> 7.11.0'

  # [Optional] AI Assistant
  pod 'ThingSmartAIAssistantBizBundle', '~> 7.11.0'

```


## v7.8.0 
- Release date: July 20, 2026
- Compatibility
  - Updated the minimum supported iOS version for the iOS UI BizBundle from iOS 12 to iOS 13.
- Enhanced functionality
  - AI foudation (`ThingSmartAIStreamKitBizBundle`, `ThingSmartBusinessExtensionKitAIStreamExtra`)
    - Added support for sending and receiving multiple images.
    - Optimized channel establishment in weak network environments.
  - Matter (`ThingSmartMatterKit`、`ThingSmartMatterExtensionKit`)
    - Upgraded to the Matter 1.5 baseline.
    - Added support for multi-mode gateway devices.
    - *Requires iOS 14.0 or later.*

- Dependency versions

  ```ruby
  # Family
  pod 'ThingSmartFamilyBizBundle', '~> 7.8.0'
  
  # Device pairing
  pod 'ThingSmartActivatorBizBundle', '~> 7.8.0'
  
  # Device panel (RN)
  pod 'ThingSmartPanelBizBundle', '~> 7.8.0'
  pod 'ThingSmartSpeakExtendBizBundle', '~> 7.8.0'
  pod 'ThingSmartSceneExtendBizBundle', '~> 7.8.0'
  pod 'ThingSmartSweeperExtendBizBundle', '~> 7.8.0'
  pod 'ThingSmartHealthExtendBizBundle', '~> 7.8.0'
  pod 'ThingSmartLangsExtraBizBundle', '~> 7.8.0'
  
  # Device panel (Miniapp)
  pod "ThingSmartMiniAppBizBundle", '~> 7.8.0'
  pod 'ThingSmartBaseKitBizBundle', '~> 7.8.0'
  pod 'ThingSmartBizKitBizBundle', '~> 7.8.0'
  pod 'ThingSmartDeviceKitBizBundle', '~> 7.8.0'
  pod 'ThingSmartHomeKitBizBundle', '~> 7.8.0'
  pod 'ThingSmartMediaKitBizBundle', '~> 7.8.0'
  pod 'ThingSmartP2PKitBizBundle', '~> 7.8.0'
  pod 'ThingSmartIPCKitBizBundle', '~> 7.8.0'

  # Device details
  pod 'ThingSmartDeviceDetailBizBundle', '~> 7.8.0'
  
  # Device OTA updates
  pod 'ThingSmartOTABizBundle', '~> 7.8.0'
  
  # Scene
  pod 'ThingSmartSceneBizBundle', '~> 7.8.0'
  
  # Message center
  pod 'ThingSmartMessageBizBundle', '~> 7.8.0'
  
  # Camera
  pod 'ThingSmartCameraPanelBizBundle', '~> 7.8.0'
  pod 'ThingSmartCameraRNPanelBizBundle', '~> 7.8.0'
  pod 'ThingSmartCameraSettingBizBundle', '~> 7.8.0'
  pod 'ThingSmartCloudServiceBizBundle', '~> 7.8.0'
  
  # Help
  pod 'ThingSmartHelpCenterBizBundle', '~> 7.8.0'

  # Theme
  pod 'ThingSmartThemeManagerBizBundle', '~> 7.8.0'

  # Settings
  pod 'ThingSmartSettingBizBundle', '~> 7.8.0'
  
  #################
  # Advanced features
  #################

  # Voice skill
  pod 'ThingSmartSkillQuickBindBizBundle', '~> 7.8.0'
  
  # Light scene
  pod 'ThingSmartLightSceneBizBundle', '~> 7.8.0'

  # Marketing
  pod 'ThingSmartMarketingBizBundle', '~> 7.8.0'

  # Mall
  pod 'ThingSmartMallBizBundle', '~> 7.8.0'

  # Value-added services
  pod 'ThingAdvancedFunctionsBizBundle', '~> 7.8.0'
  
  
  #################
  # SDK
  #################
  
  # [Required] Basic
  pod 'ThingSmartHomeKit', '~> 7.8.0'
  pod 'ThingSmartBusinessExtensionKit', '~> 7.8.0'
  
  # [Optional] Bluetooth
  pod 'ThingSmartBusinessExtensionKitBLEExtra','~> 7.8.0'
  
  # [Optional] Matter
  pod 'ThingSmartMatterKit', '~> 7.8.0'
  pod 'ThingSmartMatterExtensionKit', '~> 7.8.0'
  pod 'ThingSmartBusinessExtensionKitMatterExtra','~> 7.8.0'
  
  # [Optional] HomeKit device
  pod 'ThingSmartAppleDeviceKit', '~> 7.8.0'
  
  # [Optional] Special category
  pod 'ThingSmartCameraKit', '~> 7.8.0'
  pod 'ThingSmartOutdoorKit', '~> 7.8.0'
  pod 'ThingSmartSweeperKit', '~> 7.8.0'
  pod 'ThingSmartLockKit', '~> 7.8.0'

  # [Optional] AI
  pod  'ThingSmartBusinessExtensionKitAIStreamExtra', '~> 7.8.0'

  # [Optional] AI Assistant
  pod 'ThingSmartAIAssistantBizBundle', '~> 7.8.0'

  ```

## v7.5.0

- Release date: April 13, 2026
- IP Camera
   - `ThingSmartCameraKit`
      - Added support for retrieving the corresponding value-added service page by scene code.
      - Optimized performance.
   - `ThingCameraUIKit`
      - Added solutions for multi-lens IP camera.

- Dependency versions.

    ```ruby
    # Family
    pod 'ThingSmartFamilyBizBundle', '~> 7.5.0'
    
    # Device pairing
    pod 'ThingSmartActivatorBizBundle', '~> 7.5.0'
    
    # Device panel (RN)
    pod 'ThingSmartPanelBizBundle', '~> 7.5.0'
    pod 'ThingSmartSpeakExtendBizBundle', '~> 7.5.0'
    pod 'ThingSmartSceneExtendBizBundle', '~> 7.5.0'
    pod 'ThingSmartSweeperExtendBizBundle', '~> 7.5.0'
    pod 'ThingSmartHealthExtendBizBundle', '~> 7.5.0'
    pod 'ThingSmartLangsExtraBizBundle', '~> 7.5.0'
    
    # Device panel (Miniapp)
    pod "ThingSmartMiniAppBizBundle", '~> 7.5.0'
    pod 'ThingSmartBaseKitBizBundle', '~> 7.5.0'
    pod 'ThingSmartBizKitBizBundle', '~> 7.5.0'
    pod 'ThingSmartDeviceKitBizBundle', '~> 7.5.0'
    pod 'ThingSmartHomeKitBizBundle', '~> 7.5.0'
    pod 'ThingSmartMediaKitBizBundle', '~> 7.5.0'
    pod 'ThingSmartP2PKitBizBundle', '~> 7.5.0'
    pod 'ThingSmartIPCKitBizBundle', '~> 7.5.0'

    # Device details
    pod 'ThingSmartDeviceDetailBizBundle', '~> 7.5.0'
    
    # Device OTA updates
    pod 'ThingSmartOTABizBundle', '~> 7.5.0'
    
    # Scene
    pod 'ThingSmartSceneBizBundle', '~> 7.5.0'
    
    # Message center
    pod 'ThingSmartMessageBizBundle', '~> 7.5.0'
    
    # Camera
    pod 'ThingSmartCameraPanelBizBundle', '~> 7.5.0'
    pod 'ThingSmartCameraRNPanelBizBundle', '~> 7.5.0'
    pod 'ThingSmartCameraSettingBizBundle', '~> 7.5.0'
    pod 'ThingSmartCloudServiceBizBundle', '~> 7.5.0'
    
    # Help
    pod 'ThingSmartHelpCenterBizBundle', '~> 7.5.0'

    # Theme
    pod 'ThingSmartThemeManagerBizBundle', '~> 7.5.0'

    # Settings
    pod 'ThingSmartSettingBizBundle', '~> 7.5.0'
    
    #################
    # Advanced features
    #################

    # Voice skill
    pod 'ThingSmartSkillQuickBindBizBundle', '~> 7.5.0'
    
    # Light scene
    pod 'ThingSmartLightSceneBizBundle', '~> 7.5.0'

    # Marketing
    pod 'ThingSmartMarketingBizBundle', '~> 7.5.0'

    # Mall
    pod 'ThingSmartMallBizBundle', '~> 7.5.0'

    # Value-added services
    pod 'ThingAdvancedFunctionsBizBundle', '~> 7.5.0'
    
    
    #################
    # SDK
    #################
    
    # [Required] Basic
    pod 'ThingSmartHomeKit', '~> 7.5.0'
    pod 'ThingSmartBusinessExtensionKit', '~> 7.5.0'
    
    # [Optional] Bluetooth
    pod 'ThingSmartBusinessExtensionKitBLEExtra','~> 7.5.0'
    
    # [Optional] Matter
    pod 'ThingSmartMatterKit', '~> 7.5.0'
    pod 'ThingSmartMatterExtensionKit', '~> 7.5.0'
    pod 'ThingSmartBusinessExtensionKitMatterExtra','~> 7.5.0'
    
    # [Optional] HomeKit device
    pod 'ThingSmartAppleDeviceKit', '~> 7.5.0'
    
    # [Optional] Special category
    pod 'ThingSmartCameraKit', '~> 7.5.0'
    pod 'ThingSmartOutdoorKit', '~> 7.5.0'
    pod 'ThingSmartSweeperKit', '~> 7.5.0'
    pod 'ThingSmartLockKit', '~> 7.5.0'

    # [Optional] AI Chat
    pod  'ThingSmartBusinessExtensionKitAIStreamExtra', '~> 7.5.0'

    ```

## v6.11.0

- Release date: November 14, 2025

- Demo updates
    - Added FaceID login SDK demonstration.

- Enhanced functionality
    - Compatibility
        - Adapted to iOS 26.
        - Fixed navigation bar display issue when liquid glass effect is enabled.
    - Account management
        - Added multi-device session management, supporting viewing and managing all logged-in devices.
    - Device details
        - Supported navigation to custom pages when jumping from the device panel to device details.
        - Supported navigation to custom pages after group creation is completed.
    - Smart scene
        - Modified the existing scene creation API (which only supports automation) and introduced a new, dedicated API for tap-to-run scenes.

- Dependency versions
    ```ruby
        # Family
        pod 'ThingSmartFamilyBizBundle', '~> 6.11.0'
        
        # Device pairing
        pod 'ThingSmartActivatorBizBundle', '~> 6.11.0'
        
        # Device panel (RN)
        pod 'ThingSmartPanelBizBundle', '~> 6.11.0'
        pod 'ThingSmartSpeakExtendBizBundle', '~> 6.11.0'
        pod 'ThingSmartSceneExtendBizBundle', '~> 6.11.0'
        pod 'ThingSmartSweeperExtendBizBundle', '~> 6.11.0'
        pod 'ThingSmartHealthExtendBizBundle', '~> 6.11.0'
        pod 'ThingSmartLangsExtraBizBundle', '~> 6.11.0'
        
        # Device panel (Miniapp)
        pod "ThingSmartMiniAppBizBundle", '~> 6.11.0'
        pod 'ThingSmartBaseKitBizBundle', '~> 6.11.0'
        pod 'ThingSmartBizKitBizBundle', '~> 6.11.0'
        pod 'ThingSmartDeviceKitBizBundle', '~> 6.11.0'
        pod 'ThingSmartHomeKitBizBundle', '~> 6.11.0'
        pod 'ThingSmartMediaKitBizBundle', '~> 6.11.0'
        pod 'ThingSmartP2PKitBizBundle', '~> 6.11.0'
        pod 'ThingSmartIPCKitBizBundle', '~> 6.11.0'

        # Device details
        pod 'ThingSmartDeviceDetailBizBundle', '~> 6.11.0'
        
        # Device OTA updates
        pod 'ThingSmartOTABizBundle', '~> 6.11.0'
        
        # Scene
        pod 'ThingSmartSceneBizBundle', '~> 6.11.0'
        
        # Message center
        pod 'ThingSmartMessageBizBundle', '~> 6.11.0'
        
        # Camera
        pod 'ThingSmartCameraPanelBizBundle', '~> 6.11.0'
        pod 'ThingSmartCameraRNPanelBizBundle', '~> 6.11.0'
        pod 'ThingSmartCameraSettingBizBundle', '~> 6.11.0'
        pod 'ThingSmartCloudServiceBizBundle', '~> 6.11.0'
        
        # Help
        pod 'ThingSmartHelpCenterBizBundle', '~> 6.11.0'

        # Theme
        pod 'ThingSmartThemeManagerBizBundle', '~> 6.11.0'

        # Settings
        pod 'ThingSmartSettingBizBundle', '~> 6.11.0'
        
        #################
        # Advanced features
        #################

        # Voice skill
        pod 'ThingSmartSkillQuickBindBizBundle', '~> 6.11.0'
        
        # Light scene
        pod 'ThingSmartLightSceneBizBundle', '~> 6.11.0'

        # Marketing
        pod 'ThingSmartMarketingBizBundle', '~> 6.11.0'

        # Mall
        pod 'ThingSmartMallBizBundle', '~> 6.11.0'

        # Value-added services
        pod 'ThingAdvancedFunctionsBizBundle', '~> 6.11.0'
        
        
        #################
        # SDK
        #################
        
        # [Required] Basic
        pod 'ThingSmartHomeKit', '~> 6.11.0'
        pod 'ThingSmartBusinessExtensionKit', '~> 6.11.0'
        
        # [Optional] Bluetooth
        pod 'ThingSmartBusinessExtensionKitBLEExtra','~> 6.11.0'
        
        # [Optional] Matter
        pod 'ThingSmartMatterKit', '~> 6.11.0'
        pod 'ThingSmartMatterExtensionKit', '~> 6.11.0'
        pod 'ThingSmartBusinessExtensionKitMatterExtra','~> 6.11.0'
        
        # [Optional] HomeKit device
        pod 'ThingSmartAppleDeviceKit', '~> 6.11.0'
        
        # [Optional] Special category
        pod 'ThingSmartCameraKit', '~> 6.11.0'
        pod 'ThingSmartOutdoorKit', '~> 6.11.0'
        pod 'ThingSmartSweeperKit', '~> 6.11.0'
        pod 'ThingSmartLockKit', '~> 6.11.0'

        # [Optional] AI Chat
        pod  'ThingSmartBusinessExtensionKitAIStreamExtra', '~> 6.11.0'
    ```

## v6.7.0
- Release date: Aug 6, 2025

- Demo updates
    - Added demonstration of AI foundation capabilities.
- Enhanced functionality
   - Supported Google's requirements for 16K adaptation policy regarding Android 15.
   - Upgraded to brand-new UI for the IPC cloud storage playback and SD card playback pages.
   - Enhanced account security
        - Added management for multi-device session, supporting checking and management of all logged-in devices.
        - Added one-click export of device data function.
   - Added device-level child privacy control, supporting refined permission management.

- Dependency versions

   ```ruby
      # Family
      pod 'ThingSmartFamilyBizBundle', '~> 6.7.0'
      
      # Device pairing
      pod 'ThingSmartActivatorBizBundle', '~> 6.7.0'
      
      # Device panel (RN)
      pod 'ThingSmartPanelBizBundle', '~> 6.7.0'
      pod 'ThingSmartSpeakExtendBizBundle', '~> 6.7.0'
      pod 'ThingSmartSceneExtendBizBundle', '~> 6.7.0'
      pod 'ThingSmartSweeperExtendBizBundle', '~> 6.7.0'
      pod 'ThingSmartHealthExtendBizBundle', '~> 6.7.0'
      pod 'ThingSmartLangsExtraBizBundle', '~> 6.7.0'
      
      # Device panel (Miniapp)
      pod "ThingSmartMiniAppBizBundle", '~> 6.7.0'
      pod 'ThingSmartBaseKitBizBundle', '~> 6.7.0'
      pod 'ThingSmartBizKitBizBundle', '~> 6.7.0'
      pod 'ThingSmartDeviceKitBizBundle', '~> 6.7.0'
      pod 'ThingSmartHomeKitBizBundle', '~> 6.7.0'
      pod 'ThingSmartMediaKitBizBundle', '~> 6.7.0'
      pod 'ThingSmartP2PKitBizBundle', '~> 6.7.0'
      pod 'ThingSmartIPCKitBizBundle', '~> 6.7.0'

      # Device details
      pod 'ThingSmartDeviceDetailBizBundle', '~> 6.7.0'
      
      # Device OTA updates
      pod 'ThingSmartOTABizBundle', '~> 6.7.0'
      
      # Scene
      pod 'ThingSmartSceneBizBundle', '~> 6.7.0'
      
      # Message center
      pod 'ThingSmartMessageBizBundle', '~> 6.7.0'
      
      # Camera
      pod 'ThingSmartCameraPanelBizBundle', '~> 6.7.0'
      pod 'ThingSmartCameraRNPanelBizBundle', '~> 6.7.0'
      pod 'ThingSmartCameraSettingBizBundle', '~> 6.7.0'
      pod 'ThingSmartCloudServiceBizBundle', '~> 6.7.0'
      
      # Help
      pod 'ThingSmartHelpCenterBizBundle', '~> 6.7.0'

      # Theme
      pod 'ThingSmartThemeManagerBizBundle', '~> 6.7.0'

      # Settings
      pod 'ThingSmartSettingBizBundle', '~> 6.7.0'
      
      #################
      # Advanced features
      #################

      # Voice skill
      pod 'ThingSmartSkillQuickBindBizBundle', '~> 6.7.0'
      
      # Light scene
      pod 'ThingSmartLightSceneBizBundle', '~> 6.7.0'

      # Marketing
      pod 'ThingSmartMarketingBizBundle', '~> 6.7.0'

      # Mall
      pod 'ThingSmartMallBizBundle', '~> 6.7.0'

      # Value-added services
      pod 'ThingAdvancedFunctionsBizBundle', '~> 6.7.0'
      
      
      #################
      # SDK
      #################
      
      # [Required] Basic
      pod 'ThingSmartHomeKit', '~> 6.7.0'
      pod 'ThingSmartBusinessExtensionKit', '~> 6.7.0'
      
      # [Optional] Bluetooth
      pod 'ThingSmartBusinessExtensionKitBLEExtra','~> 6.7.0'
      
      # [Optional] Matter
      pod 'ThingSmartMatterKit', '~> 5.21.0'
      pod 'ThingSmartMatterExtensionKit', '~> 5.17.0'
      pod 'ThingSmartBusinessExtensionKitMatterExtra','~> 6.7.0'
      
      # [Optional] HomeKit device
      pod 'ThingSmartAppleDeviceKit', '~> 6.7.0'
      
      # [Optional] Special category
      pod 'ThingSmartCameraKit', '~> 6.7.0'
      pod 'ThingSmartOutdoorKit', '~> 6.7.0'
      pod 'ThingSmartSweeperKit', '~> 6.7.0'
      pod 'ThingSmartLockKit', '~> 6.7.0'

      # [Optional] AI Chat
      pod  'ThingSmartBusinessExtensionKitAIStreamExtra', '~> 6.7.0'

   ```

## v6.4.0

- Release date: May 20, 2025

- Enhanced functionality
   - Added an [anti-misoperation mechanism for gateway buttons](https://developer.tuya.com/en/docs/app-development/antimisoperation?id=Kegzchcxxs8rk) to prevent accidental device resets and thus enhance operational safety.
   - Added a [remote restart feature](https://developer.tuya.com/en/docs/app-development/antimisoperation?id=Kegzi0ogbsk67) to restart a device immediately or at a scheduled time.
   - Added a new feature to [get the Wi-Fi network list of combo devices](https://developer.tuya.com/en/docs/app-development/wifilist?id=Kembbe2x21q2x). Automatically get available networks and improve the pairing success rate.
- Dependency versions


    ```ruby

    #################
    # SDK
    #################

    # [Required] Basic
    pod 'ThingSmartHomeKit', '~> 6.4.0'
    pod 'ThingSmartBusinessExtensionKit', '~> 6.4.0'

    # [Optional] Bluetooth
    pod 'ThingSmartBusinessExtensionKitBLEExtra','~> 6.4.0'

    # [Optional] Matter
    pod 'ThingSmartMatterKit', '~> 5.20.0'
    pod 'ThingSmartMatterExtensionKit', '~> 5.17.0'
    pod 'ThingSmartBusinessExtensionKitMatterExtra','~> 6.4.0'

    # [Optional] HomeKit Device
    pod 'ThingSmartAppleDeviceKit', '~> 6.4.0'

    # [Optional] Special category
    pod 'ThingSmartCameraKit', '~> 6.4.0'
    pod 'ThingSmartOutdoorKit', '~> 6.4.0'
    pod 'ThingSmartSweeperKit', '~> 6.4.0'
    pod 'ThingSmartLockKit', '~> 6.4.0'
    ```


## v6.2.0

- Release date: April 3, 2025

- Demo updates
   - **Enhanced the SDK demo**:
      - Added a demo for bulk pairing of combo devices.
- Enhanced functionality
   - **`ThingSmartSettingBizBundle`**
      - Supported to turn on or off the touch tone on panels.
   - **`ThingSmartOTABizBundle`**
      - Supported bulk OTA updates of Bluetooth mesh sub-devices.
   - **`ThingSmartCameraKit`**
      - Optimized the control of low power IP cameras.
- Dependency versions


    ```ruby
    # Family
    pod 'ThingSmartFamilyBizBundle', '~> 6.2.0'
    
    # Device pairing
    pod 'ThingSmartActivatorBizBundle', '~> 6.2.0'
    
    # Device panel (RN)
    pod 'ThingSmartPanelBizBundle', '~> 6.2.0'
    pod 'ThingSmartSpeakExtendBizBundle', '~> 6.2.0'
    pod 'ThingSmartSceneExtendBizBundle', '~> 6.2.0'
    pod 'ThingSmartSweeperExtendBizBundle', '~> 6.2.0'
    pod 'ThingSmartHealthExtendBizBundle', '~> 6.2.0'
    pod 'ThingSmartLangsExtraBizBundle', '~> 6.2.0'
    
    # Device panel (Miniapp)
    pod "ThingSmartMiniAppBizBundle", '~> 6.2.0'
    pod 'ThingSmartBaseKitBizBundle', '~> 6.2.0'
    pod 'ThingSmartBizKitBizBundle', '~> 6.2.0'
    pod 'ThingSmartDeviceKitBizBundle', '~> 6.2.0'
    pod 'ThingSmartHomeKitBizBundle', '~> 6.2.0'
    pod 'ThingSmartMediaKitBizBundle', '~> 6.2.0'
    pod 'ThingSmartP2PKitBizBundle', '~> 6.2.0'
    pod 'ThingSmartIPCKitBizBundle', '~> 6.2.0'

    # Device details
    pod 'ThingSmartDeviceDetailBizBundle', '~> 6.2.0'
    
    # Device OTA updates
    pod 'ThingSmartOTABizBundle', '~> 6.2.0'
    
    # Scene
    pod 'ThingSmartSceneBizBundle', '~> 6.2.0'
    
    # Message center
    pod 'ThingSmartMessageBizBundle', '~> 6.2.0'
    
    # Camera
    pod 'ThingSmartCameraPanelBizBundle', '~> 6.2.0'
    pod 'ThingSmartCameraRNPanelBizBundle', '~> 6.2.0'
    pod 'ThingSmartCameraSettingBizBundle', '~> 6.2.0'
    pod 'ThingSmartCloudServiceBizBundle', '~> 6.2.0'
    
    # Help
    pod 'ThingSmartHelpCenterBizBundle', '~> 6.2.0'

    # Theme
    pod 'ThingSmartThemeManagerBizBundle', '~> 6.2.0'

    # Settings
    pod 'ThingSmartSettingBizBundle', '~> 6.2.0'
    
    #################
    # Advanced features
    #################

    # Voice skill
    pod 'ThingSmartSkillQuickBindBizBundle', '~> 6.2.0'
    
    # Light scene
    pod 'ThingSmartLightSceneBizBundle', '~> 6.2.0'

    # Marketing
    pod 'ThingSmartMarketingBizBundle', '~> 6.2.0'

    # Mall
    pod 'ThingSmartMallBizBundle', '~> 6.2.0'

    # Value-added services
    pod 'ThingAdvancedFunctionsBizBundle', '~> 6.2.0'
    
    
    #################
    # SDK
    #################
    
    # [Required] Basic
    pod 'ThingSmartHomeKit', '~> 6.2.0'
    pod 'ThingSmartBusinessExtensionKit', '~> 6.2.0'
    
    # [Optional] Bluetooth
    pod 'ThingSmartBusinessExtensionKitBLEExtra','~> 6.2.0'
    
    # [Optional] Matter
    pod 'ThingSmartMatterKit', '~> 5.20.0'
    pod 'ThingSmartMatterExtensionKit', '~> 5.17.0'
    pod 'ThingSmartBusinessExtensionKitMatterExtra','~> 6.2.0'
    
    # [Optional] HomeKit device
    pod 'ThingSmartAppleDeviceKit', '~> 6.2.0'
    
    # [Optional] Special category
    pod 'ThingSmartCameraKit', '~> 6.2.0'
    pod 'ThingSmartOutdoorKit', '~> 6.2.0'
    pod 'ThingSmartSweeperKit', '~> 6.2.0'
    pod 'ThingSmartLockKit', '~> 6.2.0'
    ```


## v6.0.0

- Release date: December 26, 2024

- Demo updates
   - **Enhanced the SDK demo**:
      - Added a demo for device multi-control linkage.
      - Added a demo for bulk OTA update of Bluetooth mesh sub-devices.
   - **UI BizBundle demo**:
      - Added a demo that shows how to subscribe to value-added services such as phone notification and short message service (SMS).
- Compatibility
   - **UI BizBundle**:
      - Adapted to iOS 18.
- Enhanced functionality
   - **`ThingSmartOTABizBundle`**:
      - Supported bulk OTA update of Bluetooth mesh sub-devices.

- Dependency versions

   ```ruby

    # Family
    pod 'ThingSmartFamilyBizBundle', '~> 6.0.0'
    
    # Device pairing
    pod 'ThingSmartActivatorBizBundle', '~> 6.0.0'
    
    # Device panel (RN)
    pod 'ThingSmartPanelBizBundle', '~> 6.0.0'
    pod 'ThingSmartSpeakExtendBizBundle', '~> 6.0.0'
    pod 'ThingSmartSceneExtendBizBundle', '~> 6.0.0'
    pod 'ThingSmartSweeperExtendBizBundle', '~> 6.0.0'
    pod 'ThingSmartHealthExtendBizBundle', '~> 6.0.0'
    pod 'ThingSmartLangsExtraBizBundle', '~> 6.0.0'
    
    # Device panel (Miniapp)
    pod "ThingSmartMiniAppBizBundle", '~> 6.0.0'
    pod 'ThingSmartBaseKitBizBundle', '~> 6.0.0'
    pod 'ThingSmartBizKitBizBundle', '~> 6.0.0'
    pod 'ThingSmartDeviceKitBizBundle', '~> 6.0.0'
    
    # Device details
    pod 'ThingSmartDeviceDetailBizBundle', '~> 6.0.0'
    
    # Device OTA update
    pod 'ThingSmartOTABizBundle', '~> 6.0.0'
    
    # Scene
    pod 'ThingSmartSceneBizBundle', '~> 6.0.0'
    
    # Message center
    pod 'ThingSmartMessageBizBundle', '~> 6.0.0'
    
    # Camera
    pod 'ThingSmartCameraPanelBizBundle', '~> 6.0.0'
    pod 'ThingSmartCameraRNPanelBizBundle', '~> 6.0.0'
    pod 'ThingSmartCameraSettingBizBundle', '~> 6.0.0'
    pod 'ThingSmartCloudServiceBizBundle', '~> 6.0.0'
    
    # Help
    pod 'ThingSmartHelpCenterBizBundle', '~> 6.0.0'

    # Theme
    pod 'ThingSmartThemeManagerBizBundle', '~> 6.0.0'


    #################
    # Advanced features used
    #################
    # Voice skills
    pod 'ThingSmartSkillQuickBindBizBundle', '~> 6.0.0'
    
    # Light scene
    pod 'ThingSmartLightSceneBizBundle', '~> 6.0.0'

    # Marketing
    pod 'ThingSmartMarketingBizBundle', '~> 6.0.0'

    # Mall
    pod 'ThingSmartMallBizBundle', '~> 6.0.0'

    # Value-added services
    pod 'ThingAdvancedFunctionsBizBundle', '~> 6.0.0'
    
    
    #################
    # SDK
    #################
    
    # [Required] Basic
    pod 'ThingSmartHomeKit', '~> 6.0.0'
    pod 'ThingSmartBusinessExtensionKit', '~> 6.0.0'
    
    # [Optional] Bluetooth
    pod 'ThingSmartBusinessExtensionKitBLEExtra','~> 6.0.0'
    
    # [Optional] Matter
    pod 'ThingSmartMatterKit', '~> 5.18.0'
    pod 'ThingSmartMatterExtensionKit', '~> 5.17.0'
    pod 'ThingSmartBusinessExtensionKitMatterExtra','~> 6.0.0'
    
    # [Optional] HomeKit device
    pod 'ThingSmartAppleDeviceKit', '~> 6.0.0'
    
    # [Optional] Special category
    pod 'ThingSmartCameraKit', '~> 6.0.0'
    pod 'ThingSmartOutdoorKit', '~> 6.0.0'
    pod 'ThingSmartSweeperKit', '~> 6.0.0'
    pod 'ThingSmartLockKit', '~> 6.0.0'
  ```

## v5.17.0

- Release date: October 29, 2024
- Demo
  - SDK Demo: Added `WidgetKit` demonstration
  - UI BizBundle Demo: Added single-category entry demonstration for device pairing
  - UI BizBundle Demo: Added demonstration for camera value-added services
- `ThingSmartPanelBizBundle` RN Panel BizBundle
  - Added RN debugging capabilities
- `ThingSmartBizCore` BizCore Component
  - Added capability for multi-language translation replacement
- `ThingSmartActivatorBizBundle` Device Pairing BizBundle
  - Added single-category navigation capability
- Dependency versions

    ```ruby
      # Family
      pod 'ThingSmartFamilyBizBundle', '~> 5.17.0'
  
      # Device pairing
      pod 'ThingSmartActivatorBizBundle', '~> 5.17.0'
  
      # Device panel (RN)
      pod 'ThingSmartPanelBizBundle', '~> 5.17.0'
  
      # Device panel (MiniApp)
      pod "ThingSmartMiniAppBizBundle", '~> 5.17.0'
      pod 'ThingSmartBaseKitBizBundle', '~> 5.17.0'
      pod 'ThingSmartBizKitBizBundle', '~> 5.17.0'
      pod 'ThingSmartDeviceKitBizBundle', '~> 5.17.0'
  
      # Device details
      pod 'ThingSmartDeviceDetailBizBundle', '~> 5.17.0'
  
      # Device OTA
      pod 'ThingSmartOTABizBundle', '~> 5.17.0'
  
      # Scene
      pod 'ThingSmartSceneBizBundle', '~> 5.17.0'
  
      # Message center
      pod 'ThingSmartMessageBizBundle', '~> 5.17.0'
  
      # Camera
      pod 'ThingSmartCameraPanelBizBundle', '~> 5.17.0'
      pod 'ThingSmartCameraRNPanelBizBundle', '~> 5.17.0'
      pod 'ThingSmartCameraSettingBizBundle', '~> 5.17.0'
      pod 'ThingSmartCloudServiceBizBundle', '~> 5.17.0'
  
      # Help
      pod 'ThingSmartHelpCenterBizBundle', '~> 5.17.0'

      # Theme
      pod 'ThingSmartThemeManagerBizBundle', '~> 5.17.0'
  
      #################
      # Advanced features
      #################

      # Voice skill
      pod 'ThingSmartSkillQuickBindBizBundle', '~> 5.17.0'
  
      # Light scene
      pod 'ThingSmartLightSceneBizBundle', '~> 5.17.0'

      # Marketing
      pod 'ThingSmartMarketingBizBundle', '~> 5.17.0'
  
      # Mall
      pod 'ThingSmartMallBizBundle', '~> 5.17.0'
  
      # Value-added services
      pod 'ThingAdvancedFunctionsBizBundle', '~> 5.17.0'

      #################
      # SDK
      #################
  
      # [Required] Basic
      pod 'ThingSmartHomeKit', '~> 5.17.0'
      pod 'ThingSmartBusinessExtensionKit', '~> 5.17.0'
  
      # [Optional] Bluetooth
      pod 'ThingSmartBusinessExtensionKitBLEExtra','~> 5.17.0'
  
      # [Optional] Matter
      pod 'ThingSmartMatterKit', '~> 5.17.0'
      pod 'ThingSmartMatterExtensionKit', '~> 5.17.0'
      pod 'ThingSmartBusinessExtensionKitMatterExtra','~> 5.17.0'
  
      # [Optional] HomeKit device
      pod 'ThingSmartAppleDeviceKit', '~> 5.17.0'
  
      # [Optional] Special category
      pod 'ThingSmartCameraKit', '~> 5.17.0'
      pod 'ThingSmartOutdoorKit', '~> 5.17.0'
      pod 'ThingSmartSweeperKit', '~> 5.0.0'
      pod 'ThingSmartLockKit', '~> 5.5.0'
    ```

## v5.16.0

- Release date: September 11, 2024
- `ThingSmartHomeKit`
  - Fixed known issues.

- Dependency versions
    
    ```ruby
      pod 'ThingSmartHomeKit', '~> 5.16.0'
      pod 'ThingSmartBusinessExtensionKit', '~> 5.16.0'
      pod 'ThingSmartBusinessExtensionKitBLEExtra','~> 5.16.0'
      pod 'ThingSmartBusinessExtensionKitMatterExtra','~> 5.16.0'

      pod 'ThingSmartMatterKit', '~> 5.11.0'
      pod 'ThingSmartMatterExtensionKit', '~> 5.0.0'
      pod 'ThingSmartAppleDeviceKit', '~> 5.2.0'
      pod 'ThingSmartCameraKit', '~> 5.16.0'
      pod 'ThingSmartOutdoorKit', '~> 5.4.0'
      pod 'ThingSmartSweeperKit', '~> 5.0.0'
      pod 'ThingSmartLockKit', '~> 5.5.0'
    ```


## v5.15.0

- Release date: August 12, 2024
- `ThingSmartHomeKit`
    - Added support for single-bank OTA updates for Bluetooth devices, effectively saving the flash memory of the devices.
    - Worked with TuyaOS Mesh 2.1 to achieve a 10x increase in pairing speed.
    - Fixed known issues.
- `ThingSmartBusinessExtensionKit`
  - Control the message push type: You can now enable or disable push notifications for different types of messages, including home, notification, and alert.
  - Set up Do Not Disturb (DND) period: Set up the desired DND period for device push messages, allowing you to avoid interruptions during specific time periods.
- Updated demos
     - [Extension SDK and SDK Demo](https://github.com/tuya/tuya-home-ios-sdk-sample-swift)
- Dependency versions
  
   ```ruby
   pod 'ThingSmartHomeKit', '~> 5.15.0'
   pod 'ThingSmartBusinessExtensionKit', '~> 5.15.0'
   pod 'ThingSmartBusinessExtensionKitBLEExtra','~> 5.15.0'
   pod 'ThingSmartBusinessExtensionKitMatterExtra','~> 5.15.0'
   
   pod 'ThingSmartMatterKit', '~> 5.11.0'
   pod 'ThingSmartMatterExtensionKit', '~> 5.0.0'
   pod 'ThingSmartAppleDeviceKit', '~> 5.2.0'
   pod 'ThingSmartCameraKit', '~> 5.15.0'
   pod 'ThingSmartOutdoorKit', '~> 5.4.0'
   pod 'ThingSmartSweeperKit', '~> 5.0.0'
   pod 'ThingSmartLockKit', '~> 5.5.0'
   ```


## v5.14.0

- Release date: July 11, 2024
- SDK
    - Fixed other known issues.
    - Smart camera
        - Supported encrypted playback of videos on storage cards.
        - Optimized the compatibility of audio and video SDK.
- UI BizBundle
    - Supported Apple `UIScene`.
    - `ThingSmartFamilyBizBundle`: Added room tags, device hiding, and room snapshots.
    - `ThingSmartMarketingBizBundle`: With a few lines of code, in your app, you can show the push notification, email, dialog box, review request, banner, and cover features configured in the **marketing platform**.

 -  Updated demos
     - [UI BizBundle Demo](https://github.com/tuya/tuya-bizbundle-ios-sdk-sample-objc)
     - [Extension SDK and SDK Demo](https://github.com/tuya/tuya-home-ios-sdk-sample-swift)
- Dependency version

    ```ruby
     # UI Biz Bundle
      pod 'ThingSmartSweeperKit','~> 5.0.0'
      pod 'ThingSmartDeviceDetailBizBundle','~> 5.14.0'
      pod 'ThingSmartSkillQuickBindBizBundle','~> 5.14.0'
      pod 'ThingSmartHelpCenterBizBundle','~> 5.14.0'
      pod 'ThingSmartActivatorBizBundle','~> 5.14.0'
      pod 'ThingSmartMessageBizBundle','~> 5.14.0'
      pod 'ThingSmartSceneBizBundle','~> 5.14.0'
      pod 'ThingSmartMallBizBundle','~> 5.14.0'
      pod 'ThingAdvancedFunctionsBizBundle','~> 5.14.0'
      pod 'ThingSmartMarketingBizBundle','~> 5.14.0'
      pod 'ThingSmartGroupHandleBizBundle','~> 5.14.0'
      pod 'ThingSmartDeviceSyncBizBundle','~> 5.14.0'
      pod 'ThingSmartPanelBizBundle','~> 5.14.0'
      pod 'ThingSmartLightSceneBizBundle','~> 5.14.0'
      pod 'ThingSmartShareBizBundle','~> 5.14.0'
      pod 'ThingSmartCameraRNPanelBizBundle','~> 5.14.0'
      pod 'ThingSmartCameraPanelBizBundle','~> 5.14.0'
      pod 'ThingSmartLangsExtraBizBundle','~> 5.14.0'
      pod 'ThingSmartFamilyBizBundle','~> 5.14.0'
      pod 'ThingSmartOTABizBundle','~> 5.14.0'
      pod 'ThingSmartCameraSettingBizBundle','~> 5.14.0'
      pod 'ThingSmartCloudServiceBizBundle','~> 5.14.0'
      pod 'ThingSmartActivatorExtraBizBundle','~> 5.14.0'
      pod 'ThingSmartThemeManagerBizBundle','~> 5.14.0'

    # BASIC SDK
      pod 'ThingSmartHomeKit', '~> 5.14.0'
      pod 'ThingSmartBusinessExtensionKit', '~> 5.14.0'
      pod 'ThingSmartBusinessExtensionKitBLEExtra','~> 5.14.0'

    # ADV SDK
      pod 'ThingSmartMatterKit', '~> 5.11.0'
      pod 'ThingSmartMatterExtensionKit', '~> 5.0.0'
      pod 'ThingSmartBusinessExtensionKitMatterExtra','~> 5.14.0'
      pod 'ThingSmartAppleDeviceKit', '~> 5.2.0'
      pod 'ThingSmartCameraKit', '~> 5.14.0'
      pod 'ThingSmartOutdoorKit', '~> 5.4.0'
      pod 'ThingSmartSweeperKit', '~> 5.0.0'
      pod 'ThingSmartLockKit', '~> 5.5.0'
     ```

## v5.11.0

- Release date: April 3, 2024
- SDK
  - Fixed other known issues.

- Dependency version
  
    ```ruby
    # SDK
     pod 'ThingSmartHomeKit', '~> 5.11.0'
     pod 'ThingSmartMatterKit', '~> 5.8.1' 
     pod 'ThingSmartAppleDeviceKit', '~> 5.2.0'
    ```

## v5.8.0

- Release date: January 11, 2024
- SDK
   - Added [Scene Creation BizBundle SDK](https://developer.tuya.com/en/docs/app-development/core-linkage-builder?id=Kd0qp8q3ut3ca).
   - `ThingSmartHomeKit`: Fixed other known issues.
   - `ThingSmartCameraKit`: Optimized audio and video features.
- UI BizBundle
   - Adapted to iOS 17.
   - `ThingSmartCameraPanelBizBundle` IPC UI BizBundle: Optimized audio and video features.
   - `ThingSmartLightSceneBizBundle` Lighting Scenario UI BizBundle:
      - Supported the **No Action** setting, allowing the light scenarios not to apply to a specific light. For example, bedroom bedside lights and sensor lights do not need to follow the lighting scenario of the entire room.
      - Added background image and background color features.

- Dependency version

   ```ruby
   pod 'ThingSmartHomeKit','~> 5.8.0'
   pod 'ThingSmartOutdoorKit', '~> 5.1.0'
   pod 'ThingSmartCameraKit', '~> 5.8.0'
   pod 'ThingSmartSweeperKit', '~> 5.0.0'

   pod 'ThingSmartPanelBizBundle','~> 5.8.0'
   pod 'ThingSmartLightSceneBizBundle','~> 5.8.0'
   pod 'ThingSmartShareBizBundle','~> 5.8.0'
   pod 'ThingSmartCameraPanelBizBundle','~> 5.8.0'
   pod 'ThingSmartDeviceDetailBizBundle','~> 5.8.0'
   pod 'ThingSmartSkillQuickBindBizBundle','~> 5.8.0'
   pod 'ThingSmartLangsExtraBizBundle','~> 5.8.0'
   pod 'ThingSmartHelpCenterBizBundle','~> 5.8.0'
   pod 'ThingSmartActivatorBizBundle','~> 5.8.0'
   pod 'ThingSmartMessageBizBundle','~> 5.8.0'
   pod 'ThingSmartFamilyBizBundle','~> 5.8.0'
   pod 'ThingSmartSceneBizBundle','~> 5.8.0'
   pod 'ThingSmartHomeKit','~> 5.8.0'
   pod 'ThingSmartMallBizBundle','~> 5.8.0'
   pod 'ThingSmartOTABizBundle','~> 5.8.0'
   pod 'ThingAdvancedFunctionsBizBundle','~> 5.8.0'
   pod 'ThingSmartGroupHandleBizBundle','~> 5.8.0'
   pod 'ThingSmartCloudServiceBizBundle','~> 5.8.0'
   pod 'ThingSmartDeviceSyncBizBundle','~> 5.8.0'
   pod 'ThingSmartActivatorExtraBizBundle','~> 5.8.0'
   pod 'ThingSmartThemeManagerBizBundle','~> 5.8.0'
   ```


## v5.2.0

- Release date: October 12, 2023
- New features
   - [Device Pairing BizBundle SDK](https://developer.tuya.com/en/docs/app-development/extension-activator?id=Kcy2dk3p3e3gn)
   - [Group Management BizBundle SDK](https://developer.tuya.com/en/docs/app-development/extension-group?id=Kcy2dy7f7ean3)
   - [Device Management BizBundle SDK](https://developer.tuya.com/en/docs/app-development/extension-device-info?id=Kcy2dsqqxp8hx)
   - [Home Management BizBundle SDK](https://developer.tuya.com/en/docs/app-development/extension-family?id=Kcy2dmezshowh)

- New updates:
   - Added the navigation to the service ticket for device unbinding in the FAQ UI BizBundle.
   - Optimized video definition switching in the IPC UI BizBundle.
   - Added support for switching language in UI BizBundle.
   - Fixed other known issues.

## v5.1.0

- Release date: July 17, 2023
- New updates:
   * Launched the [Matter SDK](https://developer.tuya.com/en/docs/app-development/matterPairEntry?id=Kcr40l6qsbh9k) and allowed users to pair and control Matter devices and get information about these devices.
   * Added pairing by auto discovery of Matter devices to Device Pairing UI BizBundle.
   * Updated the local area network (LAN) channel component and fixed app crashes that might occur during device pairing.
   * Fixed the incorrectly displayed online or offline status of Bluetooth mesh devices.
   * Optimized the process of pairing in access point (AP) mode for iPhone 14 Pro that comes with iOS 16 to avoid any failed results.
   * Fixed the errors that might occur during the process of pairing and binding TuyaLink-based devices with QR code.
   * Fixed other known issues.

## v5.0.0

- Release date: April 17, 2023
- New updates:
   * Supported pairing and controlling Matter devices.
   * Supported the development on top of Smart MiniApp.
   * Added the entry to pairing with QR code.
   * Fixed known issues.