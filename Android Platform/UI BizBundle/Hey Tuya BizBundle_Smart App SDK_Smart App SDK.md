# Hey Tuya BizBundle

# Hey Tuya BizBundle
The Hey Tuya BizBundle provides an AI chat page with prefilled input, automatic question submission, and product context through a product ID (PID). You can customize assistant images, welcome text, input placeholders, the Plus subscription entry, and the AIBar display style on device panels.

:::info
**The Hey Tuya BizBundle has no separate integration fee. AI chat is billed in credits based on actual usage.** Brands and developers can choose a payment model that suits their business:

- **Brand/developer pays:** Purchase Hey Tuya credit packs as needed on the [Tuya Value-Added Services platform](https://www.tuya.com/vas/commodity/POINTS_PLAN_ON_DEMAND) to top up the account. Credits consumed by end users' AI chat requests are deducted from the account balance based on actual usage.
- **End user pays:** Users purchase subscriptions in the app. Tuya and the brand or developer share subscription revenue at the agreed ratio.

The BizBundle is currently in limited testing. To participate, contact your Tuya business or operations representative.
:::

## Add dependencies

In an Android project that already integrates **SmartLife App SDK** and the UI BizBundle framework, add these dependencies to the module that uses AI capabilities:

```groovy
dependencies {
    api enforcedPlatform(
        "com.thingclips.smart:thingsmart-BizBundlesBom:${biz_bom_version}"
    )
    api "com.thingclips.smart:thingsmart-bizbundle-ai_assistant"
    api "com.thingclips.smart:thingsmart:${sdk_version}"
}
```

## Service API

`AIAssistantEnableService` provides configuration and page navigation. Import the relevant types from these packages:

```kotlin
import com.thingclips.smart.ai.assistant.api.AIAssistantEnableService
import com.thingclips.smart.ai.assistant.data.AIRecomConfig
import com.thingclips.smart.ai.assistant.data.AIRecomPageOptions
import com.thingclips.smart.ai.assistant.data.AIRecomAIBarConfig
import com.thingclips.smart.ai.assistant.data.AIBarShowStyle
```

Use these two methods:

```kotlin
fun setAIRecomConfig(config: AIRecomConfig?)

fun goToAIRecomPage(options: AIRecomPageOptions)
```

| Method | Parameter | Nullable | Description |
| --- | --- | --- | --- |
| `setAIRecomConfig` | `config: AIRecomConfig?` | Yes | Sets custom configuration. Pass `null` to clear it and restore the BizBundle and platform defaults. |
| `goToAIRecomPage` | `options: AIRecomPageOptions` | No | Opens the full chat page. For a generic page, pass a new options object with no fields set. |

Get the service through `MicroServiceManager`.

**Java**

```java
import com.thingclips.smart.ai.assistant.api.AIAssistantEnableService;
import com.thingclips.smart.api.service.MicroServiceManager;

AIAssistantEnableService service = MicroServiceManager.getInstance()
        .findServiceByInterface(AIAssistantEnableService.class.getName());
if (service == null) {
    // Check the BizBundle dependencies, version compatibility, and whether initialization is complete.
    return;
}
```

**Kotlin**

```kotlin
import com.thingclips.smart.ai.assistant.api.AIAssistantEnableService
import com.thingclips.smart.api.service.MicroServiceManager

val service = MicroServiceManager.getInstance()
    .findServiceByInterface<AIAssistantEnableService>(
        AIAssistantEnableService::class.java.name
    ) ?: return
```

> The following examples reuse the retrieved `service`.

## Usage notes

- Plus is a paid in-app subscription. Users can subscribe through the subscription entry when it is enabled and the current service supports subscriptions.
- The BizBundle uses fixed, built-in theme colors. Custom theme colors are not supported.
- Call configuration and navigation methods on the main thread.
- For the default appearance and behavior, no configuration call is needed. Apply custom configuration before first displaying the AI chat page or AIBar.
- The configuration method copies the supplied model. Later changes to that model do not update the configuration automatically. Pass the complete custom configuration on each subsequent call. Views already displayed do not refresh automatically.

## Open the AI chat page

Use this API from the home page, custom buttons, or device-related entry points. It is not limited to panels. Omit the PID when no product context is needed.

**Java**

```java
import com.thingclips.smart.ai.assistant.data.AIRecomPageOptions;

service.goToAIRecomPage(new AIRecomPageOptions());
```

**Kotlin**

```kotlin
service.goToAIRecomPage(AIRecomPageOptions())
```

### Add content and product context

An `AIRecomPageOptions` object is required, but all its fields are optional.

| Field | Type (Kotlin/Java) | Initial value | Description |
| --- | --- | --- | --- |
| `content` | `String?` / `String` | `null` | Text to prefill in the input field. `null`, an empty string, or a whitespace-only string leaves the field unfilled. |
| `send` | `Boolean` / `boolean` | `false` | Indicates whether to send automatically. Automatic sending occurs only when this is `true` and `content` contains non-whitespace characters. |
| `pid` | `String?` / `String` | `null` | Product PID, not a device ID or MiniApp ID. `null`, an empty string, or a whitespace-only string opens the generic page. |

**Java**

```java
AIRecomPageOptions options = new AIRecomPageOptions();
options.setContent("How can I use this device?");
options.setSend(true);
options.setPid("your_product_pid"); // Omit if no product context is needed.
service.goToAIRecomPage(options);
```

**Kotlin**

```kotlin
val options = AIRecomPageOptions().apply {
    content = "How can I use this device?"
    send = true
    pid = "your_product_pid" // Omit if no product context is needed.
}
service.goToAIRecomPage(options)
```

Keep `send` set to `false` to prefill the question and let the user send it manually.

Passing a PID opens the AI chat page with product context; it does not open a device panel first. To open a specific device's panel first, select the device and open its panel through the Device Control UI BizBundle. **A PID alone cannot identify a specific device.**

## Customize images and text

Set images, text, and the Plus subscription entry through `AIRecomConfig`, then call `setAIRecomConfig` to apply it. Pass `null` to clear custom configuration.

### Configuration fields

All fields are optional. The table distinguishes **initial model values** from **BizBundle behavior when no custom value is set**.

| Field | Type (Kotlin/Java) | Initial value | Behavior and defaults |
| --- | --- | --- | --- |
| `isPlusOpen` | `Boolean?` / `Boolean` | `null` | The Plus subscription entry is allowed by default. `false` disables it; `true` allows it. Actual visibility still depends on service conditions. |
| `aibar` | `AIRecomAIBarConfig?` / `AIRecomAIBarConfig` | `null` | AIBar is enabled by default, appended at the bottom, with no PID exceptions. See the AIBar configuration below. |
| `inputPlaceholder` | `String` | `""` | String resource name for the default input placeholder. If unset or the resource is not found, retains the original default text. |
| `welcomeContent` | `String` | `""` | String resource name for the full welcome message. If unset or the resource is not found, retains the original welcome message behavior. |
| `logo` | `String` | `""` | Assistant logo resource name shared by panels and other entry points, across languages and light/dark modes. Defaults to the built-in image. |
| `chatTitleLogoLight` | `String` | `""` | Logo resource name for the top of the chat page in light mode. Independent of other entry points and shared across languages. |
| `chatTitleLogoDark` | `String` | `""` | Logo resource name for the top of the chat page in dark mode. Independent of other entry points and shared across languages. |
| `chatTitleLogo` | `String` | `""` | Generic chat title logo resource name, used when the current theme's field is empty. If both are empty, uses the built-in logo. |
| `plusBadgeLight` | `String` | `""` | Plus badge resource name for the top of the chat page in light mode. Defaults to the built-in light-mode image. |
| `plusBadgeDark` | `String` | `""` | Plus badge resource name for the top of the chat page in dark mode. Defaults to the built-in dark-mode image. |
| `plusStarBadge` | `String` | `""` | Resource name for the Plus membership star badge on the settings page, shared by light and dark modes. Defaults to the built-in membership badge. |

Java setters include `setPlusOpen(...)`, `setAibar(...)`, `setLogo(...)`, and `setWelcomeContent(...)`. For example, set `isPlusOpen` with `config.setPlusOpen(true)`, not `setIsPlusOpen(true)`.

### Image resources

Use the name of an app `drawable` resource, such as `my_ai_logo`. Omit the extension, directory, and `R.drawable.` or `@drawable/` prefix. Do not pass a URL, file path, resource ID, or `Bitmap`.

Place the images in an appropriate resource directory, for example:

```text
app/src/main/res/drawable-xxhdpi/my_ai_logo.png
app/src/main/res/drawable-xxhdpi/my_ai_title_light.png
app/src/main/res/drawable-xxhdpi/my_ai_title_dark.png
app/src/main/res/drawable-xxhdpi/my_ai_plus_light.png
app/src/main/res/drawable-xxhdpi/my_ai_plus_dark.png
app/src/main/res/drawable-xxhdpi/my_ai_plus_star.png
```

- Prepare images for the design dimensions and screen density. Use suitable assets for the assistant logo, chat title logo, and Plus badges.
- Empty names or missing resources fall back to built-in images, subject to the chat title logo rules below. Theme-specific fields never use the opposite theme's field as a fallback.
- In BizBundle mode, the built-in chat title logo uses the English version. Custom chat title images do not have separate Chinese and English settings.
- Image configuration only replaces assets. It does not change the Plus or AIBar visibility switches.

The chat title logo follows these rules:

- If the current theme's logo field names an existing resource, that image is used.
- If the field is empty, `chatTitleLogo` is used. If that is also empty or its resource is missing, the built-in logo is used.
- If the field is nonempty but its resource is missing, the built-in logo is used directly.

### Text and localization

Set `welcomeContent` and `inputPlaceholder` to `string` resource names, not literal text. For example, `setWelcomeContent("Hello world")` does not display that text as the welcome message.

Provide default text in `app/src/main/res/values/strings.xml`:

```xml
<resources>
    <string name="my_ai_welcome">Hello, how can I help you?</string>
    <string name="my_ai_input_placeholder">Ask me anything</string>
</resources>
```

To support additional languages, define the same string resource names in language-specific directories. For example, use `app/src/main/res/values-zh-rCN/strings.xml` for Simplified Chinese:

```xml
<resources>
    <string name="my_ai_welcome">你好，有什么可以帮你？</string>
    <string name="my_ai_input_placeholder">请输入你的问题</string>
</resources>
```

Pass the same resource name in the configuration. The app resolves the text for its current language. Empty or missing resource names retain the original default text; unresolved names are never displayed as text.

- `welcomeContent` sets the full welcome message. The current Android implementation prioritizes valid custom text in the introductory guidance, home page greeting area, and floating window welcome message. It does not set the assistant name or modify data returned by the server.
- `inputPlaceholder` sets the default placeholder for normal input. A placeholder specific to the current topic or agent takes priority.

### Apply configuration

These examples use image and string resources already in the app. The names are examples only.

**Java**

```java
import com.thingclips.smart.ai.assistant.data.AIRecomConfig;

AIRecomConfig config = new AIRecomConfig();
config.setPlusOpen(true);
config.setLogo("my_ai_logo");
config.setChatTitleLogoLight("my_ai_title_light");
config.setChatTitleLogoDark("my_ai_title_dark");
config.setPlusBadgeLight("my_ai_plus_light");
config.setPlusBadgeDark("my_ai_plus_dark");
config.setPlusStarBadge("my_ai_plus_star");
config.setWelcomeContent("my_ai_welcome");
config.setInputPlaceholder("my_ai_input_placeholder");
service.setAIRecomConfig(config);
```

**Kotlin**

```kotlin
val config = AIRecomConfig().apply {
    isPlusOpen = true
    logo = "my_ai_logo"
    chatTitleLogoLight = "my_ai_title_light"
    chatTitleLogoDark = "my_ai_title_dark"
    plusBadgeLight = "my_ai_plus_light"
    plusBadgeDark = "my_ai_plus_dark"
    plusStarBadge = "my_ai_plus_star"
    welcomeContent = "my_ai_welcome"
    inputPlaceholder = "my_ai_input_placeholder"
}
service.setAIRecomConfig(config)
```

To restore defaults:

```java
service.setAIRecomConfig(null);
```

`isPlusOpen` controls the Plus subscription entry within the AI BizBundle, not the Plus badge in the host app's home navigation bar. You decide whether to provide an AI entry point on your app's home page.

## Configure device panel AIBar

AIBar configuration applies to device panels that support this capability. It does not automatically create an AIBar on your custom pages. The switch permits display, but the panel must still meet its own scenario and availability requirements.

### AIBar configuration fields

Set `AIRecomConfig.aibar` to an `AIRecomAIBarConfig` object. All fields are optional.

| Field | Type (Kotlin/Java) | Initial value | Description |
| --- | --- | --- | --- |
| `isSupportAIBar` | `Boolean` / `boolean` | `true` | Base AIBar switch. Its value is inverted for PIDs in the exception list. In Java, use `setSupportAIBar(...)`. |
| `type` | `AIBarShowStyle?` / `AIBarShowStyle` | `null`, treated as `APPEND` when used | `APPEND` appends AIBar at the bottom; `FLOAT` provides a floating entry. |
| `pidBlacklist` | `List<String>` / `List<String>` | Empty list | Product PID exception list. Each item must be a nonempty PID. Do not pass `null`. |

When `aibar = null`, the BizBundle uses its default AIBar configuration. When an `AIRecomAIBarConfig` object is supplied, the entire object is used. Unset fields use the initial values listed above.

### PID exception rules

Despite its name, `pidBlacklist` lists PIDs for which the **base switch is inverted**:

| `isSupportAIBar` | PID in the list | PID not in the list |
| --- | --- | --- |
| `true` | Disabled | Enabled |
| `false` | Enabled | Disabled |

If the list is empty, all products use `isSupportAIBar`. A current PID that is `null`, empty, or whitespace-only never matches the list and uses the base switch.

The following examples enable AIBar at the bottom and disable it only for the specified product. They reuse the earlier `config` to retain its image and text settings.

**Java**

```java
import com.thingclips.smart.ai.assistant.data.AIRecomAIBarConfig;
import com.thingclips.smart.ai.assistant.data.AIBarShowStyle;
import java.util.Collections;

AIRecomAIBarConfig aibar = new AIRecomAIBarConfig();
aibar.setSupportAIBar(true);
aibar.setType(AIBarShowStyle.APPEND);
aibar.setPidBlacklist(Collections.singletonList("product_pid_to_disable"));
config.setAibar(aibar);
service.setAIRecomConfig(config);
```

**Kotlin**

```kotlin
config.aibar = AIRecomAIBarConfig().apply {
    isSupportAIBar = true
    type = AIBarShowStyle.APPEND
    pidBlacklist = listOf("product_pid_to_disable")
}
service.setAIRecomConfig(config)
```

- **Use a floating entry:** Set `type` to `AIBarShowStyle.FLOAT`.
- **Allow only specified products:** Set `isSupportAIBar` to `false` and add the allowed PIDs to `pidBlacklist`.
- **Disable AIBar for all products:** Set `isSupportAIBar` to `false` and `pidBlacklist` to an empty list.

After each change, call `setAIRecomConfig(config)` again and reopen the device panel to see the result.