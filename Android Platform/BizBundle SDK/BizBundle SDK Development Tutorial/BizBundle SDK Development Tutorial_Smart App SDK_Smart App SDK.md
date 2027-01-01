# BizBundle SDK Development Tutorial

# BizBundle SDK Development Tutorial
This topic provides a step-by-step guide on integrating with the BizBundle SDK. With just a few lines of code, you can create a simple app that enables interaction between home members, homes, and devices.

## Prerequisites

Before you begin, get the environment ready.
- Android Studio 4.1 or later.
- Android API level 23 or later.
- An available **Smart Life App SDK** project. Obtain the following information from the Tuya Developer Platform. For more information, see [Preparation](https://developer.tuya.com/en/docs/app-development/preparation?id=Ka69nt983bhh5).
   - Get the package name of the Smart Life App SDK, as well as the `AppKey` and `AppSecret`.
   - Download the built Android package and extract the `security-algorithm-1.0.0-beta.aar` file.


## Create a project

This section describes how to create a project and add the necessary permissions.

1. (Optional) Create a new project. See [Create a Project](https://developer.android.com/studio/projects/create-project).

   1. Open **Android Studio** and choose **New Project**.
   2. Choose **Phone and Tablet** > **Empty Views Activity** and click **Next**.
   3. Specify the name and the save location, select **Kotlin** as the language, and click **Finish** to create an **Android** project.

   :::info
   After the project is created, Android Studio will automatically initiate Gradle synchronization. Wait a moment for the synchronization to finish before moving on to the next step.
   :::

2. Add the permissions to access networks and devices. Open `/app/manifests/AndroidManifest.xml` and add the following permissions after `<application/>`:

   ```xml
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE"/>
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
   ```

   :::info
   To pair and activate the device, additional permissions are required, such as location and Bluetooth. See the device pairing tutorial and add any necessary permissions.
   :::

3. Configure the obfuscation rule. Open `/app/proguard-rules.pro` and add the following code for obfuscation. If you already have this configuration, skip this step.

   ```c++
   #fastJson
   -keep class com.alibaba.fastjson.**{*;}
   -dontwarn com.alibaba.fastjson.**
   #mqtt
   -keep class com.thingclips.smart.mqttclient.mqttv3.** { *; }
   -dontwarn com.thingclips.smart.mqttclient.mqttv3.**
   #OkHttp3
   -keep class okhttp3.** { *; }
   -keep interface okhttp3.** { *; }
   -dontwarn okhttp3.**
   -keep class okio.** { *; }
   -dontwarn okio.**
   -keep class com.thingclips.**{*;}
   -dontwarn com.thingclips.**
   # Matter SDK
   -keep class chip.** { *; }
   -dontwarn chip.**
   ```

## Integrate the SDK

1. Open the `build.gradle` file in the root directory of your project and add the Maven Central dependencies. If you already have this configuration, skip this step.

   ```gradle
   buildscript {
    repositories {
        maven { url 'https://maven-other.tuya.com/repository/maven-releases/' }
        maven { url "https://maven-other.tuya.com/repository/maven-commercial-releases/" }

        google()
        mavenCentral()
        mavenLocal()
        maven { url 'https://maven.aliyun.com/repository/public' }
        maven { url 'https://central.maven.org/maven2/' }
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:7.4.2'
        classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:1.8.10"
    }
   }

   allprojects {
    repositories {
        maven { url 'https://maven-other.tuya.com/repository/maven-releases/' }
        maven { url "https://maven-other.tuya.com/repository/maven-commercial-releases/" }
        google()
        mavenCentral()
        mavenLocal()
        maven { url 'https://maven.aliyun.com/repository/public' }
        maven { url 'https://central.maven.org/maven2/' }
        maven { url "https://jitpack.io" }

    }
    configurations.all {
        exclude group:"com.thingclips.smart",module:"thingplugin-annotation"
        exclude group:"com.thingclips.android.module",module:"thingmodule-annotation"
        exclude group: "com.thingclips.smart" ,module: 'thingsmart-modularCampAnno'
        resolutionStrategy.cacheChangingModulesFor 0, 'seconds'
    }
   }
   ```

   If you are using the new version of the Android Gradle plugin DSL, refer to the following configuration:

   ```gradle
   //setting.gradle configuration
    pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
        mavenLocal()

        maven { url 'https://maven-other.tuya.com/repository/maven-releases/' }
        maven { url "https://maven-other.tuya.com/repository/maven-commercial-releases/" }
        maven { url 'https://maven.aliyun.com/repository/public' }
        maven { url 'https://central.maven.org/maven2/' }
    }
    }
   dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
        mavenLocal()
        maven { url 'https://maven-other.tuya.com/repository/maven-releases/' }
        maven { url "https://maven-other.tuya.com/repository/maven-commercial-releases/" }

        maven { url 'https://maven.aliyun.com/repository/public' }
        maven { url 'https://central.maven.org/maven2/' }
        maven { url "https://jitpack.io" }
    }
   }
    //build.gradle
   plugins {
    id 'com.android.application' version '7.4.2' apply false
    id 'com.android.library' version '7.4.2' apply false
    id 'org.jetbrains.kotlin.android' version '1.8.0' apply false
   }
   subprojects {
    configurations.all {
        exclude group:"com.thingclips.smart",module:"thingplugin-annotation"
        exclude group:"com.thingclips.android.module",module:"thingmodule-annotation"
        exclude group: "com.thingclips.smart" ,module: 'thingsmart-modularCampAnno'
        resolutionStrategy.cacheChangingModulesFor 0, 'seconds'
    }
   }
    ext {
    kotlin_version = '1.8.0'
    sdk_version = '5.8.0'
    expansion_version='5.8.2'
   }
   ```

2. To run or debug your project, open the `/app/build.gradle` file and add the `signingConfigs` in `android`.

   When running or debugging your project from the IDE, Android Studio automatically signs your app with a **debug certificate** generated by the Android SDK tools. The first time you run or debug your project in Android Studio, the IDE automatically creates the debug keystore and certificate in `$HOME/.android/debug.keystore`, and sets the keystore and key passwords.

   **Run a signing report**

   To get [signing information](https://developer.android.com/studio/publish/app-signing#signing_report) for your app, run the Gradle `signingReport` task in Android Studio.
   1. Choose **View** > **Tool Windows** > **Gradle** to open the Gradle tool window.
   2. Choose **YourApp** > **Tasks** > **android** > **signingReport** to run the report.

   You can also execute the task using the command line.

   1. Navigate to the root directory of your Android project using the `cd` command.
   2. In the root directory, run `./gradlew signingReport`.
   3. On Windows, use `gradlew.bat` to run `gradlew.bat signingReport`.

   **View signing information**

   After running the `signingReport` task, you can view the signing information for a variant. The figure below displays the signing information for the debug variant.

    <img src="https://images.tuyacn.com/content-platform/hestia/1704968020c624133b936.png" width="">

   :::important
   - Because the debug certificate is insecure by design, most app stores (including the Google Play Store) do not accept apps signed with a debug certificate for publishing. See [Sign Your Debug Build](https://developer.android.com/studio/publish/app-signing#debug-mode) and get the release certificate for app publishing.

   - After you obtain the **SHA-256 hash value**, log in to the Tuya Developer Platform. Choose **App** > **App SDK** > **SDK Development** and click the target project. Click the **Get Key** tab and set the **SHA-256**. Failure to do so will result in your app displaying an **Illegal Client** prompt.
      :::

   ```gradle
   android {
   ...
    signingConfigs {
        debug {
            storeFile file("./debug.keystore") //You can specify the directory of the debug certificate for debugging purposes.
            storePassword "android"
            keyAlias "AndroidDebugKey"
            keyPassword "android"
            v1SigningEnabled true
            v2SigningEnabled true
        }
    }
   ...
   }
   ```

3. Open `/app/build.gradle`. In `android`, add the `defaultConfig` configuration with `applicationId`, `appKey`, `appSecret`, and `ndk`.

   ```gradle
    android {
   ...
    defaultConfig {
        applicationId "com.thing.appbizsdk.sample" //Use the package name of your App SDK. For example, "com.thing.appbizsdk.sample"
        ...
        // In the local.properties file in the project root directory, set the appKey and appSecret.
        //appKey=your_app_key
        //appSecret=your_app_secret
        Properties properties = new Properties()
        properties.load(project.rootProject.file('local.properties').newDataInputStream())
        manifestPlaceholders = [
                TUYA_SMART_APPKEY           : "${properties.getProperty("appKey")}",
                TUYA_SMART_SECRET           : "${properties.getProperty("appSecret")}",
                PACKAGE_NAME                : applicationId
        ]
        ndk {
            abiFilters "armeabi-v7a", "arm64-v8a"
        }
    }
    ...
   }
   ```

4. Open `/app/build.gradle`. In `android`, add the `packagingOptions` configuration.

   ```gradle
   android {
    ...
    packagingOptions {
        pickFirst 'lib/*/libc++_shared.so' // This .so file exists in multiple .aar files. Select the first one.
        pickFirst 'lib/*/liblog.so'
        pickFirst 'lib/*/libopenh264.so'
    }
    ...
   }
   ```

5. Open `/app/build.gradle`. In `dependencies`, add the dependencies for the **BizBundle SDK** and **Smart Life App SDK**. You can find the latest version of the SDK from the release notes and replace `sdk_version` and `expansion_version` with specific version numbers.

   ```gradle
   ...
   dependencies {
   // Be sure to add the security-algorithm-1.0.0-beta.aar in the security resource package to app/libs 
    implementation fileTree(dir: "libs", include: ["*.jar","*.aar"])
   ...
    implementation "com.thingclips.smart:thingsmart:${sdk_version}"
    implementation "com.thingclips.smart:thingsmart-expansion-sdk:${expansion_version}"
   //If you already have the implementations below, skip them.
    implementation 'com.alibaba:fastjson:1.1.67.android'
    implementation 'com.squareup.okhttp3:okhttp-urlconnection:3.14.9'
   ...
   }
   ```

6. Initialize the SDK. Initialize the SDK in the main thread of the Application. Make sure that all processes are initialized. 
   
   Example:

   ```kotlin
   class TuyaSmartApp:Application() {
    override fun onCreate() {
        super.onCreate()
        ThingHomeSdk.setDebugMode(BuildConfig.DEBUG)
        ThingHomeSdk.init(this)
        ThingOptimusSdk.init(this)
    }
   }
   ```

## Implementation process

See the following for the specific implementation process.

- [User Registration and Login](https://developer.tuya.com/en/docs/app-development/extension-sdk-tutorial-login?id=Kd8k2u121t0e5)

- [Home Management](https://developer.tuya.com/en/docs/app-development/extension-sdk-tutorial-family?id=Kd8k3f7cbsk83)

- [Device Pairing](https://developer.tuya.com/en/docs/app-development/extension-sdk-tutorial-deviceconfig?id=Kd8k3w5na6q73)

- [Scene Creation](https://developer.tuya.com/en/docs/app-development/extension-sdk-tutorial-scene-create?id=Kd8k48qhwzsq0)

## Reference

### Example project

An example project called [BizSdkSample](https://github.com/tuya/tuya-home-android-sdk-sample-kotlin/tree/main/bizsdk_sample) is available on GitHub for your reference.

### Documentation

The developer documentation provides API references and examples.

- [Home Management BizBundle SDK](https://developer.tuya.com/en/docs/app-development/extension-family?id=Kcy2e6k4hcmxc)

- [Device Pairing BizBundle SDK](https://developer.tuya.com/en/docs/app-development/extension-activator?id=Kcy2e8oeopwdp)

- [Device Management BizBundle SDK](https://developer.tuya.com/en/docs/app-development/extension-device-info?id=Kcy2eamalg65b)

- [Group Management BizBundle SDK](https://developer.tuya.com/en/docs/app-development/extension-group?id=Kcy2ec0w0er05)