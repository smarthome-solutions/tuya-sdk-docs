# Privacy Authorization for AI Smart Device

# Privacy Authorization for AI Smart Device
## Overview

When customizing a device panel, you can trigger an AI privacy agreement check and parental verification as needed, and decide the subsequent device page flow based on the check results. This topic describes the development steps for implementing this capability by integrating the SDK: [prepare](#integration), [call the APIs](#invokeapi), and [handle the results](#process).


### Trigger timing and handling flow

When entering the **custom single-device panel**, call `PanelCommonService.showDeviceAIAndChildPrivacyIfNeeded()` once on the main thread. Based on the current device, product configuration, and logged-in account, the component handles the following two items in sequence. Do not call it on the group page.

| Flow | When displayed | User operation |
| ------------------------------ | -------------------------------------------------------- | ------------------------------------------------------------ |
| Device usage agreement (including AI-related agreements) | When the current device has agreements pending signature | View the agreement, check the consent box, and tap **Continue**. After signing succeeds, check parental verification. |
| Child privacy and parental verification | When parental verification is enabled for the product and the current account has not yet authorized it or the parental verification has expired | Tap **Verify** in the prompt to enter the verification miniapp. The component dismisses the prompt after receiving the notification from this verification miniapp. |

When both items are required, complete the agreement first, then verify. When only one item is required, display only the corresponding prompt. When neither item needs to be handled, call back `CONTINUE` directly.


<a id="integration"></a>

## Integration preparation

The following example applies to AndroidX applications that have already integrated the SmartLife App SDK. When integrating the BizBundle for the first time, first [integrate with Framework](https://developer.tuya.com/en/docs/app-development/integration?id=Ka8qhzk13vkfq) and [integrate with the miniapp SDK](https://developer.tuya.com/en/docs/app-development/mini-app-sdk-integration?id=Kcwzmgsmy3zg4).

- **Project configuration**: Configure the dependency repositories according to the [official example](https://github.com/tuya/tuya-ui-bizbundle-android-demo/blob/master/build.gradle), including the Tuya commercial repository, Google, Maven Central, Alibaba Cloud public repository, and Huawei repository. Verify the application identifier, signature, and [native library packaging configuration](https://github.com/tuya/tuya-ui-bizbundle-android-demo/blob/master/app/build.gradle).
- **Initialization and login**: Complete `BizBundleInitializer.init(...)` and the `SoLoader` initialization required by miniapps on the `Application` main thread. After login succeeds, call `BizBundleInitializer.onLogin()`. Initialization that has already been completed does not need to be performed again.
- **Miniapp navigation**: Ensure that the current application can use the parental verification miniapp. If the application has customized route interception, allow the agreement details and miniapp navigation to pass through. The page does not need to open the miniapp itself or register for verification notifications.

The following example uses SmartLife App SDK `7.11.0` and Kotlin `2.1.0`. Merge the dependencies into the `build.gradle` of the integrating module, and keep the JVM target versions of Java and Kotlin consistent. For projects that already use the BizBundle, confirm that the panel API and implementation have not been overwritten by an earlier version.

```groovy
dependencies {
    implementation "com.thingclips.smart:thingsmart:7.11.0"
    implementation platform("com.thingclips.smart:thingsmart-BizBundlesBom:7.11.26")

    // Miniapp container, along with recommended foundational capabilities and business request modules
    implementation "com.thingclips.smart:thingsmart-bizbundle-miniapp"
    implementation "com.thingclips.smart:thingsmart-bizbundle-basekit"
    implementation "com.thingclips.smart:thingsmart-bizbundle-bizkit"

    // Both the API and implementation for privacy-related processes must be included
    implementation "com.thingclips.smart:thingsmart-panel-commons-api:7.9.1"
    implementation "com.thingclips.smart:thingsmart-panel-commons:7.9.4"
}
```

If packaging reports a duplicate `META-INF/INDEX.LIST`, add `resources.excludes += 'META-INF/INDEX.LIST'` in the application module's `android { packagingOptions { ... } }`.


<a id="invokeapi"></a>

## Call on the device page

Merge the example into your existing `FragmentActivity` or `AppCompatActivity`. After obtaining a device accessible to the current account, call `onDeviceReady(device)` on the main thread and place the panel business entry in `continuePanel()`. The example is written for one activity displaying one device. Close the page when the user declines or the panel cannot be started.

```kotlin
import androidx.annotation.MainThread
import androidx.fragment.app.FragmentActivity
import androidx.lifecycle.lifecycleScope
import androidx.lifecycle.withResumed
import com.thingclips.smart.api.service.MicroServiceManager
import com.thingclips.smart.panel.common.api.DevicePrivacyResult
import com.thingclips.smart.panel.common.api.PanelCommonService
import com.thingclips.smart.sdk.bean.DeviceBean
import kotlinx.coroutines.launch

class DevicePanelActivity : FragmentActivity() {
    private var privacyStarted = false

    @MainThread
    fun onDeviceReady(device: DeviceBean) {
        if (privacyStarted) return
        privacyStarted = true
        whenPageReady {
            val pid = device.getProductId()
            val devId = device.getDevId()
            val service = MicroServiceManager.getInstance()
                .findServiceByInterface<PanelCommonService>(PanelCommonService::class.java.name)
            if (pid.isNullOrBlank() || devId.isNullOrBlank() || service == null) {
                finish()
                return@whenPageReady
            }

            service.showDeviceAIAndChildPrivacyIfNeeded(this, pid, devId) { result ->
                whenPageReady {
                    when (result) {
                        DevicePrivacyResult.CONTINUE -> continuePanel()
                        DevicePrivacyResult.DECLINED -> finish()
                    }
                }
            }
        }
    }

    // Device data or callbacks may arrive while in the background. Wait until the page is resumed before interacting with the UI.
    private fun whenPageReady(action: () -> Unit) {
        lifecycleScope.launch {
            lifecycle.withResumed {
                if (!isFinishing && !isDestroyed && !supportFragmentManager.isStateSaved) {
                    action()
                }
            }
        }
    }

    private fun continuePanel() {
        // Integrate existing panel logic here
    }
}
```


If the device page is hosted by a Fragment, pass `requireActivity()`, and before handling the result, confirm that the current page and device still match. When the user declines, navigate back according to your business navigation instead of closing a shared activity. If the same activity has an unfinished request, new calls are ignored.


<a id="process"></a>

## Handle the callback

Each call invokes the callback at most once on the main thread. The component is responsible for dismissing the prompt. The integrator is responsible for exiting the page, guiding the panel, and restricting operations during the waiting period and after the user declines.

- **`CONTINUE`**: Continue the panel flow. In some exceptional cases, this result might also be received, so it must not be used to conclude that all agreements have been signed or parental verification has passed.
- **`DECLINED`**: The user closed the agreement pop-up, canceled the native verification prompt, or pressed the Back button on any of the above prompts. Exit the current page or restrict related operations as required by your business.

**The disappearance of the pop-up or returning from the miniapp cannot replace the callback.** After tapping **Continue** on the agreement, you still need to wait for the signing result. If the user exits the miniapp directly, the verification prompt might remain. Do not re-initiate the request in `onResume()` or determine success on your own. If a network or signing error occurs, there might be no callback. In this case, retain an exit entry to avoid waiting indefinitely. After the activity is destroyed, old requests no longer receive callbacks.