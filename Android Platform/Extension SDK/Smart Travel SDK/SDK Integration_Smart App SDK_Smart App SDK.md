# SDK Integration

# SDK Integration
## Preparation

An account is registered on the [Tuya Developer Platform](https://platform.tuya.com/), and a **smart travel product** such as an **anti-lost tracker**, a **vehicle locator**, or a **smart electric vehicle** is created. A key is obtained to activate the Travel SDK. For more information, see [Fast Integration with Smart Life App SDK for Android](https://developer.tuya.com/en/docs/app-development/integrated?id=Ka69nt96cw0uj).

## Fast integration

1. Add the following configuration to `repositories` of the file `build.gradle`:

	```groovy
	maven {	url "https://maven-other.tuya.com/repository/maven-releases/	}
   maven { url "https://maven-other.tuya.com/repository/maven-commercial-releases/" }
	```

2. Add `dependencies` downloaded in the preparation steps to the file `build.gradle`.

	```groovy
	dependencies{
	    implementation 'com.thingclips.smart:thingsmart:6.0.0'
	    implementation 'com.thingclips.smart:thingsmart-outdoor-sdk:6.0.0'
	}
	```

## Run the demo app

You can get the Travel SDK sample on GitHub. For more information, see [Travel SDK Sample](https://github.com/tuya/tuya-outdoor-android-sdk-sample-java).

:::important
The values of `AppKey`, `AppSecret`, and **security image** obtained in the [Preparation](#preparation) section must be configured correctly in the sample.
:::