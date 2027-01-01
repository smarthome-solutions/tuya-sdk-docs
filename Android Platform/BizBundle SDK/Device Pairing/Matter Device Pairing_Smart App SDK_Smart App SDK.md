# Matter Device Pairing

# Matter Device Pairing
Matter device pairing applies to both the Tuya-enabled and third-party Matter devices. The API calls for both types of devices remain consistent, but their pairing behavior differs. Matter device pairing supports auto-discovery, QR code scan, and manual setup code.

## System requirements

To control a Matter device, the following requirements must be met.
- Android O (6.0, API level 23 or later).
- Required permissions: Bluetooth, location, and Wi-Fi.

## Method 1: QR code or manual setup code

### Step 1: Parse QR code or manual setup code

If the code is wrong, the device model is not returned.

```java
val payload = ThingActivatorCoreKit.getMatterOperateManager().checkMatterCodeInvalid(qrString)
```

**Parameter description**

| Parameters | Description |
| ---- | ---- |
| qrString | The information read from the QR code or manual setup code. |

### Step 2: Connect to a device

```java
val builder = ConnectDeviceBuilder().apply {
                spaceId = homeId
                setupPayload = matterQrCodeBean
                timeout = 60
                connectCallback = object : IThingConnectDeviceCallback {
                    override fun onFound(
                        isThingMatter: Boolean,
                        deviceType: MatterDeviceTypeEnum?
                    ) {

                    }

                    override fun onConnected(connectResult: ConnectResult?) {

                    }

                    override fun onError(errorCode: String?, errorMsg: String?) {

                    }
                }
            }

ThingActivatorCoreKit.getMatterOperateManager().connectDevice(builder)
```

**Parameter description**

| Parameters | Description |
| ---- | ---- |
| spaceId | The ID of the home with which the device is bound. |
| setupPayload | The device entity extracted from the QR code or manual setup code. |
| timeout | The timeout value, in seconds. |
| connectCallback | The connection callback. |

### Step 3: Pair a device

The SDK automatically selects the optimal pairing option based on the advertising data. It then sends the selection to the business layer through the callback for displaying on the respective app page. There are three pairing options:

- Tuya-specific pairing
- Sharing and pairing
- Third-party pairing

```java
val builder = ThingDeviceActiveBuilder().apply {
            connectResult = matterConnectResult
            matterPayload = matterQrCodeBean
            relationId = spaceId
            ssid = ssid
            password = password
            timeOut = timeOut
              gwId = gwId
            activeModel = ThingDeviceActiveModeEnum.MATTER
            listener = object :IThingMatterThirdPartDeviceActiveExt{
                override fun onActiveError(errorBean: ThingDeviceActiveErrorBean) {

                }

                override fun onActiveLimited(limitBean: ThingDeviceActiveLimitBean) {

                }

                override fun onActiveSuccess(deviceBean: DeviceBean) {

                }

                override fun onDeviceAttestationFailed(deviceControllerPtr: Long,devicePtr: Long,errorCode: Int){
                    //Uncertified device

                }

                override fun onBind(devId: String) {

                }

                override fun onFind(devId: String) {

                }

            }
        }
val activeManager = ThingActivatorCoreKit.getActiveManager().newThingActiveManager()
activeManager.startActive(builder)
```

**Parameter description**

| Parameters | Description |
| ---- | ---- |
| ssid | The SSID of the Wi-Fi network. The value cannot be empty for a comb device. |
| password | The password of the Wi-Fi network. The value cannot be empty for a comb device. |
| gwId | The gateway ID. A Tuya-enabled Thread sub-device is bound with the corresponding gateway. |
| connectResult | The data model returned by the method `connect`. |
| matterPayload | The device model extracted from the setup code. |
| relationId | The ID of the current home. |
| timeout | The timeout value, in seconds. |
| activeModel | The pairing capability enum. |
| listener | The callback for the result of pairing. |

## Method 2: Matter device scan

### Step 1: Scan for nearby devices

The SDK can discover wired Matter gateways, Thread sub-devices, and Matter combo devices in pairing mode. Before the scan, register the notification of the scan result. For a wired Matter gateway, it must be on the same network as the mobile phone in order to be discovered. When the SDK receives the Matter broadcast packet, it forwards the device information through a notification.

```java
val scanKey = ThingActivatorCoreKit.getScanDeviceManager()
            .startMatterDeviceSearch(120 * 1000, object : ThingActivatorScanCallback {
                override fun deviceFound(deviceBean: ThingActivatorScanDeviceBean) {

                }

                override fun deviceRepeat(deviceBean: ThingActivatorScanDeviceBean) {

                }

                override fun deviceUpdate(deviceBean: ThingActivatorScanDeviceBean) {

                }

                override fun scanFailure(failureBean: ThingActivatorScanFailureBean) {

                }

                override fun scanFinish() {

                }

            })
```

