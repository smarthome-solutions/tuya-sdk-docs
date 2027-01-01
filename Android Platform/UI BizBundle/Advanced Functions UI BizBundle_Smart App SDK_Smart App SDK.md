# Advanced Functions UI BizBundle

# Advanced Functions UI BizBundle
## Overview

The Advanced Functions UI BizBundle provides a container for Android that hosts the **app's advanced functions** value-added services.

## Subscribe to the service

Service subscription currently requires no additional fees. Once you subscribe to the services, the Tuya personnel will be notified and process your request. You will receive a notification for contract signing. Please wait patiently.

The following services are available:

- **[SMS Notifications Service](https://www.tuya.com/vas/commodity/APP_VAS_SMS_NOTIFICATION)**: Enables SMS notifications when device linkage is triggered or alarms are activated.
- **[Phone Notifications Service](https://www.tuya.com/vas/commodity/APP_VAS_PHONE_NOTIFICATION)**: Enables voice call notifications when device linkage is triggered or alarms are activated.
- **[Energy Saving](https://www.tuya.com/vas/commodity/ENERGY_MANAGEMENT)**: Monitors the energy consumption of your home's smart devices and provides professional energy-saving recommendations.


## Integrate with the UI BizBundle

### Create a project

Integrate SmartLife App SDK for Android into your project with Android Studio, and add the UI BizBundle to your project. For more information, see [Integrate with Framework for Android](https://developer.tuya.com/en/docs/app-development/integration?id=Ka8qhzk13vkfq).

### Configure build.gradle

<pre>
<code class="language-java">
dependencies {
    api enforcedPlatform("com.thingclips.smart:thingsmart-BizBundlesBom:${<a href="https://developer.tuya.com/en/docs/app-development/integration?id=Ka8qhzk13vkfq#title-6-Dependency%20sources">biz_bom_version</a>}")
    implementation 'com.thingclips.smart:thingsmart-bizbundle-third_service'
    api "com.thingclips.smart:thingsmart:${<a href="https://developer.tuya.com/en/docs/app-development/integration?id=Ka8qhzk13vkfq#title-6-Dependency%20sources">sdk_version</a>}}"
}
</code>
</pre>

#### Considerations

Suppose the UI BizBundle you want to integrate involves in-app payment services and requires distribution through the Google Store. In that case, you must additionally integrate the service components related to Google Identity-Aware Proxy (IAP).

<pre>
<code class="language-java">
dependencies {
    api enforcedPlatform("com.thingclips.smart:thingsmart-BizBundlesBom:${<a href="https://developer.tuya.com/en/docs/app-development/integration?id=Ka8qhzk13vkfq#title-6-Dependency%20sources">biz_bom_version</a>}")
    implementation 'com.thingclips.smart:thingsmart-bizbundle-google_pay'
}
</code>
</pre>

Meanwhile, override the following resources by setting them to `true`:

- Google IAP support:

   ```
   <bool name="is_support_google_iap">true</bool>
   ```

- Alternative billing support (refer to [Alternative billing APIs](https://developer.android.com/google/play/billing/alternative)):

   ```
   <bool name="enableUserChoiceBillingg">true</bool>
   ```

## Miniapp solution

### Overview

The miniapp solution is supported starting from **SDK v6.11**, providing unified APIs to retrieve and launch various smart miniapps. It enables access to more value-added services and is recommended as the preferred approach.

**Supported services:**
- SMS Notifications Service
- Phone Notifications Service
- Energy Saving
- Additional value-added services…


### Fast integration

1. Create callback interfaces. First, implement the `IDataIntelligenceCallback` interface.

   ```kotlin
   private val intelligenceCallback = object : IDataIntelligenceCallback {
       override fun onSuccess(data: ArrayList<IntelligenceOpenBean>) {
           // Process successfully retrieved data
           data.forEach { bean ->
               println("Miniapp Name: ${bean.name}")
               println("Miniapp Description: ${bean.desc}")
               println("Icon URL: ${bean.picture}")
               println("Redirect Link: ${bean.link}")
           }
       }

       override fun onError(code: String, message: String) {
           // Handle error cases
           println("Error Code: $code, Error Message: $message")
       }
   }
   ```

2. Get the smart miniapp data. Call the manager method to fetch data.

   ```kotlin
   ThingSmartIntelligenceManager.getIntelligenceOpenData(intelligenceCallback)
   ```

3. Open the smart miniapp. For information on how to integrate the miniapp SDK, refer to the [Miniapp SDK Integration Guide](https://developer.tuya.com/en/docs/app-development/mini-app-sdk-integration?id=Kcwzmgsmy3zg4).

      ```kotlin
      UrlRouter.execute(context, link)
      ```

#### Data structure

`IntelligenceOpenBean`

| Field | Type | Description |
| --- | --- | --- |
| id | String | The unique identifier for a miniapp. |
| entranceMark | String | The value of `appId` for the miniapp. |
| name | String | The name of the miniapp. |
| desc | String | The description of the miniapp. |
| picture | String | The icon URL of the miniapp. |
| link | String | The redirect link of the miniapp. |

#### Example

```kotlin
class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) { {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        // Get smart miniapp data
        ThingSmartIntelligenceManager.getIntelligenceOpenData(
            object : IDataIntelligenceCallback {
                override fun onSuccess(data: ArrayList<IntelligenceOpenBean>) {
                    runOnUiThread {
                        // Update UI in the thread
                        updateUI(data)
                    }
                }

                override fun onError(code: String, message: String) {
                    runOnUiThread {
                        // Show an error message
                        Toast.makeText(
                            this@MainActivity,
                            "Failed to get data: $message",
                            Toast.LENGTH_SHORT
                        ).show()
                    }
                }
            }
        )
    }

    private fun updateUI(data: ArrayList<IntelligenceOpenBean>) {
        // Update UI logic
        data.forEach { bean ->
            // Process each miniapp data
            // Example: add to the list and show an icon
        }
    }

    /**
     * Open the specified miniapp
     */
    private fun openMiniApp(bean: IntelligenceOpenBean) {
        // Method 1: Open by AppID
        ThingMiniAppClient
            .coreClient()
            .openMiniAppByAppId(this, bean.entranceMark, null, null)

        // Method 2: Open by link
        // ThingMiniAppClient
        //     .coreClient()
        //     .openMiniAppByUrl(this, bean.link, null)
    }
}
```


## WebView solution

### Overview

The WebView solution currently only supports **phone notification** and **SMS notification** services. We recommend using the miniapp solution, which enables the extension of more smart services.

### Fast integration

1. Enumerate advanced function types.

   ```java
   public enum PersonalThirdServiceType {
       // SMS notification
       PUSH_SMS_SERVICE("personal_push_sms_service"),
       // Phone notification
       PUSH_CALL_SERVICE("personal_push_call_service");

       private final String type;

       PersonalThirdServiceType(String type) {
           this.type = type;
       }

       public String getType() {
           return type;
       }
   }
   ```

2. Query advanced functions. Query advanced functions based on types. An asynchronous callback is implemented.

   - **API description**

      ```java
      void requestPersonalThirdService(long homeId, PersonalThirdServiceType type, IPersonalThirdServiceCallback callback)
      ```

   - **Parameters**

      | Parameter | Description |
      | ---- | ---- |
      | HomeId | The ID of the currently selected home. |
      | PersonalThirdServiceType | The type of an advanced function. |
      | IPersonalThirdServiceCallback | The asynchronous callback of querying the advanced functions. |

   - **Example**
  
        ```java
        AbsPersonalThirdService thirdService = MicroContext.getServiceManager()
                .findServiceByInterface(AbsPersonalThirdService.class.getName());
        thirdService.requestPersonalThirdService(homeId, PersonalThirdServiceType.PUSH_SMS_SERVICE,
            new IPersonalThirdServiceCallback() {
                @Override
                public void onSuccess(ThirdIntegrationBean bean) {
                    String url = bean != null ? bean.getUrl() : null;
                    Log.i("third_service", "url = " + url);
                }

                @Override
                public void onError(String errorCode, String errorMessage) {

                }
            });
        ```

3. Open an advanced function page. Displays an advanced function page by means of activities or fragments. Example:

    - `Activity`

        ```java
        Intent intent = new Intent(context, WebViewActivity.class);
        intent.putExtra("Uri", url);
        context.startActivity(intent);
        ```

    - `Fragment`

        ```java
        WebViewFragment fragment = new WebViewFragment();
        Bundle args = new Bundle();
        args.putString("Uri", url);
        args.putBoolean("enableLeftArea", true);
        fragment.setArguments(args);
        getSupportFragmentManager().beginTransaction()
        .add(R.id.web_content, fragment, WebViewFragment.class.getSimpleName())
        .commit();
        ```