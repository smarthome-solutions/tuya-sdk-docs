# Audio/Video Metrics

# Audio/Video Metrics
`thingsmart-analysis-sdk` supports the ‌upload of key data metrics‌. After integration, the IPC SDK will ‌automatically collect and upload audio/video performance metrics‌.
- Alerts for the success rate of streaming: Monitor the success rate of streaming in real time. When it is lower than the threshold, **an alert is generated** to quickly respond to online failures.
- Success rate of streaming and first frame time: These two metrics are presented in data reports to quickly locate problems and optimize the metrics accordingly.


:::important
This feature is available in IPC SDK v6.2.0 and later.
:::

## Integration procedure

Add the following code block to the file `build.gradle`.

```groovy
dependencies {
    ...
    implementation 'com.thingclips.smart:thingsmart-analysis-sdk:6.7.0'
    ...
}
```