# Voice Skills Account Linking UI BizBundle

# Voice Skills Account Linking UI BizBundle
**Voice Skills Account Linking UI BizBundle** provides the custom skills of Amazon Alexa and Google Assistant. This allows users to quickly bind voice skills to your app and accelerates the process for you to get WWA certification.

## Preparation

:::important
1. The UI BizBundle relies on Smart Life App SDK. Before the following procedure, you must first finish the steps in [Preparation](https://developer.tuya.com/en/docs/app-development/preparation?id=Ka69nt983bhh5), [Fast Integration with Smart Life App SDK for Android](https://developer.tuya.com/en/docs/app-development/integrated?id=Ka69nt96cw0uj), and [Integrate with Framework](https://developer.tuya.com/en/docs/app-development/integration?id=Ka8qhzk13vkfq).

2. To enable quick binding of voice skills, contact Tuya's staff who deal with value-added services to subscribe to [Amazon Alexa Skill Account Linking](https://www.tuya.com/vas/commodity/ALEXA_SKC) and [Google Assistant Action Account Linking](https://www.tuya.com/vas/commodity/GOOGLE_SKC).
:::

### Integrate with the UI BizBundle

Add the following dependency to the file `build.gradle` of `module`:

   <pre>
   <code class="language-java">
   dependencies {
       api enforcedPlatform("com.thingclips.smart:thingsmart-BizBundlesBom:${<a href="https://developer.tuya.com/en/docs/app-development/integration?id=Ka8qhzk13vkfq#title-6-Dependency%20sources">biz_bom_version</a>}")
    implementation 'com.thingclips.smart:thingsmart-bizbundle-amazon_google_bind'
    api "com.thingclips.smart:thingsmart:${<a href="https://developer.tuya.com/en/docs/app-development/integration?id=Ka8qhzk13vkfq#title-6-Dependency%20sources">sdk_version</a>}}"
   }
   </code>
   </pre>
:::info
The Voice Skills Account Linking UI BizBundle uses the content of the H5 mall. Therefore, the UI BizBundle must depend on the **Mall UI BizBundle of the same version**. For more information about how to configure `build.gradle` to implement the app mall with H5 pages, see [Mall UI BizBundle](https://developer.tuya.com/en/docs/app-development/h5mall?id=Ka8qhzkgfr4uh). In this case, you only need to add the dependencies and do not need to subscribe to the mall value-added service.
:::

### Configure `app_scheme`

1. Customize `app_scheme` in the root directory `local.properties` to identify your app. This value is the **App Schema** field value specified by you to create the app based on the SDK on the Tuya Developer Platform.

	```java
	app_scheme=testdemo
	```

2. Set the following parameters required by `AndroidManifest.xml` in `build.gradle` of `module`:

	```java
	defaultConfig {
		...
			Properties properties = new Properties()
			properties.load(project.rootProject.file('local.properties').newDataInputStream())
		manifestPlaceholders = [
					   INTERNAL_HOST: "${properties.getProperty("app_scheme")}".concat('.app.tuya.com'),
	                ALEXA_AUTH_INTERNAL_HOST: "${properties.getProperty("app_scheme")}".concat('.applink.smart321.com'),
	                ALEXA_AUTH_INTERNAL_HOST_NEW: "${properties.getProperty("app_scheme")}".toLowerCase(Locale.ENGLISH).concat('.applink.smart321.com'),
                    ALEXA_AUTH_INTERNAL_HOST_NEWER: "${properties.getProperty("app_scheme")}".toLowerCase(Locale.ENGLISH).concat('.applink.smart321.com'),
		]
	}
	```

### Configure Amazon Alexa

Add the following configurations to the resource file `res`:

```java
// true means that navigation from the Amazon Alexa authorization page to your app is supported. false means that navigation from the Amazon Alexa authorization page to your app is not supported.
<bool name="is_show_alexa_oem_account"></bool>
// true means that Amazon Alexa is allowed to pull up the app authorization page. false means that Amazon Alexa is not allowed to pull up the app authorization page.
<bool name="is_alexa_to_thingpp_support">Whether Amazon Alexa is allowed to pull up the app authorization page</bool>
```

### Configure Google Assistant

Add the following configurations to the resource file `res`:

```java
<string name="google_flip_client_id">Replaced with Client-ID provided by Tuya</string>
```
:::important
You must provide the following information to Tuya's staff who deal with value-added services. Accordingly, Tuya will provide you with the Google Action Client-ID:
- App package for Android.
- SHA256 hash value.
- Custom setting of `app_scheme`. This value is the **App Schema** field value specified by you to create the app based on the SDK on the Tuya Developer Platform.
:::


## Bind Amazon Alexa skills

**API description**

```java
fun alexaBind(mActivity: Activity, homeId: String, callback: IThingResultCallback<Boolean>)
```

**Parameters**

| Parameter | Type | Description |
| ---- | ---- | ---- |
| homeId | String | The home ID. |
| callback | IThingResultCallback | The callback. |

**Example**

```java
ThingSocialLoginBindManager.Companion.getInstance().alexaBind(mActivity, homeId, new IThingResultCallback<Boolean>() {
	@Override
	public void onSuccess(Boolean result) {}

	@Override
	public void onError(String errorCode, String errorMessage) {}
});
```

## Bind Google Assistant skills

**API description**

```java
fun googleBind(mActivity: Activity, homeId: String, callback: IThingResultCallback<Boolean>)
```

**Parameters**

| Parameter | Type | Description |
| ---- | ---- | ---- |
| homeId | String | The home ID. |
| callback | IThingResultCallback | The callback. |

**Example**

```java
ThingSocialLoginBindManager.Companion.getInstance().googleBind(mActivity, homeId, new IThingResultCallback<Boolean>() {
	@Override
	public void onSuccess(Boolean result) {}

	@Override
	public void onError(String errorCode, String errorMessage) {}
});
```

## Unbind voice skills

To unbind the voice skills of Amazon Alexa and Google Assistant, you only need to get a list of skills and process the events of tapping the list.

### Get the list of bound skills

**API description**

```java
fun getAuthorityPlatforms(cb: ResultCallback<ArrayList<AuthorityBean?>>?)
```

**Data model of `AuthorityBean`**

| Field | Type | Description |
| ---- | ---- | ---- |
| time | Number | The time when a voice skill was bound. |
| icon | String | The URL address of the icon. |
| clientType | String | The platform type. |
| status | Int | <ul><li> `1`: bound</li><li> `0`: unbound</li></ul> |
| platformName | String | The name of the platform. Example:<ul><li> `Alexa`</li><li> `Google`</li></ul> |

**Example**

```java
SocialAuthManagerClient.INSTANCE.getInstance(MicroContext.getApplication())
			.getAuthorityPlatforms(new ResultCallback<ArrayList<AuthorityBean>>() {
				@Override
				public void onSuccess(ArrayList<AuthorityBean> authorityBeans) {
					//get bound list success
				}

				@Override
				public void onFailure(@Nullable String s, @Nullable String s1) {
					//get bound list onFailure
				}
			});
```

### Unbind skills

**API description**

```java
//request code
private static final int REQUEST_REFRESH_MANAGER_AUTHORIZATION = 151;

// AuthorityBean to AuthPlatFormsBean
private void gotoDeAuthorize(Context context, AuthPlatFormsBean authPlatFormsBean) {
        UrlBuilder mBuilder = UrlRouter.makeBuilder(context, "SocialAuthManagerAppAction");
        Bundle newBundle = new Bundle();
        newBundle.putString("action", "gotoDeAuthorize");
        newBundle.putParcelable("authority_bean", authPlatFormsBean);
        mBuilder.setRequestCode(REQUEST_REFRESH_MANAGER_AUTHORIZATION);
        mBuilder.putExtras(newBundle);
        UrlRouter.execute(mBuilder);
    }
```

**Parameters**

| Parameter | Type | Description |
| ---- | ---- | ---- |
| context | Context | Context |
| authPlatFormsBean | AuthPlatFormsBean | Data model of `AuthPlatFormsBean` |

### Update bound skill list

Updates the list of voice skills that have been bound with your app.

**API description**

```java
   @Override
    protected void onActivityResult(int requestCode, int resultCode, @Nullable Intent data){
        super.onActivityResult(requestCode, resultCode, data);
        switch (requestCode) {
            case REQUEST_REFRESH_MANAGER_AUTHORIZATION:
                if (RESULT_OK == resultCode) {
                  // Call the getAuthorityPlatforms method to refresh the list of skills.
                   
                }
                break;
            default:
                break;
        }
    }
```

:::info
- We recommend that you use the Release version to debug the skill binding feature.

- Smart Life App SDK will provide you with Google Action Client-ID after you provide Tuya with the following information:
    - App package for Android.
    - SHA256 hash value.
    - Custom setting of `app_scheme`. This value is the **App Schema** field value specified by you to create the app based on the SDK on the Tuya Developer Platform.
:::