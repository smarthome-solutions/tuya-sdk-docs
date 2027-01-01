# Key Examples

# Key Examples

The Smart Lock SDK provides live streaming and two-way talk features for Wi-Fi locks.

## Live streaming and two-way talk

<table>
    <tr>
        <th>Demo</th>
        <th>Class</th>
        <th>Method</th>
        <th>Description</th>
    </tr>
    <tr>
         <td rowspan="3" width="200"><video src="https://images.tuyacn.com/content-platform/hestia/171825102596818f245ac.mov" width="200" style="max-width: 100%" controls></video></td>
        <td>IIPCManager</td>
        <td>void startPreview(int definition, IResultCallback callback);</td>
        <td>Start live streaming.</td>
    </tr>
    <tr>
        <td>IIPCManager</td>
        <td>void stopPreview(IResultCallback callback); </td>
        <td>Stop live streaming.</td>
    </tr>
    <tr>
        <td> IIPCManager </td>
        <td>void startTalk(IResultCallback callback);  <br>void stopTalk(IResultCallback callback);</td>
        <td>Turn on/off two-way talk.</td>
    </tr>
</table>

:::important
When a feature is not in use, call the corresponding `onDestroy` method to prevent program errors.
:::

## Example

### Live streaming request

```Kotlin
val iThingLockManager = ThingOptimusSdk.getManager(IThingLockManager::class.java)
val iVideoLockManager = iThingLockManager.newVideoLockManagerInstance(mDevId)
//Start previewing
iVideoLockManager.ipcManager.startPreview(2, object : IResultCallback {
 override fun onSuccess() {
  showToast("startPreview success")
}

override fun onError(code: String?, error: String?) {
  showToast("startPreview error")
}
})

//Stop previewing
iVideoLockManager.ipcManager.stopPreview(object : IResultCallback {
override fun onSuccess() {
      showToast("stopPreview success")
}

override fun onError(code: String?, error: String?) {
      showToast("stopPreview error")
}
})

```

### Two-way talk request

```Kotlin
//Start talk
if(ipcManager.isSupportTalk && !ipcManager.isTalkBacking){
   ipcManager.startTalk(object : IResultCallback {
   override fun onSuccess() {
     showToast("startTalk success")
   }

   override fun onError(code: String?, error: String?) {
     showToast("startTalk error")
   }
   })
}
//Stop talk
iVideoLockManager.ipcManager.stopTalk(object : IResultCallback {
    override fun onSuccess() {
  showToast("stopTalk success")
}

    override fun onError(code: String?, error: String?) {
  showToast("stopTalk error")
}
})
```