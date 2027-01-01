# SDK Architecture

# SDK Architecture
IPC SDK encapsulates IP camera (IPC) functionalities on top of [Smart Life App SDK](https://developer.tuya.com/en/docs/app-development/app-sdk-smart-home?id=Kaq6lep0vc16u).

## Architecture

The IPC SDK consists of four layers on its architecture: SDK utilities, communication layer, core layer, and vertical business layer.

* SDK utilities: provides common utility methods to implement features, such as JSON serialization and string encoding and decoding.
* Communication layer: encapsulates the implementation of network channels through HTTPS, MQTT, socket, and peer-to-peer (P2P) connections.
* Core layer: supports basic features respecting device management, IPC management, and more.
* Vertical business layer: implements business features, such as device features, alert messages, and cloud-stored video management.

    <img alt="IPC SDK architecture diagram.png" src="https://images.tuyacn.com/content-platform/hestia/17183574949f00eb087a3.png" width="" style="border: 0px">

## Modules

The IPC SDK depends on certain modules provided by the Smart Life App SDK, for example, user management, device management, device pairing, and basic communication. When you integrate the IPC SDK into your project with CocoaPods, these modules are automatically imported.

| Module | Description |
| ---- | ---- |
| ThingSmartCameraKit | IPC features, cloud storage management, alerts, and more |
| ThingSmartCallChannelKit | Call session management (available in SDK v5.11.0 and later) |
| ThingSmartCameraBase | API methods for basic IPC features |
| ThingSmartCameraM | Implement IPC features |
| ThingCameraSDK | API methods for basic IPC features |
| ThingSmartDeviceCoreKit | Device management |
| ThingSmartActivatorKit | Device pairing |
| ThingSmartBaseKit | API methods for user management and generic cloud features |
| ThingSmartP2pChannelKit | P2P connections |
| ThingSmartSocketChannelKit | Implement socket connections |
| ThingSmartMQTTChannelKit | Implement MQTT connections |
| ThingSmartUtil | Implement basic utility methods |
| ThingEncryptImage | Display encrypted images |