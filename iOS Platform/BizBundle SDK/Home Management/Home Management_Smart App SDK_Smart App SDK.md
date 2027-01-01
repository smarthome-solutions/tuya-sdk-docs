# Home Management

# Home Management
SDK provides comprehensive module and component support for mobile development of smart home scenarios. In this framework, **home** is an abstract concept. Users manage a collection of information such as devices, accounts, and permissions within the scope of a home or place.

## Capabilities

Home management services support the following capabilities:

- **Manage the list of homes**. Query, add, modify, and remove a home.
- **Manage the home information**. Manage the home name and geographical location, and query weather data.
- **Manage the list of home members**. Query, add, delete, and invite a member.
- **Manage the list of devices and groups**. Get all devices and groups in the home. Sort, add, and modify devices. Add and remove a listener for changes in device status.

With these capabilities, the SDK can help you efficiently manage and control various types of information and devices in the home to meet the needs of smart scenes.

## Example

Use the singleton classes `ThingSmartFamilyBiz`, `ThingSmartRoomBiz`, and `ThingSmartMemberBiz` to manage homes, rooms, and members.

```objc
// Register observer
[[ThingSmartFamilyBiz sharedInstance] removeObserver:observer];
[[ThingSmartRoomBiz sharedInstance] removeObserver:observer];

// Get family list
[[ThingSmartFamilyBiz sharedInstance] getFamilyListWithSuccess:^(NSArray<ThingSmartHomeModel *> *homes) {

	} failure:^(NSError *error) {

}];

/// Get room list
[[ThingSmartRoomBiz sharedInstance] getRoomListWithHomeId:homeId success:^(NSArray<ThingSmartRoomModel *> *roomList) {

	} failure:^(NSError *error) {

}];

/// Get member list
[[ThingSmartMemberBiz sharedInstance] getHomeMemberListWithHomeId:homeId success:^(NSArray<ThingSmartHomeMemberModel *> * _Nonnull list) {

    } failure:^(NSError *error) {

}];
```

## Error codes

### Global error codes

| Error codes | Description |
|---|---|
| IS_BLANK | Request parameter is empty. |
| OVER_LENGTH | Request parameter exceeds the length limit. |
| ILLEGAL | Request parameter is invalid. |
| PERMISSION_DENIED | No permission. |
| PERMISSION_VALIDATE_FAILED | No permission. |
| GROUP_MANAGEMENT_DISABLED | No permission to manage the home. |
| NUMEN_SERVER_BUSY | Server is busy. |

### Home module error codes

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{border-color:black;border-style:solid;border-width:1px;font-family:Arial, sans-serif;font-size:14px;
  overflow:hidden;padding:10px 5px;word-break:normal;}
.tg th{border-color:black;border-style:solid;border-width:1px;font-family:Arial, sans-serif;font-size:14px;
  font-weight:normal;overflow:hidden;padding:10px 5px;word-break:normal;}
