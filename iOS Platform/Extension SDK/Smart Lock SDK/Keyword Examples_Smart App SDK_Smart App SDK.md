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
         <td rowspan="3" width="200"><video src="https://images.tuyacn.com/content-platform/hestia/1718260472d8b99828266.mp4" width="200" style="max-width: 100%" controls></video></td>
        <td>ThingSmartWiFiLockDevice</td>
        <td> 
            - (void)startPreviewWithDefinition
                    :success:failure; 
        </td>
        <td>Start live streaming.</td>
    </tr>
    <tr>
        <td>ThingSmartWiFiLockDevice</td>
        <td> - (void)stopPreview; </td>
        <td>Stop live streaming.</td>
    </tr>
    <tr>
        <td> ThingSmartWiFiLockDevice </td>
        <td> 
            - (void)startTalk; 
            <br> 
            - (void)stopTalk;
        </td>
        <td>Turn on/off two-way talk.</td>
    </tr>
</table>


:::important
Destroy the allocated resource if a feature is not used. This helps to avoid possible errors. Get the `ThingSmartWi-FiLockDevice` object and call `stopPreview`, `stopTalk`, or `dealloc` to release the resource.
:::

## Example

### Live streaming request

```ObjC
// Initialize
self.lockDevice = [[ThingSmartWi-FiLockDevice alloc] initWithDeviceId:self.device.deviceModel.devId];
//Set delegate
self.lockDevice.delegate = self;

[self.lockDevice startPreviewWithDefinition:0x2
     //TODO
  } failure:^(NSError *error) {
    //TODO
}];

[self.lockDevice stopPreview];
```

### Two-way talk request

```ObjC
///Event Handler
- (void)buttonClick_StartTalk:(id)sender {
    BOOL isTalking = [self.lockDevice isTalking];
    BOOL isSupportedTalk = [self.lockDevice isSupportedTalk];

    if(!isTalking && isSupportedTalk){
        [self.lockDevice startTalk];
    }
}

- (void)dealloc {
   [self.lockDevice stopTalk];
}
```