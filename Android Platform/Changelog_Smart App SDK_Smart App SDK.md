# Changelog

# Changelog
This topic provides a changelog for the **Smart Life App SDK** for Android.

## v7.11.0
- Release Date: July 20, 2026
- Compatibility:
    - Fixed the adaptation issue for Android 16K.
- Feature Enhancements:
    - Added the [Hey Tuya Biz Bundle](https://developer.tuya.com/cn/docs/app-development/AIRecom?id=Kg1z8bkthe0q1) (`bizbundle-ai_assistant`).

## v7.8.0

- Release date: July 20, 2026
- Compatibility:
  - Updated the minimum supported Android version for the Android UI BizBundle from Android 6.0 to Android 7.0.
- Enhanced functionality:
  - AI foundation:
    - Added support for sending and receiving multiple images.
    - Optimized channel establishment in weak network environments.
  - Matter:
    - Upgraded to the Matter 1.5 baseline.
    - Added support for multi-mode gateway devices.


## v7.5.0

- Release date: April 21, 2026
- Enhanced functionality:
    - Added new solution for IPC multi-lens preview.
    - Adapted to Android 16.

## v6.11.0

- Release date: November 14, 2025
- Demo updates
    - Added fingerprint login SDK.
- Enhanced functionality:
    - Added new business expansion API suite
        - Device data statistics service is now supported.
    - Account management: 
        - Added multi-device login management, supporting viewing and managing all logged-in devices.
    - UI BizBundle with advanced features: 
        - Supported miniapp integration solutions and enables access to more smart miniapp services, such as: energy saving & low carbon, etc.
        - Supported end-user value-added service integration with Google IAP.

## v6.7.0

- Release date: Aug 6, 2025

- Demo updates
    - Added demonstration of AI foundation capabilities.
- Enhanced functionality:
   - Supported Google's requirements for 16K adaptation policy regarding Android 15.
       :::important
       The SDK security component needs to be rebuilt and generated on the [Tuya Developer Platform](https://platform.tuya.com/).
       :::
    - Upgraded to a brand-new UI for the IPC cloud storage playback and SD card playback pages.
     - Enhanced account security:
        - Added management for multi-device session, supporting checking and management of all logged-in devices.
        - Added one-click export of device data function.
  - Added device-level child privacy control, supporting refined permission management.
 - Dependency versions
 
    ```gradlew
    implementation "com.thingclips.smart:thingsmart:6.7.3"
    implementation "com.thingclips.smart:thingsmart-ipcsdk:6.7.0"
    api enforcedPlatform("com.thingclips.smart:thingsmart-BizBundlesBom:6.7.12")
    ```

## v6.4.0

- Release date: May 20, 2025

- Enhanced functionality:
   - Added an [anti-misoperation mechanism for gateway buttons](https://developer.tuya.com/en/docs/app-development/preventAccidentalTouch?id=Kemb9loza2c7u) to prevent accidental device resets and thus enhance operational safety.
  -  Added a [remote restart feature](https://developer.tuya.com/en/docs/app-development/deviceRemoteRestart?id=Kemba07zlpjkz) to restart a device immediately or at a scheduled time.
  -  Added a new feature to [get the Wi-Fi network list of combo devices](https://developer.tuya.com/en/docs/app-development/exspansion-activator-wifi-list?id=Kelxju4tvpvt2). This feature helps to automatically get available networks and improve the pairing success rate.

## v6.2.0

- Release date: April 3, 2025

- New features:
   - Supported bulk pairing of combo devices in Wi-Fi Easy Connect mode.
   - Supported to turn on or off the touch tone on panels.
   - Supported bulk OTA update of Bluetooth mesh sub-devices.
   - Optimized the control of low power IP cameras.
   - Supported to integrate AI agents.
   - Adapted to Android 15.

## v6.0.0

- Release date: December 27, 2024
    - Supported batch OTA updates for Mesh sub-devices.
    - Optimized the MQTT connection and sending speed.
    - Optimized the user interaction experience of device pairing BizBundle.

## v5.17.0

- Release date: October 29, 2024
    - Added the RN debugging capability.
    - BizBundle demo: 
        - Added the single category entry demonstration for device pairing.
        - Added the value-added service demonstration for camera.
    - Added the single category jump capability for device pairing BizBundle.
 
## v5.16.0

- Release date: September 11, 2024 
    - Fixed known issues.


## v5.15.0

- Release date: August 12, 2024
- SDK
  - Optimized Bluetooth device connectivity.
      - Improved the connection speed of Bluetooth devices by about 30%.
  - Added support for single-bank OTA updates for Bluetooth devices.
      - Optimized to address potential issues with limited or insufficient flash storage space of Bluetooth chips.
  - Speeded ​​up Bluetooth mesh pairing.
      - Worked with TuyaOS Mesh 2.1 to achieve a 10x increase in pairing speed.
  - Offered Message Management BizBundle SDK.
       - Control the message push type: You can now enable or disable push notifications for different types of messages, including home, notification, and alert.
      - Set up Do Not Disturb (DND) period: Set up the desired DND period for device push messages, allowing you to avoid interruptions during specific time periods.

## v5.11.0

- Release date: April 11, 2024
- SDK
	- Fixed other known issues.

## v5.8.0

- Release date: January 12, 2024
- SDK
   - Optimized network performance.
   - Added [Scene Creation BizBundle SDK](https://developer.tuya.com/en/docs/app-development/core-linkage-builder?id=Kd01qte01bo7v).
   - Optimized the IPC SDK with audio and video channels and codec performance.
   - Fixed other known issues.
- UI BizBundle
   - Adapted to Android 14.
   - Optimized the pairing experience using Device Pairing UI BizBundle.
   - Optimized Matter experience.
   - Supported the **No Action** setting, allowing the light scenarios not to apply to a specific light. For example, bedroom bedside lights and sensor lights do not need to follow the lighting scenario of the entire room.
   - Added background image and background color features.

## v5.2.0

- Release date: October 12, 2023
- New features
   - [Device Pairing BizBundle SDK](https://developer.tuya.com/en/docs/app-development/extension-activator?id=Kcy2e8oeopwdp)
   - [Group Management BizBundle SDK](https://developer.tuya.com/en/docs/app-development/extension-group?id=Kcy2ec0w0er05)
   - [Device Management BizBundle SDK](https://developer.tuya.com/en/docs/app-development/extension-device-info?id=Kcy2eamalg65b)
   - [Home Management BizBundle SDK](https://developer.tuya.com/en/docs/app-development/extension-family?id=Kcy2e6k4hcmxc)

- New updates:
   - Added the navigation to the service ticket for device unbinding in the FAQ UI BizBundle.
   - Added the video cut solution for dual-lens cameras in the IPC UI BizBundle.
   - Added support for switching language in UI BizBundle.
   - Optimized the Device Details UI BizBundle regarding information display for Tap-to-Run and automation.
   - Fixed other known issues.

## v5.1.0

- Release date: July 17, 2023
- New updates:
   * Launched the [Matter SDK](https://developer.tuya.com/en/docs/app-development/matterPairEntry?id=Kcr7qosh28kl6) and allowed users to pair and control Matter devices and get information about these devices.
   * Added pairing by auto discovery of Matter devices to Device Pairing UI BizBundle.
   * Optimized the multilingual text to indicate network unavailability that might occur during device pairing.
   * Fixed the incorrectly displayed online or offline status of Bluetooth mesh devices.
   * Fixed the errors that might occur during the process of pairing and binding TuyaLink-based devices with QR code.
   * Fixed other known issues.

## v5.0.1

- Release date: April 20, 2023
- New updates:
   * Allowed Wi-Fi and Bluetooth combo devices to be reset automatically after failed pairing. This feature supports firmware v3.6.1 and later.

## v5.0.0

- Release date: April 17, 2023
- New updates:
   * Supported pairing and controlling Matter devices.
   * Adapted UI BizBundles to Android 13.
   * Supported the development on top of Smart MiniApp.
   * Added the entry to pairing with QR code.
   * Fixed known issues.