# Pair with QR Code on Device

# Pair with QR Code on Device
This method only applies to devices that are connected to the internet.


## Query device UUID

```java
// The URL obtained after the device QR code is scanned.
ThingHomeSdk.getActivatorInstance().deviceQrCodeParse("url", new IThingDataCallback<QrScanBean>() {
            @Override
            public void onSuccess(QrScanBean result) {
                if(result != null){
                    // Get uuid from result.actionData. This parameter will be used as the request parameter in the subsequent pairing process.

                }
            }

            @Override
            public void onError(String errorCode, String errorMessage) {
                // errorCode:QR_PROTOCOL_NOT_RECOGNIZED protocol is unknown.

            }
        });
```

## Initialize pairing parameters

```java
ThingQRCodeActivatorBuilder builder = new ThingQRCodeActivatorBuilder()
        .setUuid(uuid)
        .setHomeId(homeId)
        .setContext(mActivity)
        .setTimeOut(timeout)
        .setListener(new IThingSmartActivatorListener() {

                @Override
                public void onError(String errorCode, String errorMsg) {

                }

                @Override
                public void onActiveSuccess(DeviceBean devResp) {

                }

                @Override
                public void onStep(String step, Object data) {

                }
            }
        ));
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| uuid | The UUID that is returned after a device QR code is scanned. |
| homeId | The home ID. For more information about how to get the value, see [Home Management](https://developer.tuya.com/en/docs/app-development/homemanage?id=Ka6kjkgere4ae). |
| timeout | The timeout value of a pairing task. Default value: `100`. Unit: seconds. |

## Call the pairing method

```java
IThingActivator mThingActivator = ThingHomeSdk.getActivatorInstance().newQRCodeDevActivator(builder);
// Starts pairing.
mThingActivator.start();
// Stops pairing.
mThingActivator.stop();
// Destroys the pairing task.
mThingActivator.onDestory();
```