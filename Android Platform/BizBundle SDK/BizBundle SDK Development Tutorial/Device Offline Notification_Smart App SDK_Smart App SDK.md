# Device Offline Notification

# Device Offline Notification

## Overview

The device offline notification enables you to:
- Check support for offline notifications
- Get offline notification status
- Update offline notification status

## Implementation

### Initialization

Get the management class for device offline notifications.

```Kotlin
val manager = DeviceBusinessDataManager.getInstance().getDeviceOfflineReminderManager()
```

### Step 1: Check support for offline notifications

Check if the device supports offline notifications by device ID.

```Kotlin
manager.getOfflineReminderSupportStatus(deviceId,
    object : ResultListener<IsSupportOffLineBean?> {
        override fun onFailure(
            response: BusinessResponse?,
            isSupoort: IsSupportOffLineBean?,
            apiName: String?
        ) {

        }

        override fun onSuccess(
            response: BusinessResponse?,
            offLineBean: IsSupportOffLineBean?,
            apiName: String?
        ) {

        }
    })
```

### Step 2: Get offline notification status

If the device supports offline notifications, request the current offline notification status by device ID.

```Kotlin
manager.getOfflineReminderStatus(deviceId,
    object : ResultListener<ArrayList<OffLineStatusBean?>?> {
        override fun onFailure(
            response: BusinessResponse?,
            p1: ArrayList<OffLineStatusBean?>?,
            apiName: String?
        ) {

        }

        override fun onSuccess(
            response: BusinessResponse?,
            statusBeans: ArrayList<OffLineStatusBean?>?,
            apiName: String?
        ) {

        }
    })
```

### Step 3: Update offline notification status

With the status obtained in the previous step, update the offline notification status with the device ID and **offline notification toggle**.

```Kotlin
manager.updateOfflineReminderStatus(deviceId, isOpen, object : ResultListener<Boolean> {
    override fun onFailure(response: BusinessResponse?, isOpen: Boolean?, apiName: String?) {

    }

    override fun onSuccess(response: BusinessResponse?, isOpen: Boolean?, apiName: String?) {
        Toast.makeText(
            this@DeviceOfflineRemindSettingActivity,
            resources.getString(R.string.update_success),
            Toast.LENGTH_SHORT
        ).show()
    }
})
```

## Demo

This topic describes the service implementation in the sequence of read and create operations. In real-world projects, you can implement them as needed. For more information, see the [Offline Notification Module](https://github.com/tuya/tuya-home-android-sdk-sample-kotlin/tree/main/bizsdk_sample/devicebiz/src/main/java/com/thingclips/smart/devicebiz/biz/offline) in the [BizBundle SDK Demo](https://github.com/tuya/tuya-home-android-sdk-sample-kotlin/tree/main/bizsdk_sample).