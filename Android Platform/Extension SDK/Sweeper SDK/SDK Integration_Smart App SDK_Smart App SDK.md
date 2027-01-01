# SDK Integration

# SDK Integration
## Preparation for integration

Tuya Smart Sweeper Android SDK relies on the Tuya SmartLife Android SDK, and develop on this basis. Before starting to develop with the SDK, you need to register a developer account, create a product, etc. on the [Tuya Developer Platform](https://platform.tuya.com/), and obtain a key to activate the SDK, see [Tuya SmartLife Android SDK Integration](https://developer.tuya.com/en/docs/app-development/android-app-sdk/integration/integrated?id=Ka69nt96cw0uj).

### Configure the root build.gradle

Add in repositories:

```groovy
maven {
  url "https://maven-other.tuya.com/repository/maven-releases/"
}
```

### Configure the build.gradle

Add the following codes to the build.gradle file.

```groovy
dependencies{
    implementation 'com.thingclips.smart:sweeper:7.11.0'
    //If integrating the UI business package, please include this reference.
    api "com.thingclips.smart:thingsmart-bizbundle-p2pkit"
}
```

### SDK initialization

```java
ThingHomeSdk.init(appliction); // Home sdk init
ThingOptimusSdk.init(appliction); //Sweeper SDK init
```

`IThingSweeperKitSdk`: provides the data capability entrance of the laser sweeper and the download function of voice packets.

Call method:

```java
IThingSweeperKitSdk iTuyaSweeperKitSdk = ThingOptimusSdk.getManager(IThingSweeperKitSdk.class);
```