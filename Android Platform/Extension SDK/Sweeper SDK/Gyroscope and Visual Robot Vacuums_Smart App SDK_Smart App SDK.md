# Gyroscope and Visual Robot Vacuums

# Gyroscope and Visual Robot Vacuums
Sweeper SDK provides API requests and real-time channels to enable data queries.

- Historical records and other data can be queried or deleted by API requests.
- The cleaning data transmitted from and to robot vacuums can be queried by the registration of listeners on real-time channels.

## Query the latest cleaning task

**API description**

Query the latest cleaning task.

```java
//Streaming service 1.0
void queryLatestCleanRecord(String devId, String start, int size, IThingResultCallback<RecordDetaiBean> callback);
//Streaming service 2.0
void queryLatestCleanRecordV2(String devId, String start, int size, IThingResultCallback<RecordDetaiBean> callback);
```

**Parameters**

| Parameter | Description |
| --- | ---- |
| devId | The device ID. |
| start | The start row. The value in the first request is empty. In the follow-up requests, the value of `startRow` in the last response is required. |
| size | The maximum number of entries to be returned in each call. The value is `500`. |

The following table lists the properties of `RecordDetaiBean`.

| Field | Type | Description |
| ---- | ---- | ---- |
| devId | String | The device ID. |
| startRow | String | The start row. |
| dataList | List&lt;String&gt; | The map data. |
| subRecordId | int | The ID of the cleaning task. |
| hasNext | boolean | Specifies whether to return the next page. |
| startTime | long | The start time of the period to be queried. |
| endTime | long | The end time of the period to be queried. |

**Example**

```java
//Streaming service 1.0
ThingOptimusSdk.getManager(IThingSweeperKitSdk.class).getGyroscopeAndVisualSweeperKit().queryLatestCleanRecord(devId, "", 500, new IThingResultCallback<RecordDetaiBean>() {
                    @Override
                    public void onSuccess(RecordDetaiBean result) {

                    }

                    @Override
                    public void onError(String errorCode, String errorMessage) {

                    }
                });
//Streaming service 2.0
ThingOptimusSdk.getManager(IThingSweeperKitSdk.class).getGyroscopeAndVisualSweeperKit().queryLatestCleanRecordV2(devId, "", 500, new IThingResultCallback<RecordDetaiBean>() {
                    @Override
                    public void onSuccess(RecordDetaiBean result) {

                    }

                    @Override
                    public void onError(String errorCode, String errorMessage) {

                    }
                });
```

## Query historical data of cleaning tasks

**API description**

Returns the historical data of cleaning tasks.

```java
void getHistoryCleanRecordList(String devId, int offset, int limit, long startTime, long endTime, IThingResultCallback<HistoryResultBean> callback);
```

**Parameters**

| Field | Type | Description |
| --- | --- | --- |
| devId | String | The device ID. |
| offset | int | The number of entries starting from which entries are returned. |
| limit | int | The maximum number of entries returned on each page. |
| startTime | long | The start time of the period to be queried. |
| endTime | long | The end time of the period to be queried. |

The following table lists the properties of `HistoryResultBean`.

| Field | Type | Description |
| --- | --- | --- |
| datas | List&lt;RecordListBean&gt; | The list of historical data. |
| totalCount | int | The total number of entries. |

The following table lists the properties of `RecordListBean`.

