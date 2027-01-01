# User Account Management

# User Account Management
Tuya **Smart Life App SDK** supports multiple types of user accounts, such as mobile phone numbers, email addresses, and app UIDs.

## Account types

Different types of accounts support the following specific capabilities:

- An account that is registered with a mobile phone number supports two login methods: verification code login and password login.

- An account that is registered with an email address supports password login.

- An app UID applies to existing account systems.

- Third-party login supports login with an authorized account of a third-party platform, such as Facebook and Twitter.

- Anonymous login provides a quick login method. Anonymous users can provide detailed user information to get a registered account.

## Functional description

- To implement registration methods, you must set the `countryCode` parameter to specify the country code. This way, the data center closest to users' location can be selected to serve workloads in the Tuya Cloud.

	:::important
	The data in different data centers is isolated from each other. For example, an account that is registered in **America (1)** cannot be used in **mainland China (86)**. Otherwise, an error message is returned to indicate that the account does not exist. For more information, see [Data center](https://developer.tuya.com/en/docs/iot/tuya-smart-cloud-platform-overview?id=K914joiyhhf7r#title-7-Data%20center).
	:::

- In this tutorial, the `User` object is frequently called. This object is a singleton that stores all data of the current user including login and registration methods. The following table describes the data model of the object.

   | Field | Description |
   | ---- | ---- |
   | headPic | The URL of the user avatar. |
   | nickName | The nickname of the user. |
   | username | The username.<ul><li>If an account is registered with a mobile phone number, the `username` is a mobile phone number.</li><li> If an account is registered with an email address, the `username` is an email address.</li></ul> |
   | mobile | The mobile phone number. |
   | email | The email address of the user. |
   | phoneCode | The country code. Example:<ul><li> `86`: China</li><li> `1`: the United States of America (USA)</li></ul> |
   | Domain.regionCode | The data center to which the current account belongs. Example:<ul><li> `AY`: China</li><li> `AZ`: the USA</li><li> `EU`: Europe</li></ul> |
   | timezoneId | The time zone ID. Example: `Asia/Shanghai`. |
   | tempUnit | The temperature unit. Valid values:<ul><li> `1`: temperature in Celsius (°C)</li><li>  `2`: temperature in Fahrenheit (°F)</li></ul> |
   | snsNickname | The nickname of a third-party account. |
   | regFrom | The type of registration. Valid values:<ul><li> `0`: email address</li><li> `1`: mobile phone number</li><li> `2`: other registration methods</li><li> `3`: Tencent QQ</li><li> `5`: Facebook</li><li> `6`: Twitter</li><li> `7`: WeChat</li><li> `9`: app UID</li><li> `10`: Google</li></ul> |