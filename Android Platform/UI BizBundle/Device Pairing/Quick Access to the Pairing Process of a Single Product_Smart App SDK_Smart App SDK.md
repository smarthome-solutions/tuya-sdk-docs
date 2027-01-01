# Quick Access to the Pairing Process of a Single Product

# Quick Access to the Pairing Process of a Single Product
Device pairing BizBundle for a single category is supported to improve the BizBundle configuration and meet individual needs. You can get quick access to the pairing process of a single product, which helps save time, improve efficiency, and implement fine management.

**Key strengths**

- **Flexible and convenient access**: Supports quick access to the customization of device pairing through a new portal.
- **Custom settings**: Allows you to customize the homepage of device pairing to meet diverse needs.
- **Efficient management**: Improves the configuration of device pairing BizBundle to implement finer operation management.

## Example

To create a product details page, you can add a pairing portal to a prominent position on the page and place additional portals in other appropriate locations. Click the portal and get access to the pairing process that you have configured on the Tuya Developer Platform. You can modify and customize the pairing configuration based on actual requirements.

## Preparation

For more information about BizBundle integration, see [Preparation](https://developer.tuya.com/en/docs/app-development/preparation?id=Ka8qhzjybzmko) and [Integrate with Framework](https://developer.tuya.com/en/docs/app-development/integration?id=Ka8qhzk13vkfq).

## Product pairing guidance

### Step 1: Log in to Tuya Developer Platform

1. Open your browser, and visit [Tuya Developer Platform](https://platform.tuya.com/).
2. Log in using your account and password. Sign up if you do not have an account.

### Step 2: Create a product

1. Click **Create** in **Developer Console** on the homepage.
2. Select a product category.
3. Specify the product name and product model according to the prompts.

### Step 3: Set pairing guidance

1. In the **Product Configuration** step, find **Device Pairing**.
2. Click **Settings** to configure the following parameters:

   - Pairing mode:
     - **Tuya supports various pairing modes**, including Wi-Fi Easy Connect (EZ) mode, Access Point (AP) mode, and pairing over Bluetooth. Choose a pairing mode according to the product type and scenario.
   - Pairing guidance:
     - Configure a guidance page to facilitate the pairing process. You can customize the page's title, description, images, and buttons.
   - Pairing reminder:
     - Set messages that might be displayed during the pairing process. For example, a success or failure notification and instructions for device pairing.

After completing the configuration, you can scan the QR code with the Tuya app to verify the configuration.

## Get product pairing guidance

Import the [BizBundle SDK](https://developer.tuya.com/en/docs/app-development/extension-sdk?id=Kcy2co3jwey3o).

**Method**

```kotlin
ThingActivatorCoreKit.INSTANCE.getCommonBizOpt().getDeviceLevelThirdDetailData(1, pid, new IResultResponse<CategoryLevelThirdBean>() {
            @Override
            public void onSuccess(CategoryLevelThirdBean categoryLevelThirdBean) {

            }

            @Override
            public void onError(@NotNull String s, @NotNull String s1) {

            }
        });
```

**Parameters**

| Parameter | Type | Description |
| ---- | ---- | ---- |
| bizValue | String | The ID of the product or category. |
| bizType | Int | The `bizValue` type.<ul><li>`0`: category </li><li>`1`: product</li></ul> |

## Enter the pairing process

For more information about BizBundle integration, see [Device Pairing UI BizBundle](https://developer.tuya.com/en/docs/app-development/deviceconfiguration?id=Ka8qhzk488zyd).

**Example**

```kotlin
RouterOperator.INSTANCE.goToDeviceGuide(context, categoryLevelThirdBeans.get(0), null);
```

For more information about device pairing, see the [sample](https://github.com/tuya/tuya-ui-bizbundle-android-demo).

With these new features and optimization methods, Tuya aims to enable smarter and more convenient pairing management. We hope these innovations will help your business reach new heights.