.tg .tg-cly1{text-align:left;vertical-align:middle}
.tg .tg-yla0{font-weight:bold;text-align:left;vertical-align:middle}
.tg .tg-0lax{text-align:left;vertical-align:top}
</style>
<table class="tg">
<thead>
  <tr>
    <th class="tg-yla0">API name</th>
    <th class="tg-yla0">Error codes</th>
    <th class="tg-yla0">Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-cly1">Create a home</td>
    <td class="tg-cly1">USER_ROOM_NAME_OUT_LENGTH</td>
    <td class="tg-cly1">Home name exceeds the length limit.</td>
  </tr>
  <tr>
    <td class="tg-cly1">Dismiss a home</td>
    <td class="tg-cly1">GROUP_HAVE_SERVICE</td>
    <td class="tg-cly1">Purchased value-added service exists. Dismiss denied.</td>
  </tr>
  <tr>
    <td class="tg-cly1" rowspan="2">Create a default home</td>
    <td class="tg-cly1">ACQUIRE_LOCK_FAIL</td>
    <td class="tg-cly1">A default home already exists. Unable to create two default homes.</td>
  </tr>
  <tr>
    <td class="tg-cly1">GROUP_ALREADY_EXISTS</td>
    <td class="tg-cly1">A home already exists. Unable to create a default home.</td>
  </tr>
  <tr>
    <td class="tg-cly1" rowspan="2">Modify home information</td>
    <td class="tg-cly1">NOT_EXISTS</td>
    <td class="tg-cly1">The home does not exist.</td>
  </tr>
  <tr>
    <td class="tg-0lax">ACQUIRE_LOCK_FAIL</td>
    <td class="tg-0lax">Unable to modify the same home simultaneously.</td>
  </tr>
  <tr>
    <td class="tg-cly1" rowspan="3">Transfer a home</td>
    <td class="tg-cly1">USER_GROUP_MEMBER_IS_DELETE</td>
    <td class="tg-cly1">The user is not a member of the home.</td>
  </tr>
  <tr>
    <td class="tg-cly1">ALREADY_GROUP_OWNER</td>
    <td class="tg-cly1">The user is already the home owner.</td>
  </tr>
  <tr>
    <td class="tg-cly1">USER_NOT_ACCEPT</td>
    <td class="tg-cly1">The user does not accept the home invitation.</td>
  </tr>
  <tr>
    <td class="tg-cly1">Remove a member</td>
    <td class="tg-cly1">REMOVE_ALL_BEFORE_LEAVING</td>
    <td class="tg-cly1">Only one member exists in the home. Deleting is not allowed.</td>
  </tr>
  <tr>
    <td class="tg-cly1" rowspan="4">Add a home member</td>
    <td class="tg-cly1">MEMBER_FOR_ACCOUNT_NOT_EMPTY</td>
    <td class="tg-cly1">User account cannot be empty when adding an admin or custom user.</td>
  </tr>
  <tr>
    <td class="tg-cly1">CAN_NOT_ADD_NOT_SMART_HOME_VERSION_USER</td>
    <td class="tg-cly1">Unable to add a member who uses an app based on Smart Life App SDKs earlier than v3.0.</td>
  </tr>
  <tr>
    <td class="tg-cly1">USER_IS_IN_FAMILY_GROUP</td>
    <td class="tg-cly1">The user is already a member of the home.</td>
  </tr>
  <tr>
    <td class="tg-cly1">GROUP_NOT_EXIST</td>
    <td class="tg-cly1">The home does not exist.</td>
  </tr>
  <tr>
    <td class="tg-cly1" rowspan="3">Update member information</td>
    <td class="tg-cly1">USER_NOT_EXISTS</td>
    <td class="tg-cly1">The user does not exist.</td>
  </tr>
  <tr>
    <td class="tg-cly1">USER_NOT_ACCEPT</td>
    <td class="tg-cly1">The user does not accept the home invitation.</td>
  </tr>
  <tr>
    <td class="tg-cly1">USER_GROUP_MEMBER_IS_DELETE</td>
    <td class="tg-cly1">The user is not a member of the home.</td>
  </tr>
  <tr>
    <td class="tg-cly1" rowspan="3">Link an account</td>
    <td class="tg-cly1">CAN_NOT_ADD_NOT_SMART_HOME_VERSION_USER</td>
    <td class="tg-cly1">Unable to add a member who uses an app based on Smart Life App SDKs earlier than v3.0.</td>
  </tr>
  <tr>
    <td class="tg-cly1">USER_IS_IN_FAMILY_GROUP</td>
    <td class="tg-cly1">The user is already a member of the home.</td>
  </tr>
  <tr>
    <td class="tg-cly1">GROUP_NOT_EXIST</td>
    <td class="tg-cly1">The home does not exist.</td>
  </tr>
  <tr>
    <td class="tg-cly1">Invite a member</td>
    <td class="tg-cly1">INVITATION_CODE_FOR_LOCATION_OVER_LIMIT</td>
    <td class="tg-cly1">The number of invitation codes exceeds the limit.</td>
  </tr>
  <tr>
    <td class="tg-cly1" rowspan="4">Add a member with an invitation code</td>
    <td class="tg-cly1">REACH_ACCESS_LIMIT</td>
    <td class="tg-cly1">The number of invitation codes exceeds the limit.</td>
  </tr>
  <tr>
    <td class="tg-cly1">USER_NOT_EXISTS</td>
    <td class="tg-cly1">The user does not exist.</td>
  </tr>
  <tr>
    <td class="tg-cly1">GROUP_NOT_EXIST</td>
    <td class="tg-cly1">The home does not exist.</td>
  </tr>
  <tr>
    <td class="tg-cly1">USER_IS_IN_FAMILY_GROUP</td>
    <td class="tg-cly1">The user is already a member of the home.</td>
  </tr>
  <tr>
    <td class="tg-cly1">Invite a member again</td>
    <td class="tg-cly1">INVITATION_CODE_INVALID_OR_NOT_EXIST</td>
    <td class="tg-cly1">The invitation code does not exist.</td>
  </tr>
  <tr>
    <td class="tg-cly1" rowspan="3">Add a room</td>
    <td class="tg-cly1">NOT_EXISTS</td>
    <td class="tg-cly1">The home does not exist.</td>
  </tr>
  <tr>
    <td class="tg-0lax">USER_ROOM_NAME_OUT_LENGTH</td>
    <td class="tg-0lax">Home name exceeds the length limit.</td>
  </tr>
  <tr>
    <td class="tg-cly1">ROOM_MAX_LIMIT_200</td>
    <td class="tg-cly1">The number of rooms exceeds the limit.</td>
  </tr>
  <tr>
    <td class="tg-cly1">Organize devices or groups by room</td>
    <td class="tg-cly1">INVALID_INPUT</td>
    <td class="tg-cly1">Input parameter is invalid.</td>
  </tr>
  <tr>
    <td class="tg-cly1">Update a room name</td>
    <td class="tg-cly1">USER_ROOM_NAME_OUT_LENGTH</td>
    <td class="tg-cly1">Home name exceeds the length limit.</td>
  </tr>
</tbody>
</table>