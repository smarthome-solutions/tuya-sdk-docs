# Message Management

# Message Management
Message management supports the features respecting the **Message Center** and **push notifications**. Three types of messages are displayed in the **Message Center**: **Alarm**, **Home**, and **Bulletin**. You can specify a do-not-disturb period for these messages.

Message management depends on the following two classes to implement features.

| Class name | Description |
| ---- | ---- |
| ThingSmartMessage | Provide the capabilities to get a list of messages, delete messages, and check for new messages. |
| ThingSmartSDK | Provide the capabilities to get and modify message status. |