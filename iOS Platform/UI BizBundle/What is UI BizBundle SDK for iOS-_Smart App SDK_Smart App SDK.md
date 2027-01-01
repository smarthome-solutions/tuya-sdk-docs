# What is UI BizBundle SDK for iOS?

# What is UI BizBundle SDK for iOS?
Tuya UI BizBundle for iOS is a vertical service bundle that encompasses logic modules and UI pages. It enables efficient access to comprehensive service modules provided by Tuya and accelerates your development based on Tuya Smart Life App SDK.

## Overview

A bunch of BizBundles are supported, including:

- Mall UI BizBundle
- Device Pairing UI BizBundle
- Device Control UI BizBundle
- IPC UI BizBundle
- Scene UI BizBundle
- Cloud Storage UI BizBundle
- FAQ UI BizBundle
- Message Center UI BizBundle
- Home Management UI BizBundle
- OTA UI BizBundle
- Device Details UI BizBundle
- Group Management UI BizBundle

## Architecture

Tuya UI BizBundles for iOS can be integrated as services. All features are provided based on protocols.

<img alt="Architecture" src="https://images.tuyacn.com/content-platform/hestia/1636542075bc9a34e2c16.png" width="600">

Protocols can be used to **get services** or **implement services**.

### Get services

A BizBundle provides `BizCore` with a `service protocol`. Thus, you can call a specific service method to implement the service.

```mermaid
classDiagram
    Protocol <|.. BizBundle : The BizBundle implements the service protocol.
    Protocol .. BizCore
    BizCore <.. YourClass : Get the instance to implement the service protocol.
    class Protocol{
        +doSomeThing()
    }
    class BizCore{
        +serviceOfProtocol() id~Protocol~
    }
    class BizBundle{
    }
    class YourClass{
        +id~Protocol~ serviceImpl
    }
```

### Implement services

Certain service protocols of BizBundles are not implemented by default. For example, the Panel Multilingual BizBundle depends on the device pairing service in specific conditions. If the Device Pairing UI BizBundle is not integrated, this service protocol is not implemented. In this case, you can create a class to implement the required service protocol and register it to `BizCore` to improve the features of the BizBundle.

```mermaid
classDiagram
    Protocol <|.. YourClass : Implement the service protocol.
    BizCore <.. YourClass : Register your service implementation class or instance.
    Protocol .. BizCore
    BizCore <.. BizBundle
    class BizBundle{
    }
    class Protocol{
        +doSomeThing()
    }
    class BizCore{
        +registerService(Protocol, Instance)
        +registerService(Protocol, Class)
        +registerRouteWithHandler(Block)
    }
    class YourClass{
        +doSomeThing()
    }
```