# Mall UI BizBundle

# Mall UI BizBundle
## Description

**Mall UI BizBundle** provides the iOS container that hosts Tuya's value-added service App Mall. You can leverage the powerful mall capabilities to monetize the user traffic through your in-app store.

For more information, see [App Mall](https://mall.tuya.com/).

## Integrate with the UI BizBundle

### Create a project

Integrate Smart Life App SDK for Android into your project with Android Studio and [add the framework of the UI BizBundle to your project](https://developer.tuya.com/en/docs/app-development/integration?id=Ka8qhzk13vkfq).

### Configure the `build.gradle` file

   <pre>
   <code class="language-java">
   dependencies {
       api enforcedPlatform("com.thingclips.smart:thingsmart-BizBundlesBom:${<a href="https://developer.tuya.com/en/docs/app-development/integration?id=Ka8qhzk13vkfq#title-6-Dependency%20sources">biz_bom_version</a>}")
       api 'com.thingclips.smart:thingsmart-bizbundle-mall'
       api "com.thingclips.smart:thingsmart:${<a href="https://developer.tuya.com/en/docs/app-development/integration?id=Ka8qhzk13vkfq#title-6-Dependency%20sources">sdk_version</a>}}"
   }
   </code>
   </pre>

## Implement features

### Precautions

1. Before using any method, be sure to confirm that the user is logged in.
2. Before obtaining any mall page, you need to first confirm whether the service area registered by the current user is open for the mall.
3. When the login user changes, be sure to re-judge the mall availability status and re-acquire the mall page.

### Query mall information

Query information related to mall business. An asynchronous callback is implemented.

**API description**

```java
requestMallEntrance(@Nullable IRequestMallEntranceCallback callback);
```

**Example**

```java
ThingMallService service = MicroContext.getServiceManager().findServiceByInterface(ThingMallService.class.getName());
        service.requestMallEntrance(new IRequestMallEntranceCallback() {
            @Override
            public void onSuccess(boolean success) {
                // It only means that the interface call is successful
            }

            @Override
            public void onError(String code, String error) {

            }
        });
```

### Query URL of mall homepage

The mall information query interface must be called first and the interface returns successfully. Then the homepage URL of the mall where the user is located can be obtained. This is a synchronous interface.

**API description**

```java
getMallHomeUrl()
```

**Example**

```java
ThingMallService service = MicroContext.getServiceManager().findServiceByInterface(ThingMallService.class.getName());
String mallUrl = service.getMallHomeUrl();
```

### Query URL of mall order

Returns the URL of a mall order in the user's location. This is a synchronous interface.

**API description**

```java
getMallUserCenterUrl()
```

**Example**

```java
ThingMallService service = MicroContext.getServiceManager().findServiceByInterface(ThingMallService.class.getName());
String mallUrl = service.getMallUserCenterUrl();
```

### Open a mall page

Displays a mall page by means of activities or fragments.

**Example**

`Activity`

```java
Intent intent = new Intent(context, WebViewActivity.class);
intent.putExtra("Uri", url);
context.startActivity(intent);
```

`Fragment`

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