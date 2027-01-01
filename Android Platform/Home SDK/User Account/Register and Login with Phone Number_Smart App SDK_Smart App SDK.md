# Register and Login with Phone Number

# Register and Login with Phone Number
Tuya Smart Life App SDK supports registration and login with a user's mobile phone number and password.

<a id="WhiteList"></a>

## Query areas for verification code service

To strengthen data security, Tuya has optimized the verification code service and placed limits on accounts. The verification code service is available only in limited areas.

:::important
To enable verification with mobile phone SMS messages, you must subscribe to and configure the service [Verify with Mobile Phone SMS](https://www.tuya.com/vas/commodity/APP_SMS). After this service is enabled, users can register and log in with an app account or reset the password using their mobile phone number. They can also bind their mobile phone number with the app. For more information, see [Subscribe to and Configure SMS Verification](https://developer.tuya.com/en/docs/iot/verify-with-mobile-number-sms?id=Kb8eo0nqzmi3u).
:::

**API description**

```java
ThingHomeSdk.getUserInstance().getWhiteListWhoCanSendMobileCodeSuccess(IWhiteListCallback callback);
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| callback | The callback. |

**Example**

```java
ThingHomeSdk.getUserInstance().getWhiteListWhoCanSendMobileCodeSuccess(new IWhiteListCallback() {
      @Override
      public void onSuccess(WhiteList whiteList) {
        Toast.makeText(mContext, "Support for the verification code service is checked successfully:" + whiteList.getCountryCodes(), Toast.LENGTH_SHORT).show();
      }

      @Override
      public void onError(String code, String error) {
        Toast.makeText(mContext, "code: " + code + "error:" + error, Toast.LENGTH_SHORT).show();
      }
    });
```

<a id="verification"></a>

## Send verification code
<!--
This API method has been updated starting from the SDK version 3.25.0. If you are using an earlier version, you can update the version. For more information, see [Update to v3.25.0](https://developer.tuya.com/en/docs/app-development/android-app-sdk/change-log/migrating-to-3250?id=Kahyk9w272wi3).
-->
**API description**

```java
ThingHomeSdk.getUserInstance().sendVerifyCodeWithUserName(String userName, String region, String countryCode, int type, IResultCallback callback);
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| userName | The mobile phone number. |
| region | The area in which the verification code service is available for the account. Default value: `""`. |
| countryCode | The country code. For example, `86` means mainland China. |
| type | The purpose of the verification code. Valid values:<ul><li> `1`: Register an account with a mobile phone number.</li><li> `2`: Login to the app with a mobile phone number.</li><li> `3`: Reset the password of an account that is registered with a mobile phone number.</li><li>`8`: Unregister an account that is registered with a mobile phone number.</li></ul> |
| callback | The callback. |

<a id="checksum"></a>

## Verify verification code

Verifies a verification code that is used for login, registration, or password resetting with a mobile phone number.

**API description**

```java
ThingHomeSdk.getUserInstance().checkCodeWithUserName(String userName, String region, String countryCode, String code, int type, IResultCallback callback)
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| userName | The username. |
| region | The area in which the verification code service is available for the account. Default value: `""`. |
| countryCode | The country code. For example, `86` means mainland China. |
| code | The verification code. |
| type | The purpose of the verification code. Valid values:<ul><li> `1`: Register an account with a mobile phone number.</li><li> `2`: Login to the app with a mobile phone number.</li><li> `3`: Reset the password of an account that is registered with a mobile phone number.</li><li> `8`: Unregister an account that is registered with a mobile phone number.</li></ul> |
| callback | The callback. |

## Register account with mobile phone number

To allow users to register an account with a mobile phone number, you must make an API request to [send a verification code](#verification).

**API description**

```java
ThingHomeSdk.getUserInstance().registerAccountWithPhone(final String countryCode, final String phoneNumber, final String passwd, final String code, final IRegisterCallback callback);
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| countryCode | The country code. For example, `86` means mainland China. |
| phoneNumber | The mobile phone number. |
| passwd | The password. |
| code | The verification code. |
| callback | The callback. |

**Example**

```java
// Returns a verification code to a mobile phone.
ThingHomeSdk.getUserInstance().sendVerifyCodeWithUserName("13666666666", "", "86", 1, new IResultCallback() {
      @Override
      public void onError(String code, String error) {
        Toast.makeText(mContext, "code: " + code + "error:" + error, Toast.LENGTH_SHORT).show();
      }

      @Override
      public void onSuccess() {
        Toast.makeText(mContext, "Verification code returned successfully.", Toast.LENGTH_SHORT).show();
      }
    });
// Registers an account with a mobile phone number and a password.
ThingHomeSdk.getUserInstance().registerAccountWithPhone("86","13666666666","123456","124332", new IRegisterCallback() {
  @Override
  public void onSuccess(User user) {
    Toast.makeText(mContext, "Registered successfully.", Toast.LENGTH_SHORT).show();
  }
  @Override
  public void onError(String code, String error) {
    Toast.makeText(mContext, "code: " + code + "error:" + error, Toast.LENGTH_SHORT).show();
  }
});
```

## Log in to the app with the mobile phone number and password

**API description**

```java
ThingHomeSdk.getUserInstance().loginWithPhonePassword(String countryCode, String phone, String passwd, final ILoginCallback callback);
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| countryCode | The country code. For example, `86` means mainland China. |
| phone | The mobile phone number. |
| passwd | The password for login to the app. |
| callback | The callback. |

**Example**

```java
// Enables login to the app with the mobile phone number and password.
ThingHomeSdk.getUserInstance().loginWithPhonePassword("86", "13666666666", "123456", new ILoginCallback() {
  @Override
  public void onSuccess(User user) {
    Toast.makeText(mContext, "Logged in successfully. Username:" +ThingHomeSdk.getUserInstance().getUser().getUsername(), Toast.LENGTH_SHORT).show();
  }

  @Override
  public void onError(String code, String error) {
    Toast.makeText(mContext, "code: " + code + "error:" + error, Toast.LENGTH_SHORT).show();
  }
});
```

## Log in to app with phone number and verification code

To enable login with a mobile phone number and a verification code, you must make an API request to [send a verification code](#verification) to the mobile phone for login and then make an API request to [verify the verification code](#checksum). During the latter call, the user enters the returned verification code to pass the verification.

**API description**

```java
ThingHomeSdk.getUserInstance().loginWithPhone(String countryCode, String phone, String code, final ILoginCallback callback)
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| countryCode | The country code. For example, `86` means mainland China. |
| phone | The mobile phone number. |
| code | The verification code. |
| callback | The callback. |

**Example**

```java
// Returns a verification code to a mobile phone.
ThingHomeSdk.getUserInstance().sendVerifyCodeWithUserName("13666666666", "", "86", 2, new IResultCallback() {
      @Override
      public void onError(String code, String error) {
        Toast.makeText(mContext, "code: " + code + "error:" + error, Toast.LENGTH_SHORT).show();
      }

      @Override
      public void onSuccess() {
        Toast.makeText(mContext, "Verification code returned successfully.", Toast.LENGTH_SHORT).show();
      }
    });
// Enables login with the verification code.
ThingHomeSdk.getUserInstance().loginWithPhone("86", "13355555555", "123456", new ILoginCallback() {
  @Override
  public void onSuccess(User user) {
    Toast.makeText(mContext, "Logged in successfully. Username:" +ThingHomeSdk.getUserInstance().getUser().getUsername(), Toast.LENGTH_SHORT).show();
  }
  @Override
  public void onError(String code, String error) {
    Toast.makeText(mContext, error, Toast.LENGTH_SHORT).show();
  }
});
```

## Reset account password

**API description**

```java
ThingHomeSdk.getUserInstance().resetPhonePassword(final String countryCode, final String phone, final String code, final String newPasswd, final IResetPasswordCallback callback);
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| countryCode | The country code. For example, `86` means mainland China. |
| phone | The mobile phone number. |
| code | The verification code. |
| newPasswd | The new password. |
| callback | The callback. |

**Example**

```java
// Returns a verification code to a mobile phone.
ThingHomeSdk.getUserInstance().sendVerifyCodeWithUserName("13666666666", "", "86", 3, new IResultCallback() {
      @Override
      public void onError(String code, String error) {
        Toast.makeText(mContext, "code: " + code + "error:" + error, Toast.LENGTH_SHORT).show();
      }

      @Override
      public void onSuccess() {
        Toast.makeText(mContext, "Verification code returned successfully.", Toast.LENGTH_SHORT).show();
      }
    });
// Resets the password for login with the mobile phone number.
ThingHomeSdk.getUserInstance().resetPhonePassword("86", "13555555555", "123456", "123123", new IResetPasswordCallback(){
  @Override
  public void onSuccess() {
    Toast.makeText(mContext, "Password reset successfully.", Toast.LENGTH_SHORT).show();
  }

  @Override
  public void onError(String code, String error) {
    Toast.makeText(mContext, "code: " + code + "error:" + error, Toast.LENGTH_SHORT).show();
  }
});
```

## Bind email address with account

Enables binding an email address with an app account and includes the APIs for the verification code service and email address binding.

### Get verification code for binding

**API description**

```java
ThingHomeSdk.getUserInstance().sendBindVerifyCodeWithEmail(@NonNull String countryCode, @NonNull String email, @NonNull IResultCallback callback);
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| countryCode | The country code. For example, `86` means mainland China. |
| email | The email address of the user. |
| callback | The callback. |

### Bind email address

**API description**

```java
ThingHomeSdk.getUserInstance().bindEmail(@NonNull String countryCode, @NonNull String email, @NonNull String code, @NonNull String sId, @NonNull IResultCallback callback);
```

**Parameters**

| Parameter | Description |
| ---- | ---- |
| countryCode | The country code. For example, `86` means mainland China. |
| email | The email address of the user. |
| code | The verification code. |
| sId | The login session ID of the user. You can query the `user` object to get the value of `sessionID`. |
| callback | The callback. |

**Example**

```java
// Returns a verification code for binding.
ThingHomeSdk.getUserInstance().sendBindVerifyCodeWithEmail("86", "123456@123.com", new IResultCallback() {
	@Override
    public void onError(String code, String error) {
    	// TODO
    }

    @Override
    public void onSuccess() {
		// TODO
    }
});
// Binds the email address with the account.
ThingHomeSdk.getUserInstance().bindEmail("86", "123456@123.com", "123456", ThingHomeSdk.getUserInstance().getUser().getSid(), new IResultCallback() {
	@Override
	public void onError(String code, String error) {
		// TODO
	}

	@Override
	public void onSuccess() {
		// TODO
	}
});
```

:::info
If an account is logged in on different mobile phones, after the password is reset with one of the phones, the app on other phones triggers the callback of session expiration. You must implement the actions after the callback. For example, navigate to the login page. For more information, see [Login session expiration](https://developer.tuya.com/en/docs/app-development/android-account-information?id=Kaixm19qdk5yk#session).
:::