**Parameter description**

| Parameters | Description |
| ---- | ---- |
| timeout | The timeout value, in milliseconds. |

### Step 2: Pair a device

The SDK automatically selects the optimal pairing option based on the advertising data. It then sends the selection to the business layer through the callback for displaying on the respective app page. There are three pairing options: Tuya-specific pairing, sharing and pairing, and third-party pairing.

```java
val builder = ThingDeviceActiveBuilder().apply {
              thingActivatorScanDeviceBean = scanDevicebean
            relationId = spaceId
            ssid = ssid
            password = password
            timeOut = timeOut
              gwId = gwId
            activeModel = ThingDeviceActiveModeEnum.MATTER_DISCOVERY
            listener = object :IThingMatterThirdPartDeviceActiveExt{
                override fun onActiveError(errorBean: ThingDeviceActiveErrorBean) {

                }

                override fun onActiveLimited(limitBean: ThingDeviceActiveLimitBean) {

                }

                override fun onActiveSuccess(deviceBean: DeviceBean) {

                }

                override fun onDeviceAttestationFailed(deviceControllerPtr: Long,devicePtr: Long,errorCode: Int){
                    //Uncertified device

                }

                override fun onBind(devId: String) {

                }

                override fun onFind(devId: String) {

                }

            }
        }
val activeManager = ThingActivatorCoreKit.getActiveManager().newThingActiveManager()
activeManager.startActive(builder)
```

**Parameter description**

| Parameters | Description |
| ---- | ---- |
| thingActivatorScanDeviceBean | The discovered device. |
| ssid | The SSID of the Wi-Fi network. The value cannot be empty for a comb device. |
| password | The password of the Wi-Fi network. The value cannot be empty for a comb device. |
| gwId | The gateway ID. A Tuya-enabled Thread sub-device is bound with the corresponding gateway. |
| relationId | The ID of the current home. |
| timeout | The timeout value, in seconds. |
| activeModel | The pairing capability enum. |
| listener | The callback for the result of pairing. |

## Device attestation callback

The callback to invoke when an attempt is made to pair a device that is not Matter-certified. After this callback is invoked, the pairing process will be suspended until the user chooses to continue or cancel.

```java
fun onDeviceAttestationFailed(
        deviceControllerPtr: Long,
        devicePtr: Long,
        errorCode: Int
    )
```

**Parameter description**

| Parameters | Description |
| ---- | ---- |
| deviceControllerPtr | The pointer to the `DeviceController` object. |
| devicePtr | The pointer to the device object address in the pairing process. |
| errorCode | The error message for an uncertified device. |

## Trust uncertified device and continue pairing

If the user chooses to add an uncertified Matter device, call this method to continue the pairing process.

```java
ThingActivatorCoreKit.getMatterOperateManager()
                                    .continueCommissioningAfterAttestationFailure(
                                        deviceControllerPtr,
                                        devicePtr, true
                                    )
```

**Parameter description**

| Parameters | Description |
| ---- | ---- |
| deviceControllerPtr | The pointer to the `DeviceController` object. |
| devicePtr | The pointer to the device to pair. |
| ignoreAttestationFailure | Specifies whether to ignore the attestation failure.<ul><li>`true`: Yes</li><li>`false`: No</li></ul> |

## Error codes

| Error codes | Description | Solution |
| ---- | ---- | ---- |
| 3000 | Failed to assign `nodeId`. | Check the network status and determine whether the user is the admin of the current home. |
| 3003 | Failed to connect to the device over Bluetooth. | Check whether the Bluetooth and location permissions are granted. |
| 3004 | mDNS scan timeout. | Check whether the mobile phone and device run on the same LAN. |
| 3005 | `commissionDevice` failed. | None. |
| 3007 | A timeout error has occurred while establishing a PASE session with a connected device. | Check whether the device is in pairing mode. |
| 3008 | `commissionDevice` timeout. | None. |
| 3011 | Failed to establish a PASE session with a connected device. | None. |
| 3017 | Failed to activate a third-party Matter device. | None. |
| 3019 | The specified gateway does not exist, or the gateway is not online on a LAN. | Check whether the mobile phone and the gateway run on the same LAN. |
| 3013 | Global error codes | None. |
| 10002 | Invalid parameter. | None. |
| 10003 | Failed to create a pairing token. | None. |