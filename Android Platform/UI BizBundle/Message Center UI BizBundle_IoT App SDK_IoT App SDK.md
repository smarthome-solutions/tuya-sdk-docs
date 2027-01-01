# Message Center UI BizBundle

# Message Center UI BizBundle
**Message Center UI BizBundle** provides the service logic of the message center that is supported by Tuya. The message center keeps the history of push notifications that are classified into alerts, home messages, and notifications. Alerts include device alerts and smart scene history.

On the message center settings page, users can enable or disable one or more push notifications. DND periods can be added for device alerts.

## Integrate with the UI BizBundle

### Create a project

Integrate Smart Life App SDK for Android into your project with Android Studio and [add the framework of the UI BizBundle to your project](https://developer.tuya.com/en/docs/app-development/integration?id=Ka8qhzk13vkfq).

### Configure `build.gradle` of module

   <pre>
   <code class="language-java">
   dependencies {
       api enforcedPlatform("com.thingclips.smart:thingsmart-BizBundlesBom:${<a href="https://developer.tuya.com/en/docs/app-development/integration?id=Ka8qhzk13vkfq#title-6-Dependency%20sources">biz_bom_version</a>}")
       api 'com.thingclips.smart:thingsmart-bizbundle-message'
       api "com.thingclips.smart:thingsmart:${<a href="https://developer.tuya.com/en/docs/app-development/integration?id=Ka8qhzk13vkfq#title-6-Dependency%20sources">sdk_version</a>}}"
   }
   </code>
   </pre>

### Navigate to an unresponsive URL

Follow the instructions in [Integrate with Framework](https://developer.tuya.com/en/docs/app-development/integration?id=Ka8qhzk13vkfq#initialize) to get the unimplemented route and navigate to the target page.

## Open message center

:::important
- Before the call of any API method, make sure that the user has logged in to the app.
- If the user status is changed, you must check the availability of the Message Center UI BizBundle to reload the message center page.
:::

```java
UrlRouter.execute(new UrlBuilder(MainActivity.this, "messageCenter"));
```