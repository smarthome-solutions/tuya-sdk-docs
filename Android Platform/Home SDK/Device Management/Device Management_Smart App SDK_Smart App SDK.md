# Device Management

# Device Management
This topic describes the API methods for Android to get smart device information and manage smart devices. These API methods support operations such as initializing devices, listening for devices, controlling devices, querying device information, modifying device names, removing devices, restoring factory defaults, querying Wi-Fi signal strength, and recycling device resources.

## Functional description

- The returned data of devices is sent to receivers in asynchronous messages.

- API methods are available to send commands and update the firmware.

- The `IThingDevice` class enables notifications of device status. You can register callbacks to get notifications in specific conditions. For example, devices receive data, devices are removed, or get online or offline, or the mobile phone's network changes.

- <span id="DeviceBean">The following table describes the data types of `DeviceBean`.</a>

   | Property | Type | Description |
   | ---- | ---- | ---- |
   | devId | String | The device ID. |
   | mac | String | The MAC address of a device. |
   | ip | String | The IP address of a device. |
   | name | String | The name of a device. |
   | iconUrl | String | The URL of a device icon. |
   | schema | String | The type of data point (DP). |
   | productId | String | The product ID (PID). The devices of the same PID are assigned the same value of `schema`. |
   | timezoneId | String | The ID of the time zone in which a device is located. |
   | category | String | The type of device (deprecated). To get the device type, you need to use the `category` field of `ProductBean`. |
   | pv | String | The version of a gateway protocol. |
   | bv | String | The generic firmware version of a gateway. |
   | time | Long | The time when a device is activated. |
   | schemaMap | Map | The cached data of `schema`. |
   | dps | Map | Current data of a device. `key` means a DP ID and `value` means the value of the DP ID. For more information, see [Data points](https://developer.tuya.com/en/docs/app-development/andoird_device_control?id=Kaixh4pfm8f0y#DeviceFunction). |
   | uuid | String | The UUID of a device. |
   | localKey | String | The local communication key of a device on a LAN. Required for sending LAN control commands. |
   | parentId/parentDevId | String | The parent device ID. If the current device is a sub-device (such as a Zigbee or Bluetooth sub-device), this field points to the gateway ID to which it is attached. |
   | verSw | String | The firmware version (Software Version) of a device. |
   | dpCodes | Map<String, Object> | The mapping table of standard DP codes of a device (for example, `"switch_led": true`). In newer systems, using DP codes instead of the legacy DP IDs is recommended. |
   | dpName | Map<String, String> | The multilingual name mapping table of DPs. |
   | isCloudOnline() | Boolean | (Method) The cloud-only online status. Differs from `getIsOnline`, which returns `true` when the device is online either in the cloud or on a LAN. |
   | supportAutoUpgrade | Boolean | Indicates whether a device supports automatic OTA upgrades. |
   | hasMqttCommunication | Boolean | Indicates whether a device currently has MQTT (Wi-Fi) communication capability. |
   | hasBleCommunication | Boolean | Indicates whether a device currently has Bluetooth Low Energy (BLE) communication capability. |
   | isMatter() | Boolean | (Method) Indicates whether a device is a Matter protocol device (including Tuya Matter and third-party Matter). |
   | getIsOnline | Boolean | Indicates whether a device is online on a local area network (LAN) or in the cloud. |
   | isLocalOnline | Boolean | Indicates the device status on a LAN. |
   | supportGroup | Boolean | Indicates whether a device supports groups. If not, go to the [Tuya Developer Platform](https://platform.tuya.com) to enable this feature. |
   | isShare | Boolean | Indicates whether a device is a shared device. |
   | virtual | Boolean | Indicates whether a device is a virtual device. |
   | isZigBeeWifi | Boolean | Indicates whether a device is a Zigbee gateway device. |
   | hasZigBee | Boolean | Indicates whether a Zigbee device exists. |
   | nodeId | String | Applies to a gateway and its sub-devices. It is an attribute of a sub-device that indicates its short address ID. Each sub-device of the same gateway is assigned a unique value of `nodeId`. |
   | meshId | String | Applies to a gateway and its sub-devices. It is an attribute of a sub-device that indicates the ID of its gateway. |
   | lon | String | The longitude of a device. |
   | lat | String | The latitude of a device. |
   | productBean | ProductBean | The [product information](#ProductBean). |
   | accessType | NSInteger | 0: Tuya Device, 1: Matter Device, 2: TuyaLink Device. |
   | thingModel | ThingSmartThingModel | The Thing model. Required when `accessType == 2`.<br />Before using it, retrieve it through `-getThingModelWithProductId:(String pid,IThingDataCallback<ThingSmartThingModel> callback)` or `getThingModelWithProductId(String pid, String productVersion,IThingDataCallback<ThingSmartThingModel> callback);`. |

	:::info
	If the values of `lon` and `lat` are required for device control, call `setLatAndLong` to set the longitude and latitude before pairing.
	```java
	ThingSdk.setLatAndLong(String latitude, String longitude)
	```
	:::

- <span id="ProductBean">Properties of `ProductBean`</span>

   | Property | Type | Description |
   | ---- | ---- | ---- |
   | category | String | The abbreviation of a device type. It indicates the device type of a product. For example, `kg` represents a switch and `cz` represents a socket. For more information, see [Standard Instruction Set](https://developer.tuya.com/en/docs/iot/standarddescription?id=K9i5ql6waswzq#categoryCode). |
   | capability | int | The networking capability. Valid values:<ul><li> `0`: Wi-Fi</li><li> `1`: wired</li><li> `2`: General Packet Radio Service (GPRS)</li><li> `3`: Narrowband Internet of Things (NB-IoT)</li><li> `10`: Bluetooth</li><li> `11`: Bluetooth Mesh</li><li> `12`: Zigbee</li><li> `13`: infrared</li><li> `14`: pairing over Zigbee</li></ul> |
   | resptime | long | The time consumed to load the data from the server side. |
   | supportSGroup | Boolean | Indicates whether standard groups are supported. |

## Initialize a device

### Initialize home data

* Initialize data before device control. You can call the API method in the following code block to get device information from a home.
* Initialization is required only once per app session.
* Initialization is also required after users switch between homes.

	```java
	ThingHomeSdk.newHomeInstance(homeId).getHomeDetail(new IThingHomeResultCallback() {
		@Override
		public void onSuccess(HomeBean homeBean) {

		}

		@Override
		public void onError(String errorCode, String errorMsg) {

		}
	});
	```

- `HomeBean` is returned by the `onSuccess` method.
- Call `getDeviceList` of `HomeBean` to get a list of devices.

	```java
	List<DeviceBean> deviceList = homeBean.getDeviceList();
	```

### Initialize the device control class

Initializes the device control class `IThingDevice` using a device ID.

**API description**

```java
ThingHomeSdk.newDeviceInstance(String devId);
```

**Parameters**

| Parameter | Description |
| ---- | --- |
| devId | The device ID. |

**Example for Java**

```java
IThingDevice mDevice = ThingHomeSdk.newDeviceInstance(deviceBean.getDevId());
```

## Listen for devices

### Register a device listener

`IThingDevice` listens for device information, including:

- DP data
- Device name
- Device online status and removal

**API description**

```java
IThingDevice.registerDevListener(IDevListener listener)
```

**Parameters**

| Parameter | Description |
| ---- | --- |
| listener | The listener for device status. |

**`IDevListener` API**

```java
public interface IDevListener {

	/**
	* Updates the DP.
	*
	* @param devId The ID of the device.
	* @param dpStr The updated DP. It is a JSON string in the following format: {"101": true}.
	*/
	void onDpUpdate(String devId, String dpStr);

	/**
	* The callback of device removal.
	*
	* @param devId The device ID.
	*/
	void onRemoved(String devId);

	/**
	* The callback executed when the device goes online or offline. If the sub-device is powered off or disconnected from the network, the server executes the callback three minutes after the event occurs.
	*
	* @param devId The ID of the device.
	* @param online Indicates whether the device is online. A value of `true` indicates that the device is online.
	*/
	void onStatusChanged(String devId, boolean online);

	/**
	* The callback executed when the network status changes.
	*
	* @param devId The ID of the device.
	*  @param status Indicates whether the network is available. A value of `true` indicates that the network is available.
	*/
	void onNetworkStatusChanged(String devId, boolean status);

	/**
	* The callback of device updates.
	*
	* @param devId The ID of the device.
	*/
	void onDevInfoUpdate(String devId);

}
```

:::info
For more information about the DPs of the device, see [Data points](https://developer.tuya.com/en/docs/app-development/andoird_device_control?id=Kaixh4pfm8f0y#DeviceFunction).
:::

**Example for Java**

```java
mDevice.registerDevListener(new IDevListener() {
	@Override
	public void onDpUpdate(String devId, String dpStr) {

	}
	@Override
	public void onRemoved(String devId) {

	}
	@Override
	public void onStatusChanged(String devId, boolean online) {

	}
	@Override
	public void onNetworkStatusChanged(String devId, boolean status) {

	}
	@Override
	public void onDevInfoUpdate(String devId) {

	}
});
```

:::important
Do not use the method `void registerDeviceListener(IDeviceListener listener)`. The method only applies to standard devices. It is unavailable to this API.
:::

### Unregister a device listener

Unregisters a device listener when no longer needed.

**API description**

```java
IThingDevice.unRegisterDevListener()
```

**Example for Java**

```java
mDevice.unRegisterDevListener();
```

<div style="display:none">
<!--## 查询设备是否支持离线提醒-->

Checks whether a device supports offline reminders.

**API description**

```java
void getOfflineReminderSupportStatus(String hdId, IThingResultCallback<IsSupportOffLineBean> callback);
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| hdId | The device ID. |
| callback | The callback of the query result. |

**Example for Java**

```java
 mDevice.getOfflineReminderSupportStatus(deviceId, new IThingResultCallback<IsSupportOffLineBean>() {
            @Override
            public void onSuccess(IsSupportOffLineBean result) {

            }

            @Override
            public void onError(String errorCode, String errorMessage) {

            }
        });
    }
```
</div>

## Query device information

Queries a single DP. The response is asynchronously returned by `IDevListener.onDpUpdate()`.

:::important
This API method applies to DPs that do not initiate data transmission. For example, query countdown information. To query standard DPs, call `getDps()` in `DeviceBean`.
:::

**API description**

```java
mDevice.getDp(String dpId, IResultCallback callback);
```

**Example for Java**

```java
mDevice.getDp(dpId, new IResultCallback() {
	@Override
	public void onError(String code, String error) {

	}

	@Override
	public void onSuccess() {

	}
});
```

## Rename a device

Renames a device. This update can be synchronized to multiple devices.

**API description**

```java
// Renames a device.
mDevice.renameDevice(String name,IResultCallback callback);
```

**Example for Java**

```java
mDevice.renameDevice("The name of the device", new IResultCallback() {
	@Override
	public void onError(String code, String error) {
		// Failed to rename the device.
	}
	@Override
	public void onSuccess() {
		// The device is renamed successfully.
	}
});
```

**Next steps**

After the device is renamed, `IDevListener.onDevInfoUpdate()` receives a notification. Call the following method to get the latest data and refresh the device information.

```java
ThingHomeSdk.getDataInstance().getDeviceBean(String devId);
```

## Remove a device

Removes a device from a list of devices.

**API description**

```java
void removeDevice(IResultCallback callback);
```

**Example for Java**

```java
mDevice.removeDevice(new IResultCallback() {
	@Override
	public void onError(String errorCode, String errorMsg) {
	}

	@Override
	public void onSuccess() {
	}
});
```

## Restore factory defaults

Restores factory defaults of a device. Then, the device data is cleared. The device enters the mode pending pairing again. A Wi-Fi device enters the Wi-Fi Easy Connect (EZ) mode by default.

**API description**

```java
void resetFactory(IResultCallback callback);
```

**Example for Java**

```java
mDevice.resetFactory(new IResultCallback() {
	@Override
	public void onError(String errorCode, String errorMsg) {
	}

	@Override
	public void onSuccess() {
	}
});
```

## Query the Wi-Fi signal strength

Queries the Wi-Fi signal strength of a device.

**API description**

```java
void requestWifiSignal(WifiSignalListener listener);
```

**Example for Java**

```java
mDevice.requestWifiSignal(new WifiSignalListener() {

	@Override
	public void onSignalValueFind(String signal) {

	}

	@Override
	public void onError(String errorCode, String errorMsg) {

	}
});
```

## Recycle device resources

Recycles device resources when an application or the `Activity` field is disabled.

**API description**

```java
void onDestroy()
```

**Example for Java**

```java
mDevice.onDestroy();
```

## Wake up low-power devices

For some low-power devices, wake the device before controlling it. You can use the following API to attempt to wake up the device.

:::important
The wake-up process for a low-power device takes some time (typically 3–5 seconds, though this can vary by device). It is recommended to call this method in advance at an appropriate time.
:::

**API description**

```
void lowPowerDeviceAwake(String devId, long timeout, IThingResultCallback<LowPowerAwakeRsp> callback);
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| devId | The wake-up device ID. |
| timeout | The timeout period. |
| callback |The callback that returns the wake-up result. |

**Enum definition**

`LowPowerAwakeRsp`

| Enum value | Description |
| --- | --- |
| `UNSUPPORT` | The wake-up feature is not supported (a wake-up packet will still be sent). |
| `SUCCESS` | Wake-up was successful, or the device was already awake. |
| `AWAKE_TIMEOUT` | The wake-up attempt timed out. |

**Sample code**

```objc
ThingOSDevice.getDeviceOperator().lowPowerDeviceAwake(params.deviceId, params.timeout, new IThingResultCallback<LowPowerAwakeRsp>() {
        @Override
       public void onSuccess(LowPowerAwakeRsp result) {
         //awake result
       }

     @Override
     public void onError(String errorCode, String errorMessage) {
     //awake fail
    }
});
```

## Export device information

In accordance with the requirements of the EU's Data Act, starting from September 12, 2025, IoT companies must support users in exporting device data and allow users to request data holders to share data with third parties within the EU. To meet this requirement, Tuya provides relevant APIs for device information export.

**API description**

```
    /**
     * Export user device list information.
     * This method limits the number of devices in a single device list query to 10 devices.
     *
     * @param devList  List of device IDs.
     * @param callback Callback {@link com.thingclips.smart.android.user.api.IUserDeviceInfoCallback}.
     */
    void exportUserDeviceListInfo(List<String> devList, IUserDeviceInfoCallback callback);
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| devList | List of devices requiring data export. |
| callback | Callback. |

**Sample code**

```java
        List<String> devList = new ArrayList<>();
        devList.add("deviceId1");
        devList.add("deviceId2");
        devList.add("deviceId3");
        ThingHomeSdk.getUserInstance().exportUserDeviceListInfo(devList, new IUserDeviceInfoCallback() {
            @Override
            public void onSuccess(ArrayList<Map> deviceListInfo) {
                
            }

            @Override
            public void onError(String code, String error) {

            }
        });
```
An array of device information will be returned after a successful callback.

```objc
[
    {
        "activeTime": 1698842659,
        "devId": "6c0c70209d00d999f7jhwy",
        "dps":
        [
            {
                "dpCode": "switch_1",
                "dpName": "Switch1",
                "dpStatus": "true"
            },
            {
                "dpCode": "switch_2",
                "dpName": "Switch2",
                "dpStatus": "true"
            }
        ],
        "firmwareVersion": "1.1.8",
        "ip": "172.10.10.235",
        "mac": "e82f126407d4",
        "name": "socket",
        "status": "offline"
    }
]
```

:::important
- When exporting device information, limit each export to 10 devices at most to ensure success.
- Control the export frequency. Keep an interval of at least 1 minute between exports to comply with the restriction requirements.
:::