# What is UI BizBundle SDK for Android?

# What is UI BizBundle SDK for Android?
Tuya UI BizBundle for Android is a vertical service bundle that encompasses logic modules and UI pages. It enables efficient access to comprehensive service modules provided by Tuya and accelerates your development based on Tuya Smart Life App SDK.

## Overview

A bunch of BizBundles are supported, including:

- Mall UI BizBundle
- Device Pairing UI BizBundle
- Device Control UI BizBundle
- IPC UI BizBundle
- Scene UI BizBundle
- FAQ UI BizBundle
- Message Center UI BizBundle
- Home Management UI BizBundle
- OTA UI BizBundle
- Device Details UI BizBundle
- Maps Service UI BizBundle
- Voice Skills Account Linking UI BizBundle
- Group Management UI BizBundle
- Theme Color Configuration BizBundle

## Example

For more information about the example of the UI BizBundle for Android, visit [tuya-ui-bizbundle-android-demo](https://github.com/tuya/tuya-ui-bizbundle-android-demo) on GitHub.

## Architecture

Tuya UI BizBundles for Android can be integrated as services. All features are provided based on services.

<img alt="Architecture" src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/16365416809eb9cffac05.png" width="600">

### Get services

A BizBundle provides `BizCore` with a service protocol. Thus, you can call a specific service method to implement the service.

```mermaid
classDiagram
    Protocol <|.. BizBundle : The BizBundle implements the service protocol.
    Protocol .. BizCore
    BizCore <.. YourClass : Get the instance to implement the service protocol.
    class Protocol{
        +doSomeThing()
    }
    class BizCore{
        +findServiceByInterface() id~Service~
    }
    class BizBundle{
    }
    class YourClass{
        +id~Service~ serviceImpl
    }
```

### Implement services

Certain service protocols of BizBundles are not implemented by default. For example, the Panel Multilingual BizBundle depends on the device pairing service in specific conditions. If the Device Pairing UI BizBundle is not integrated, this service protocol is not implemented. In this case, you can create a class to implement the required service protocol and register it to `BizCore` to improve the features of the BizBundle.

```mermaid
classDiagram
    Service <|.. YourClass : Implement the service protocol.
    BizCore <.. YourClass : Register your service implementation class or instance.
    Service .. BizCore
    BizCore <.. BizBundle
    class BizBundle{
    }
    class Service{
        +doSomeThing()
    }
    class BizCore{
        +registerService(Protocol, Class)
    }
    class YourClass{
        +doSomeThing()
    }
```