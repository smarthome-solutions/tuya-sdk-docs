# Device QR Code Pairing

# Device QR Code Pairing
This feature is for **devices that have a pairing QR code and are already connected to the internet**. The app scans the device's QR code to obtain its UUID, then activates the device and binds it to a home over a direct Message Queuing Telemetry Transport (MQTT) connection.

## Pairing workflow

1. Scan and parse the device's QR code to obtain its UUID.
2. Create a pairing configuration and set the device UUID and target home ID.
3. Set the pairing delegate and start pairing over a direct MQTT connection.
4. Receive the pairing result through the delegate callback.

You do not need to obtain a pairing token separately or provide a Wi-Fi name and password.

## Parse the device QR code

Call the `parseQRCode` method of `ThingSmartActivator` to parse the QR code content.

**Parameters**

| Parameter | Description |
| --- | --- |
| `content` | The raw content obtained by scanning the device's QR code |
| `success` | The callback for successful parsing. In the result, `actionName` identifies how to handle the result, and `actionData` contains the corresponding business data. |
| `failure` | The callback for failed parsing, which returns error information. |

**Example**

```objc
[ThingSmartActivator parseQRCode:@"yourQRCodeContent"
                        success:^(id result) {
    if (![result isKindOfClass:[NSDictionary class]]) {
        NSLog(@"Unexpected QR code parsing result format");
        return;
    }

    NSDictionary *qrCodeDict = (NSDictionary *)result;
    NSString *actionName = qrCodeDict[@"actionName"];
    id actionData = qrCodeDict[@"actionData"];

    NSLog(@"Action Name: %@", actionName);
    NSLog(@"Action Data: %@", actionData);

    // Handle the QR code action specified by actionName.
    // Extract the device UUID from the corresponding business data, then start pairing over a direct MQTT connection.
} failure:^(NSError *error) {
    NSLog(@"Failed to parse QR code: %@", error.localizedDescription);
}];
```

> How you extract the UUID depends on the `actionData` structure for the QR code action. In the following examples, `uuid` is the device UUID already extracted from the QR code parsing result.

## Create a configuration and start pairing

After obtaining the device UUID, create a `ThingSmartPairConfiguration` and set the device UUID and target home ID. Then call `startActiveDeviceWithConfigurations:mode:timeout:` to start pairing.

**API definition**

```objc
- (void)startActiveDeviceWithConfigurations:
            (ThingSmartPairConfiguration *)configurations
                                      mode:(ThingActivatorMode)mode
                                   timeout:(NSTimeInterval)timeout;
```

**Parameters**

| Parameter | Description |
| --- | --- |
| `configurations` | The pairing configuration. Set `uuid` to the device UUID and `gid` to the target home ID as a string. |
| `mode` | The pairing mode. Use `ThingActivatorModeMQTTDirectly` for this scenario. |
| `timeout` | The pairing timeout, in seconds. The example uses `120` seconds. |

**Example**

Declare a pairing instance in the current class and adopt the `ThingSmartActivatorDelegate` protocol:

```objc
@interface YourViewController () <ThingSmartActivatorDelegate>

@property (nonatomic, strong) ThingSmartActivator *directlyActivator;

@end
```

Initialize and retain the pairing instance:

```objc
- (ThingSmartActivator *)directlyActivator {
    if (!_directlyActivator) {
        _directlyActivator = [[ThingSmartActivator alloc] init];
        _directlyActivator.delegate = self;
    }
    return _directlyActivator;
}
```

Start pairing with the device UUID and home ID:

```objc
- (void)startPairingWithUUID:(NSString *)uuid
                    homeId:(long long)homeId {
    if (uuid.length == 0) {
        NSLog(@"Failed to start pairing: device UUID must not be empty");
        return;
    }

    ThingSmartPairConfiguration *configuration =
        [[ThingSmartPairConfiguration alloc] init];

    configuration.uuid = uuid;
    configuration.gid = [NSString stringWithFormat:@"%lld", homeId];

    [self.directlyActivator
        startActiveDeviceWithConfigurations:configuration
                                       mode:ThingActivatorModeMQTTDirectly
                                    timeout:120];
}
```

> Replace `YourViewController` with your actual class name. Retain the `ThingSmartActivator` instance throughout pairing and set its `delegate` before starting pairing to receive the result.

## Receive the pairing result

Implement the following `ThingSmartActivatorDelegate` method to receive device information or error information.

**API definition**

```objc
- (void)activator:(ThingSmartActivator *)activator
 didReceiveDevice:(ThingSmartDeviceModel *)deviceModel
            error:(NSError *)error;
```

**Parameters**

| Parameter | Description |
| --- | --- |
| `activator` | The pairing instance that triggered the callback |
| `deviceModel` | Device information returned after successful pairing |
| `error` | Error information returned when pairing fails |

**Example**

```objc
- (void)activator:(ThingSmartActivator *)activator
 didReceiveDevice:(ThingSmartDeviceModel *)deviceModel
            error:(NSError *)error {
    if (error != nil) {
        NSLog(@"Pairing failed: %@", error.localizedDescription);
        // Show the reason for failure and guide the user to retry as needed for your application.
        return;
    }

    if (deviceModel != nil) {
        NSLog(@"Pairing succeeded: %@", deviceModel);
        // Update the device list or open the device details page.
    }
}
```