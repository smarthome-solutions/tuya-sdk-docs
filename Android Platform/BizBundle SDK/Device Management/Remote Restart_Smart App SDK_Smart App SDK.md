# Remote Restart

# Remote Restart
This topic describes how to integrate remote device restart functionality, allowing device restart control by using the mobile app.

## Check support for remote restart

**API description**


```kotlin
abstract fun isSupportDeviceRestart(deviceId: String,callback: IThingResultCallback<Boolean>)
```


**Parameters**

| Parameter | Description |
| ---- | ---- |
| deviceId | The device ID. |
| callback | The callback function. |

**Example**


```java
DeviceRestartServiceImpl.isSupportDeviceRestart(deviceId,object : IThingResultCallback<Boolean>{
            override fun onSuccess(result: Boolean?) {

            }

            override fun onError(errorCode: String?, errorMessage: String?) {

            }
        })
```


## Restart immediately

**API description**


```kotlin
abstract fun rebootImmediately(deviceId: String, callback: IResultCallback
```


**Parameters**

| Parameter | Description |
| ---- | ---- |
| deviceId | The device ID. |
| callback | The callback function. |

**Example**


```kotlin
DeviceRestartServiceImpl.rebootImmediately(it,object : IResultCallback{
                    override fun onError(code: String?, error: String?) {

                    }

                    override fun onSuccess() {

                    }
                })
```


## Add a scheduled task for restart

**API description**


```java
abstract fun addDeviceRebootTimer(
        deviceId: String,
        timer: DeviceTimerWrapperBean,
        callback: IThingResultCallback<String>
    )
```


**Parameters**

| Parameter | Description |
| ---- | ---- |
| deviceId | The device ID. |
| timer | The information about a scheduled task for restart. |
| callback | The callback function. TID is returned. |

Parameters of the `DeviceTimerWrapperBean` class:

| Parameter | Description |
| ---- | ---- |
| time | The time in the format of `HH:mm`. |
| loops |  A 7-digit string composed of `0` or `1`, representing weekly repetition. The first digit indicates Sunday, the second digit indicates Monday, and so on. </br>For example, `1000000` indicates repeat on Sunday, `1100000` indicates repeat on Sunday and Monday, `1111111` indicates repeat every day, and `0000000` indicates no repeat. |
| status | The status. `true`: Enable the scheduled task. `false`: Disable the scheduled task. |
| tid | The ID of the specified scheduled task. |

**Example**


```java
DeviceRestartServiceImpl.addDeviceRebootTimer(
                deviceId,
                timerWrapperDemoBean!!,
                object : IThingResultCallback<String> {
                    override fun onSuccess(result: String?) {

                    }

                    override fun onError(errorCode: String?, errorMessage: String?) {

                    }
                })
```


## Update a scheduled task for restart

**API description**


```kotlin
abstract fun updateDeviceRebootTimer(
        deviceId: String,
        timer: DeviceTimerWrapperBean,
        callback: IResultCallback
    )
```


**Parameters**

| Parameter | Description |
| ---- | ---- |
| deviceId | The device ID. |
| timer | The information about a scheduled task for restart. |
| callback | The callback function. |


**Example**


```java
DeviceRestartServiceImpl.updateDeviceRebootTimer(
                deviceId,
                timerWrapperDemoBean2,
                object : IResultCallback {
                    override fun onSuccess() {

                    }

                    override fun onError(errorCode: String?, errorMessage: String?) {

                    }
                })
```


## Get details of a scheduled remote restart


**API description**


```kotlin
abstract fun getDeviceRebootTimer(
        deviceId: String,
        callback: IThingResultCallback<DeviceTimerWrapperBean>
    )
```


**Parameters**

| Parameter | Description |
| ---- | ---- |
| deviceId | The device ID. |
| callback | The callback function. The details of the scheduled task will be returned. |

**Example**


```java
DeviceRestartServiceImpl.getDeviceRebootTimer(it,object :IThingResultCallback<DeviceTimerWrapperBean>{
                override fun onSuccess(result: DeviceTimerWrapperBean?) {

                }

                override fun onError(errorCode: String?, errorMessage: String?) {

                }
            })
```