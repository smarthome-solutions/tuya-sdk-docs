# PiP Feature

# PiP Feature
The picture-in-picture (PiP) feature is supported on Android 6.0 and later.

:::important
- To use PiP, you need to update the SDK and UI BizBundle to version 5.17.0 or later.
- If you have already implemented the system PiP feature, do not use the PiP feature from the UI BizBundle to prevent any issues.
:::

### Function configuration

Configure the PiP feature entry on the Tuya Developer Platform. The steps are as follows:

1. Log in to the Tuya Developer Platform, and click **Product** > **Development** to enter the [Product Development](https://platform.tuya.com/pmg/list) page. Find your product and click **Develop** in the **Operation** column.

2. Click **Device Interaction** > **Panel Control**, select your panel, and click **Edit Panel**.

    <img alt="Edit Panel" src="https://images.tuyacn.com/content-platform/hestia/1728474210bb892bd3dc4.png" width="550">

3. Click **Configure Functions**, enable **FloatingWindow**, and click **Save**.

    <img alt="FloatingWindow" src="https://images.tuyacn.com/content-platform/hestia/1728474230037600e83a9.png" width="550">

### Permission configuration

Add the floating window permission to `AndroidManifest.xml`.

```xml
<uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" android:required="false"/>
```