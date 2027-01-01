# Anti-Misoperation Mechanism for Buttons

# Anti-Misoperation Mechanism for Buttons
## Purpose

Resolve the issue of the gateway resetting after the gateway button is accidentally pressed.


## Integration

:::info
The UI BizBundle must be v6.2.0 or later.
:::


```ruby
source 'https://github.com/tuya/tuya-pod-specs.git'
platform :ios, '11.0'

target 'Your_Project_Name' do
    pod "ThingSmartBusinessExtensionKit"
end
```


## API description

### Model

**Management class of the button anti-misoperation**


```swift
open class ThingAntiMisoperationManager : NSObject {
    ...
}
```


**Listener for the button anti-misoperation**


```swift
public protocol ThingAntiMisoperationManagerListener : NSObjectProtocol {
    optional func antiMisoperationManager(_ manager: ThingAntiMisoperationManager, statusDidUpdate status: Bool)
}
```


### APIs of the button anti-misoperation management

* Add a listener.

   
    ```swift
    open func add(_ listener: any ThingAntiMisoperationManagerListener)
    ```
       

   | Request parameter | Type | Description |
   | ---- | ---- | ---- |
   | listener | ThingAntiMisoperationManagerListener | The listener object. |

* Remove a listener.

   
    ```swift
    open func remove(_ listener: any ThingAntiMisoperationManagerListener)
    ```
       

   | Request parameter | Type | Description |
   | ---- | ---- | ---- |
   | listener | ThingAntiMisoperationManagerListener | The listener object. |


* Check whether the device supports the button anti-misoperation mechanism.

   
    ```swift
    open func isSupport(success: ((Bool) -> Void)?, failure: ((any Error) -> Void)? = nil)
    ```
       

   | Request parameter | Type | Description |
   | ---- | ---- | ---- |
   | success | Boolean | The success callback. `true`: supported. `false`: not supported. |
   | failure | error | The error message. |


* Get the button anti-misoperation status.

   
    ```swift
    open func getStatus()
    ```
       

   :::info
   Get the status callback via the listener.
   :::



* Update the button anti-misoperation status.

   
    ```swift
    open func updateStatus(_ status: Bool)
    ```
       

   | Request parameter | Type | Description |
   | ---- | ---- | ---- |
   | status | Boolean | The button anti-misoperation status. |

   :::info
   Get the status callback via the listener.
   :::

### Example

```mermaid
sequenceDiagram

  Service Layer ->> SDK: Check support for button anti-misoperation
  SDK -->> Service Layer: Supported or not

  alt Supported
  Service Layer ->> SDK: Set a listener
  Service Layer ->> SDK: Get the status
  SDK -->> Service Layer: Get the status callback via the listener
  Service Layer ->> SDK: Update the status
  SDK -->> Service Layer: Get the status callback via the listener
  end

```

## Demo

For more information, see the [Demo](https://github.com/tuya/tuya-home-ios-sdk-sample-swift).