| Field | Type | Description |
| --- | --- | --- |
| recordId | String | The map ID. |
| gid | long | The home group ID. |
| dpId | int | The data point (DP) ID generated for the robot vacuum product on the [Tuya Developer Platform](https://platform.tuya.com/). |
| gmtCreate | long | The time when the cleaning record was created. |
| value | String | The information about the map. The value is used to parse `subRecordId`. |
| uuid | String | The device ID. |

**Example**

```java
ThingOptimusSdk.getManager(IThingSweeperKitSdk.class).getGyroscopeAndVisualSweeperKit().getHistoryCleanRecordList(devId, 0, 10, 0, 0, new IThingResultCallback<HistoryResultBean>() {
                    @Override
                    public void onSuccess(HistoryResultBean result) {

                    }

                    @Override
                    public void onError(String errorCode, String errorMessage) {

                    }
                });
```

## Query details of a historical cleaning task

**API description**

Returns details of a historical cleaning task.

```java
//Streaming service 1.0
void getCleanRecordDetail(String devId, int subRecordId, String start, int size, IThingResultCallback<RecordDetaiBean> callback);
//Streaming service 2.0
void getCleanRecordDetailV2(String devId, int subRecordId, String start, int size, int mapId, int datatype, IThingResultCallback<RecordDetaiBean> callback);
```

**Parameters**

| Parameter | Description |
| --- | --- |
| devId | The device ID. |
| subRecordId | The ID of the cleaning task to be queried. Parse the `value` parameter of the historical cleaning tasks to get the ID. The parsing rules vary depending on different data lengths. The following table describes the rules. |
| start | The start row. The value in the first request is empty. In the follow-up requests, the value of `startRow` in the last response is required. |
| size | The maximum number of entries to be returned in each call. The value is `500`. |
| mapId | The submap ID for streaming service 2.0 only. |
| datatype | The map type for streaming service 2.0 only. |


<a id="ParseValue"></a>

**Protocol for parsing `value`**

| Record time<br>12 digits | Cleaning time<br>3 digits | Cleaning area<br>3 digits | `subRecordId`<br>5 digits | Example | Description |
| ---- | ---- | ---- | ---- | ---- | ---- |
| Yes | Yes | Yes | Yes | 20200319202500300200123 | <ul><li>The panel displays the timestamp when the record was reported by the MCU.</li><li>Tap the record to show the map.</li></ul> |
| No | Yes | Yes | Yes | 00300200123 | <ul><li>The panel displays the timestamp when the record was reported to the cloud.</li><li>Tap the record to show the map.</li></ul> |
| Yes | Yes | Yes | No | 202003192025003002 | <ul><li>The panel displays the timestamp when the record was reported by the MCU.</li><li>Tap the record without showing the map.</li></ul> |
| No | Yes | Yes | No | 003002 | <ul><li>The panel displays the timestamp when the record was reported to the cloud.</li><li>Tap the record without showing the map.</li></ul> |

**Example**

```java
//Streaming service 1.0
ThingOptimusSdk.getManager(IThingSweeperKitSdk.class).getGyroscopeAndVisualSweeperKit().getCleanRecordDetail(devId, subRecordId, "", 2, new IThingResultCallback<RecordDetaiBean>() {
                    @Override
                    public void onSuccess(RecordDetaiBean result) {

                    }

                    @Override
                    public void onError(String errorCode, String errorMessage) {

                    }
                });
//Streaming service 2.0
ThingOptimusSdk.getManager(IThingSweeperKitSdk.class).getGyroscopeAndVisualSweeperKit().getCleanRecordDetailV2(devId, subRecordId, "", 2, 0, 0, new IThingResultCallback<RecordDetaiBean>() {
                    @Override
                    public void onSuccess(RecordDetaiBean result) {
                       
                    }

                    @Override
                    public void onError(String errorCode, String errorMessage) {
                      
                    }
                });
```

## Get the ID of the cleaning task

**API description**

The simple method that encapsulates the protocol to parse strings of `value` type. You can choose between this method and the [protocol for parsing value](#ParseValue). Currently, only strings of value type are supported.

```java
 int getSubRecordId(String value);
```

**Example**

```java
int subId = ThingOptimusSdk.getManager(IThingSweeperKitSdk.class).getGyroscopeAndVisualSweeperKit().getSubRecordId("20200319202500300200123");
```

## Delete one or more historical cleaning tasks

**API description**

Up to 100 entries can be deleted in each call.

```java
void deleteHistoryCleanRecord(String devId, List<String> recordIds, IResultCallback callback);
```

**Parameters**

| Parameter | Description |
| --- | --- |
| devId | The device ID. |
| recordIds | The list of cleaning task IDs. You can call `getHistoryCleanRecordList` to get the IDs. |

**Example**

```java
ThingOptimusSdk.getManager(IThingSweeperKitSdk.class).getGyroscopeAndVisualSweeperKit().deleteHistoryCleanRecord(devId, recodIds, new IResultCallback() {
                    @Override
                    public void onError(String code, String error) {

                    }

                    @Override
                    public void onSuccess() {

                    }
                });
```

## Real-time data channels

Real-time channels can be registered to listen for reported device data streams. Arrays are returned in the response and parsed into required data, such as the x-coordinate, y-coordinate, and color values, using the device protocol.

**Access to API**: `ThingHomeSdk.getTransferInstance();`

### Data flow

![Query incremental data](https://images.tuyacn.com/content-platform/hestia/1631961981eed3bfe98c4.png)

### Subscribe to map streaming data

**API description**

```java
void registerTransferDataListener(IThingDataCallback<TransferDataBean> callback);
```

**Example**

```java
ThingHomeSdk.getTransferInstance().registerTransferDataListener(new IThingDataCallback<TransferDataBean>() {
	@Override
	public void onSuccess(TransferDataBean result) {

	}

	@Override
	public void onError(String errorCode, String errorMessage) {

	}
});
```

**`TransferDataBean`**

| Field | Type | Description |
| --- | --- | --- |
| data | byte[] | <ul><li>Bits 0 to 3 indicate `subRecordId` of a map.</li><li>Bits 4 to 12 are not business data and will neither be parsed.</li></ul>Note that actual map data is indicated starting from Bit 13. Every three bits create a map point, including the x-coordinate, y-coordinate, and point type of the map point. |
| devId | String | The device ID. |

### Unsubscribe from map streaming data

**API description**

```java
void unRegisterTransferDataListener(IThingDataCallback<TransferDataBean> callback);
```

**Example**

```java
ThingHomeSdk.getTransferInstance().unRegisterTransferDataListener(this);
```