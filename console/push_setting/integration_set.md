# Integration Settings
This document aims to guide customers on how to view application's integration settings.
## Prerequisites
Already [created application](/jpush/quickstart/creat_app) and completed push settings.
## Android
Enter【JiGuang Console】-【Message Push】-【Push Settings】-【Integration Settings】-【Android】page, can view application package name, SDK integration degree and vendor channel configuration information.

- Application Package Name: Android application's package name (Package Name), configured in AndroidManifest.xml for use. This package name is commonly used by push, authentication, sharing, IM and other services. Once specified, cannot be changed.
- Integration Degree: SDK integration degree can help users understand overall integration situation.
- Vendor Channel Configuration: Using vendor channels requires configuring vendor parameters in console. Details refer to [Vendor Channel Parameter Application Guide](/jpush/client/Android/android_3rd_param).

![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/16433433241732.jpg)


## HarmonyOS
Enter【JiGuang Console】-【Message Push】-【Push Settings】-【Integration Settings】-【HarmonyOS】page, can view application package name, vendor channel configuration information.

- Application Package Name: HarmonyOS application's package name (Package Name). Once package name is specified, cannot be changed.
- Vendor Parameter Settings: Using vendor channels requires configuring vendor parameters in console. Details refer to [Vendor Parameter Application Guide](/jpush/client/HarmonyOS/hmos_3rd_param).

![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hmos08.png)

## iOS
Enter【JiGuang Console】-【Message Push】-【Push Settings】-【Integration Settings】-【iOS】page, can view authentication details. Authentication method configuration refers to [Certificate Setup Guide](/jpush/client/iOS/ios_cer_guide#configuration-of-two-authentication-methods).

- Bundle ID: String used to uniquely identify an APP ID.
- Whether to use production certificate for development environment: Apple's production push certificate allows use for development environment pushes. Check to use production certificate for development environment. Developers can upload only production certificate to select development environment for push on official website push platform, without needing to generate and upload development certificate.
- If APNS certificate file shows "Expired", "Revoked", please update certificate in time.
- Need to configure delivery display callback to collect display data. Details refer to [Notification Display Statistics](/jpush/client/iOS/ios_guide_new#notification-display-statistics).

![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/16433433333166.jpg)

## Quick App
Enter【JiGuang Console】-【Message Push】-【Push Settings】-【Integration Settings】-【Quick App】page, can view application package name and enable status.

- Package name set here is for quick app, please distinguish from Android application's package name. Package name cannot be changed after setting. If to use vendor quick app push, please keep consistent with quick app package name set at vendor.
- Need to integrate quick app push SDK first to enable quick app push function. Quick app vendor is optional configuration. After configuration quick app push delivers through vendor system channel. If not configured, defaults to delivery through JiGuang channel, does not affect function use.

![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/16433433412828.jpg)

