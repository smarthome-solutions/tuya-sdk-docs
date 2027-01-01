# AI Audio UI BizBundle

# AI Audio UI BizBundle
The AI Audio UI BizBundle upgrades standard audio devices such as Bluetooth earphones, glasses, and speakers into AI-enabled products. After the upgrade, devices support AI-powered recording and translation. With professional recording algorithms and advanced language models, the bundle supports real-time accurate transcription and translation for more than 100 languages worldwide.

- Before you integrate this BizBundle, complete [Fast Integration](https://developer.tuya.com/en/docs/app-development/integrated?id=Ka69nt96cw0uj).
- Demo address of the AI Audio BizBundle: [tuya-aivoice-android-sdk-sample](https://github.com/tuya/tuya-aivoice-android-sdk-sample).

## Features

The AI Audio BizBundle provides **AI notes** and **AI translation** capabilities. You can configure the entry for the **AI Notes** or **AI Translate** miniapps on pages, or access the features from the device details page.

The main features are as follows. You can choose to display these features via miniapp entry or the device details page based on your product requirements:
- AI Notes: Recording, real-time transcription, simultaneous interpretation, AI transcription and summary, and sharing.
- AI Translate: Simultaneous interpretation, face to face translation, and text translation.

<div align="center">
<img src="https://images.tuyacn.com/content-platform/hestia/17769287626441d1bf522.png" alt="Features" width="500" />
</div>

### AI Notes

- Recording: Professional recording algorithms and advanced language models provide real-time accurate transcription and translation in more than 100 languages.

<div align="center">
<img src="https://images.tuyacn.com/content-platform/hestia/17769288659447187c708.png" alt="AI Notes-recording" width="500" />
</div>

- Transcription: Automatically identify languages for accurate transcription. Support speaker diarization and translation.

<div align="center">
<img src="https://images.tuyacn.com/content-platform/hestia/1775615906cb9a2e094ea.jpg" alt="AI Notes-transcription" width="500" />
</div>

- Summary: Generate structured outputs such as meeting minutes, interview highlights, class notes, and to-do lists with one tap. It organizes cluttered information and supports various scenarios.

<div align="center">
<img src="https://images.tuyacn.com/content-platform/hestia/17769289443c47562a0cf.png" alt="AI Notes-summary" width="500" />
</div>

- Share and export: Save and share content efficiently.

<div align="center">
<img src="https://images.tuyacn.com/content-platform/hestia/177692915715de5efc3c4.png" alt="AI Notes-share" width="500" />
</div>

### AI Translate

- Simultaneous interpretation: Real-time simultaneous interpretation for more than 100 languages.

<div align="center">
<img src="https://images.tuyacn.com/content-platform/hestia/177561604810be97e896e.jpg" alt="AI Translate-simultaneous interpretation" width="500" />
</div>

- Face to face translation: Enable face to face multilingual communication.

<div align="center">
<img src="https://images.tuyacn.com/content-platform/hestia/17756160737c4e271d21a.jpg" alt="Face to face translation" width="500" />
</div>

## Integrate with the UI BizBundle

### Create a project

Integrate Smart Life App SDK for Android into your project with Android Studio and add the framework of the UI BizBundle to your project. For more information, see [Integrate with Framework](https://developer.tuya.com/en/docs/app-development/integration?id=Ka8qhzk13vkfq).

### Configure build.gradle of module

Add the following dependency to the file `build.gradle` of the module:

<pre>
<code class="language-java">
dependencies {
    api enforcedPlatform("com.thingclips.smart:thingsmart-BizBundlesBom:${<a href="https://developer.tuya.com/en/docs/app-development/integration?id=Ka8qhzk13vkfq#title-6-Dependency%20sources">biz_bom_version</a>}")

    api "com.thingclips.smart:thingsmart-bizbundle-wearkit"
    api "com.thingclips.smart:thingsmart-bizbundle-device_activator"
    api "com.thingclips.smart:thingsmart-bizbundle-qrcode_mlkit"
    api ("com.thingclips.smart:thingsmart-bizbundle-basekit"){
        exclude group:"com.thingclips.smart",module:"thingplugin-annotation"
    }
    api "com.thingclips.smart:thingsmart-bizbundle-devicekit"
    api "com.thingclips.smart:thingsmart-bizbundle-bizkit"
    api "com.thingclips.smart:thingsmart-bizbundle-homekit"

    api "com.thingclips.smart:thingsmart-bizbundle-panelmore"
    api "com.thingclips.smart:thingsmart-bizbundle-family"
    api "com.thingclips.smart:thingsmart-bizbundle-miniapp"
    api "com.thingclips.smart:thingsmart-bizbundle-share"

    api "com.thingclips.smart:thingsmart:${<a href="https://developer.tuya.com/en/docs/app-development/integration?id=Ka8qhzk13vkfq#title-6-Dependency%20sources">sdk_version</a>}}"
    api "com.thingclips.smart:thingsmart-ipcsdk:${ipc_sdk_version}"
}
</code>
</pre>

To open a miniapp by `miniapp ID`, call:

```ruby
AI Notes (miniapp ID: tyylldwlb8411tg8u2)
AI Translate (miniapp ID: ty0u9m1s5ea1k71m2h)
```

To navigate to a specific page in a miniapp (custom route), use these routes:

```ruby
AI Notes
Home: thingSmart://miniApp?url=godzilla%3A%2F%2Ftyylldwlb8411tg8u2%2Fpages%2Fhome%2Findex
Recording: thingSmart://miniApp?url=godzilla%3A%2F%2Ftyylldwlb8411tg8u2%2Fpages%2Fhome%2Findex%3FmodeKey%3DliveRecording
Simultaneous interpretation: thingSmart://miniApp?url=godzilla%3A%2F%2Ftyylldwlb8411tg8u2%2Fpages%2Fhome%2Findex%3FmodeKey%3DsimultaneousInterpretation
Real-time transcription: thingSmart://miniApp?url=godzilla%3A%2F%2Ftyylldwlb8411tg8u2%2Fpages%2Fhome%2Findex%3FmodeKey%3DrealTimeRecording

AI Translate
Home: thingSmart://miniApp?url=godzilla%3A%2F%2Fty0u9m1s5ea1k71m2h%2Fpages%2Fhome%2Findex
Simultaneous interpretation: thingSmart://miniApp?url=godzilla%3A%2F%2Fty0u9m1s5ea1k71m2h%2Fpages%2Fsimultaneous%2Findex
Face to face interpretation: thingSmart://miniApp?url=godzilla%3A%2F%2Fty0u9m1s5ea1k71m2h%2Fpages%2FFaceToFace%2Findex
```

### Add permission declaration

The AI Audio UI BizBundle requires microphone access. You must add the microphone usage description to your app.

Add the following permission in `AndroidManifest.xml` of your app project:

```
<uses-permission android:name="android.permission.RECORD_AUDIO"/>
```