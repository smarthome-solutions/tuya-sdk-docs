# Anti-Misoperation Mechanism for Buttons

# Anti-Misoperation Mechanism for Buttons
This anti-misoperation feature prevents accidental triggering of reset buttons to avoid user experience issues.


## Check support for anti-misoperation feature

**Initialization**


```kotlin
private var manager: PreventAccidentalTouchManager? = null
manager = PreventAccidentalTouchManager(deviceId)
```


**API description**


```kotlin
abstract fun isSupportPreventAccidentalTouch(callback: IThingResultCallback<Boolean>)
```


**Parameters**

| Parameter | Description |
| ---- | ---- |
| callback | The callback function. |

**Example**


```java
manager?.isSupportPreventAccidentalTouch(object : IThingResultCallback<Boolean>{
            override fun onSuccess(result: Boolean?) {

            }

            override fun onError(errorCode: String?, errorMessage: String?) {

            }
        })
```


## Add a listener

:::important
You need to add a listener to get the anti-misoperation status. The added listener will return the current status of the anti-misoperation switch in real time. The return value `true` means the anti-misoperation mode is enabled, and `false` means the anti-misoperation mode is disabled.
:::

**API description**


```kotlin
abstract fun addStatusListener(listener: PreventAccidentalTouchStatusListener)
```


**Parameters**

| Parameter | Description |
| ---- | ---- |
| listener | The listener for the anti-misoperation status. |

**Example**


```kotlin
private val mPreventAccidentalTouchStatusListener: PreventAccidentalTouchStatusListener =
        object : PreventAccidentalTouchStatusListener {
            override fun onStatusUpdate(status: Boolean) {

            }
        }
manager?.addStatusListener(mPreventAccidentalTouchStatusListener)
```


## Remove a listener

**API description**


```java
abstract fun removeStatusListener(listener: PreventAccidentalTouchStatusListener)
```


**Parameters**

| Parameter | Description |
| ---- | ---- |
| listener | The listener for the anti-misoperation status. |

**Example**


```java
override fun onDestroy() {
        manager?.removeStatusListener(mPreventAccidentalTouchStatusListener)
        super.onDestroy()
    }
```


## Get the anti-misoperation status

**API description**


```kotlin
abstract fun getPreventAccidentalTouchStatus()
```


:::important
You need to add a listener to get the anti-misoperation status. The added listener will return the current status of the anti-misoperation switch in real time. The return value `true` means the anti-misoperation mode is enabled, and `false` means the anti-misoperation mode is disabled.
:::

**Example**


```java
manager?.let { preventAccidentalTouchManager ->
            preventAccidentalTouchManager.getPreventAccidentalTouchStatus()
}
```


## Set the anti-misoperation status


**API description**


```kotlin
abstract fun updatePreventAccidentalTouchStatus(status:Boolean)
```


:::important
You need to add a listener to get the anti-misoperation status. The added listener will return the current status of the anti-misoperation switch in real time. The return value `true` means the anti-misoperation mode is enabled, and `false` means the anti-misoperation mode is disabled.
:::

**Parameters**

| Parameter | Description |
| ---- | ---- |
| status | The status. <ul><li>`true`:  The anti-misoperation mode is enabled.</li><li> `false`: The anti-misoperation mode is disabled.</li></ul> |

**Example**


```java
manager?.updatePreventAccidentalTouchStatus(isChecked)
```