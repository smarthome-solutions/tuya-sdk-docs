# Device Control UI BizBundle

# Device Control UI BizBundle
Device Control UI BizBundle is a panel control solution that applies to Tuya-enabled device panels. This solution frees you from coding and maintenance and enables updates on the fly. Based on Smart Life App SDK, the Device Control UI BizBundle provides end-to-end capabilities to load and display panels and implement device control. You can integrate with the UI BizBundle to serve your business without additional development. 

Tuya provides two technical solutions, namely **RN Panel** and **MiniApp Panel**. How to integrate  the RN panel is described below. If you want to use the miniapp panel solution, see [MiniApp SDK](https://developer.tuya.com/en/docs/app-development/mini-app-sdk-android?id=Kcwzk7si40tb4).

## Preparation

- Integrate **Smart Life App SDK for Android** into your project with Android Studio and add the framework of the UI BizBundle to your project. For more information, see [Integrate with Framework](https://developer.tuya.com/en/docs/app-development/integration?id=Ka8qhzk13vkfq).

- In addition, you can download the [demo of the UI BizBundle](https://github.com/tuya/tuya-ui-bizbundle-android-demo) on GitHub, modify the `Panel` module in the demo to debug the Device Control UI BizBundle, and refer to the settings of the `app` module.

## Configure integration

### **Required configuration**

<pre>
<code class="language-java">
dependencies {
    api enforcedPlatform("com.thingclips.smart:thingsmart-BizBundlesBom:${<a href="https://developer.tuya.com/en/docs/app-development/integration?id=Ka8qhzk13vkfq#title-6-Dependency%20sources">biz_bom_version</a>}")
    // Device Control UI BizBundle: required
    implementation 'com.thingclips.smart:thingsmart-bizbundle-panel'
    // Basic extension capabilities: required
    implementation "com.thingclips.smart:thingsmart-bizbundle-basekit"
    // Business extension capabilities: required
    implementation "com.thingclips.smart:thingsmart-bizbundle-bizkit"
    // Device control capabilities: required
    implementation "com.thingclips.smart:thingsmart-bizbundle-devicekit"
    api "com.thingclips.smart:thingsmart:${<a href="https://developer.tuya.com/en/docs/app-development/integration?id=Ka8qhzk13vkfq#title-6-Dependency%20sources">sdk_version</a>}}"
}
</code>
</pre>

### **Optional configuration**

- **Multimedia extension capabilities**

    ```groovy
     implementation "com.thingclips.smart:thingsmart-bizbundle-mediakit"
    ```

- <ph id="homeService"> **Home service dependencies**</ph>

    Each home is the largest unit to manage smart scenes. Home services include management of homes, members, and rooms. It provides the basis to manage paired devices. Users can assign devices to rooms for homes. Home members can be granted different permissions on preferred operations.

    ```groovy
     implementation "com.thingclips.smart:thingsmart-bizbundle-family"
    ```

- **Dependency of IPC panel**

    This dependency contains all dependencies that are required to load an IPC panel. If you do not require IPC panels, we recommend that you do not add this dependency. Otherwise, the unnecessary dependency might increase the size of the Android package (APK) and raise the possible risk of resource conflicts.

    ```groovy
     implementation 'com.thingclips.smart:thingsmart-bizbundle-camera_panel'
    ```

- **Dependency of robot vacuum panel**

    This dependency package contains all relevant dependencies required to load the robot vacuum panel. If you have a vacuum device, be sure to import this dependency.

    ``` groovy
    implementation "com.thingclips.smart:thingsmart-bizbundle-p2pkit"
    ```

- **Dependencies of map capabilities**

    The Device Control UI BizBundle includes APIs respecting map capabilities. Underlying third-party libraries are integrated to implement these capabilities.

    - **Map extension capabilities**

        ```groovy
        implementation "com.thingclips.smart:thingsmart-bizbundle-mapkit"
        ```

    - **Dependencies of AutoNavi**

        If your business is deployed inside mainland China, you must depend on AutoNavi to implement map extension capabilities. Therefore, if your app is developed based on the Device Control UI BizBundle and will be launched on app stores inside mainland China, use the dependencies of AutoNavi.

        ``` groovy
        implementation 'com.thingclips.smart:thingsmart-react-native-amap:5.5.0'
        implementation 'com.amap.api:search:7.9.0'
        implementation 'com.amap.api:3dmap:8.1.0'
        ```

    - **Dependencies of Google Maps**

        If your business is deployed outside mainland China, you must depend on Google Maps to implement map extension capabilities. Therefore, if your app will be launched on app stores outside mainland China, use dependencies of Google Maps.

        ```groovy
        implementation 'com.thingclips.smart:thingsmart-react-native-googlemap:4.8.2'
        implementation 'com.google.android.gms:play-services-maps:18.0.0'
        ```

- **Dependencies of RN panel debugging**
  
  When you need to debug the RN panel, you can depend on the following components. It is recommended that you remove these dependencies from the release package.

  ``` groovy
    implementation "com.thingclips.android.debugtool:thing_panel_tool:1.0.0"
  ```

### Configure environment

**React Native environment configuration**：The UI BizBundle includes the open source [React Native](https://github.com/facebook/react-native) framework (v0.59.10).

- If your Android project does not integrate with React Native, follow the procedure in this topic to integrate with the UI BizBundle.
- If your Android project has integrated with React Native, perform the following steps to check whether the UI BizBundle can be integrated:
    - If React Native has been integrated and its version is later than v0.59.10, the UI BizBundle cannot be integrated due to version incompatibility.
    - If React Native has been integrated and its version is later than v0.51 and equal to or earlier than v0.59.10, the Tuya panels cannot be accessed as expected due to the repeated uses of the React Native library. Use either of the following methods to troubleshoot the problem:
        1. Remove React Native from your Android project and use React Native v0.59.10 that the UI BizBundle depends on.
        2. Rename React Native that is integrated with your Android project to avoid the repeated React Native library.

If both methods failed, the UI BizBundle cannot be integrated.


## Description

:::info
This section only describes certain API methods for navigating to a device panel. For more information, see the class `AbsPanelCallerService`.
:::

### Open a device panel

- **Navigate to a device panel, without any toast displayed on the app**

    **API description**

    Implements navigation to a device panel. If the specified device does not exist, no `toast` appears, and users are navigated to the previous page.

    ```java
        goPanel(Activity activity, DeviceBean deviceBean);
    ```

    **Parameters**

    | Parameter | Description |
    | ---- | ---- |
    | activity | The `context` of the current page. |
    | deviceBean | Device information |

    **Example**

    ```java
      AbsPanelCallerService service = MicroContext.getServiceManager().findServiceByInterface(AbsPanelCallerService.class.getName());
      service.goPanel(PanelActivity.this, deviceBean);
    ```

- **Navigate to a device panel, with a toast displayed on the app**

    **API description**

    Implements navigation to a device panel. If the specified device does not exist, a `toast` appears.

    ```java
    goPanelWithCheckAndTip(Activity activity, String devId)
    ```

    **Parameters**

    | Parameter | Description |
    | ---- | ---- |
    | activity | The `context` of the current page. |
    | devId | The device ID that can be obtained from the Smart Life App SDK. |

   **Example**
    ```java
      AbsPanelCallerService service = MicroContext.getServiceManager().findServiceByInterface(AbsPanelCallerService.class.getName());
      service.goPanelWithCheckAndTip(PanelActivity.this,devId);
    ```

### Open a group panel

- **Navigate to a group panel, without any toast displayed on the app**

    **API description**

    Implements navigation to a device group. By default, stabilization is enabled and the stabilization threshold is 1.5s. If the specified device group does not exist, no `toast` appears.

    ```java
        goPanel(Activity activity, GroupBean groupBean, boolean isAdmin);
    ```

   **Parameters**

    | Parameter | Description |
    | ---- | ---- |
    | activity | The `context` of the current page. |
    | groupBean | The information about the group. |
    | isAdmin | Specifies whether the user is an administrator.<ul><li>If the user is not an administrator, when the group does not contain any device, only a `toast` appears.</li><li>If the user is an administrator, the user will be guided to group management.</li></ul> |

    **Example**

    ```java
      AbsPanelCallerService service = MicroContext.getServiceManager().findServiceByInterface(AbsPanelCallerService.class.getName());
      service.goPanel(PanelActivity.this, groupBean, false);
    ```

- **Navigate to a panel, with a toast displayed on the app**

    **API description**

    Implements navigation to a device panel. If the specified device does not exist, a `toast` appears.

    ```java
      goPanelWithCheckAndTip(Activity activity, long groupId, boolean isAdmin);
    ```

   **Parameters**

    | Parameter | Description |
    | ---- | ---- |
    | activity | The `context` of the current page. |
    | groupId | The `groupId` of the device. The value can be obtained from the Smart Life App SDK. |
    | isAdmin | Specifies whether the user is an administrator.<ul><li>If the user is not an administrator, when the group does not contain any device, only a `toast` appears.</li><li>If the user is an administrator, the user will be guided to group management.</li></ul> |

   **Example**

    ```java
    AbsPanelCallerService service = MicroContext.getServiceManager().findServiceByInterface(AbsPanelCallerService.class.getName());
    service.goPanelWithCheckAndTip(PanelActivity.this, groupId,true);
    ```

### Close a device control page

```java
ThingSmartSdk.getEventBus().post(new PageCloseEventModel());
```

### Clear cache

During the process of loading a panel, the panel file is stored in the current `app` storage directory. When the panel is opened next time, this file will be loaded from the cache. If the content of the panel file package is modified, you must clear the cache first, and then reload the new panel file package. This allows the content changes to take effect.

:::important
In this API method, all respective panel files will be deleted, and these files will be reloaded to load the panel.
:::

**Example**

```java
ClearCacheService service = MicroContext.getServiceManager().findServiceByInterface(ClearCacheService.class.getName())
if (service != null) {
    service.clearCache(PanelActivity.this);
}
```

### Set the panel debugging feature

After you have added the optional dependencies for panel debugging, open the following page to set the connection IP address for panel debugging.

**Example**

``` java
startActivity(new Intent(this, ThingRCTPanelDebugActivity.class));
```

### Control touch tone on the panel

:::important 
The UI BizBundle must be v6.2.0 or later.
:::

Operations on device panels can trigger touch tones. You can use the following APIs to enable or disable the touch tones.

#### Add a dependency

<pre>
<code class="language-java">
dependencies {
    api enforcedPlatform("com.thingclips.smart:thingsmart-BizBundlesBom:${<a href="https://developer.tuya.com/cn/docs/app-development/integration?id=Ka8qhzk13vkfq#title-6-%E4%BE%9D%E8%B5%96%E6%BA%90">biz_bom_version</a>}")
    implementation "com.thingclips.smart:thingsmart-bizbundle-setting"
}
</code>
</pre>

#### Sample code

```java
//enable the touch tones.
ThingSmartBizBundleSetting.setPanelClickVoiceStatus(true);

//disable the touch tones.
ThingSmartBizBundleSetting.setPanelClickVoiceStatus(false);

//query the touch tones status.
ThingSmartBizBundleSetting.getPanelClickVoiceStatus();
```


## Example on GitHub

You can get [tuya-ui-bizbundle-android-demo](https://github.com/tuya/tuya-ui-bizbundle-android-demo) on GitHub.

## FAQs

### Why does the system return the error message **The current version is unavailable. Please update the app on the app store** during the process of opening a device panel?

Check whether `com.thingclips.smart.paneloutside.RNVersionPipeline` is configured in the `module_app.json` file of your project.

- If it is not configured, add the `pipeline` configuration in `PIPE_LINE_APPLICATION_SYNC`.
- If it is configured, check whether the configuration is added to the correct location.

    ```java
    "PIPE_LINE_APPLICATION_SYNC": [
        ...
        "com.thingclips.smart.paneloutside.RNVersionPipeline"
    ]
    ```

### Why was a GIF image not animated in a device panel?

The following latest versions of dependencies can be added to the project:

```groovy
  implementation 'com.facebook.fresco:animated-drawable:2.6.0'
  implementation 'com.facebook.fresco:animated-webp:2.6.0'
  implementation 'com.facebook.fresco:animated-gif'
```

### Why were certain features of the Device Control UI BizBundle unavailable in the release package?

Check whether the [obfuscation](#proguard-rules.pro) is configured correctly.

### A device panel could not be opened and used. How can I deal with this problem?

After the Device Control UI BizBundle is integrated, the [home services](#homeService) must be implemented. Otherwise, the device panel cannot be opened as expected.

```java
  AbsBizBundleFamilyService familyService = MicroServiceManager.getInstance().findServiceByInterface(AbsBizBundleFamilyService.class.getName());
  familyService.shiftCurrentFamily(homeBean.getHomeId(), homeBean.getName());
```

### SoLoader is not initialized when opening the panel.

:::important
 If you encounter this problem, after adding the initialization code, you need to delete the old app, repackage it and install it again.
:::

In the project's Application, initialize `SoLoader` as follows:

```java
public class TuyaSmartApp extends Application {
        @Override
        public void onCreate() {
            super.onCreate();
            SoLoader.init(this, false);
        }
}
```