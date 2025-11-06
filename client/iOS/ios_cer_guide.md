# Certificate Setup Guide

## Create Application ID

+ Log in to [Apple Developer Website](https://developer.apple.com/) and enter developer account.
![go_to_account_page](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_cert/appid_1_goToAccountPage.png)

+ Enter "Certificates, IDs & Profiles" page from the left entrance of developer account page.<br/>
![go_to_cert_page](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_cert/appid_2_goToCertPage.png)

+ Create App ID, fill in App ID NAME and Bundle ID (if ID already exists, can skip this step directly).
![add_appid](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_cert/appid_3_addAppid.png)
	~~~
	Note: Specific Bundle ID must be specified here, do not use wildcard.
	~~~
	![appid_suffix](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_cert/appid_4_regAppid.png)

+ Enable Push Notification function for App. If it is already created App ID, you can also enable Push Notification function through settings.
![appid_service](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_cert/appid_5_servicesPushNoti.png)

+ After filling in the above properties, click "Continue", confirm correctness of AppId properties, click "Register", successfully register AppId.

## Configuration for Two Authentication Methods

Once authentication information for JiGuang official website application is configured, it can only be updated with authentication information of the same bundleID and cannot be modified to other bundleIDs. Please carefully check whether bundleID is correct before configuration. If you need to modify it for special reasons, please contact support@jiguang.cn

### Method 1: Authentication via .p12 Certificate

+ If you haven't created Push certificate before or want to recreate a new one, please create a new one under certificate list.
![add_cert](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_cert/p12_1_addCert.png)

+ When creating new certificate, pay attention to selecting APNs certificate type. As shown in figure, APNs certificates have two types: Development and Production.
	~~~
	Note: Development certificate is used for development and debugging; Production certificate can be used for both development debugging and product release. Here we take production certificate as example.
	~~~	
	![cert_type](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_cert/p12_2_certType.png)

+ Click "Continue", then select AppID that this certificate is ready to bind to.
![cert_to_app](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_cert/p12_3_certToApp.png)

+ Click "Continue" again and you will be asked to upload CSR file. (CSR file will be created in next step)
![update_CSR](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_cert/p12_5_uploadCSR.png)

+ Open system built-in KeychainAccess to create Certificate Signing Request. Operate as shown in figure:
![open_keychain](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_cert/p12_6_openKeychain.png)

+ Fill in "User Email Address" and "Common Name", and select "Saved to disk". Certificate file suffix is .certSigningRequest.
![cert_info](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_cert/p12_7_certInfo.png)

+ Return to browser CSR upload page, upload the file with suffix .certSigningRequest just generated.
+ After certificate is generated successfully, click "Download" button to download certificate, which is a file with suffix .cer.
![cert_ready](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_cert/p12_8_certReady.png)

+ After double-clicking certificate, it will open in "KeychainAccess". Select "Login" in "Keychains" list on left, and "My Certificates" in "Category" list, find certificate just downloaded, and export as .p12 file. As shown in figure:
![export_p12](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_cert/p12_9_exportP12.png)
![save_p12](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_cert/p12_10_saveAsP12.png)

+ On JiGuang console, go to your application's application settings, select "iOS Certificate Configuration" for iOS authentication method, upload .p12 certificate just exported. JiGuang will authenticate your application in backend.
+ Apple's production push certificate is allowed to be used for development environment push. Check "Use production certificate for development environment", developers can only upload production certificate, and can select development environment on official website push platform for push, without needing to generate and upload development certificate again.
![](https://img.jiguang.cn/docs/2023/jpush/client/iOS/assets/16569054715086.jpg)



### Method 2: Authentication via APNs Auth Key

+ Click "All" in "Keys" on left list, check if there is already auth key in account, if not, click "+" to create new one.
![go_to_add_auth_key](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_cert/authkey_1_addAuthKey.png)

+ Fill in description of this key and select service, as shown in figure. (Note: Can be used in both development and production environments, and will not expire.)
![create_auth_key](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_cert/authkey_2_createAuthKey.png)

+ Select Sandbox & Production
![Sandbox & Production](https://img.jiguang.cn/docs/2025/jpush/client/iOS/assets/Sandbox&Production.png)

+ Click "Continue" to let you confirm information, then click "confirm", you can download this key. (Note: Record key id, and can only download once, please keep it properly.)
![download_auth_key](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_cert/authkey_3_downloadAuthKey.png)

+ Get Bundle ID of application you created before
![get_bundle_id](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_cert/authkey_4_getBundleId.png)

+ Get Team ID on "Membership" page of developer account
![get_team_id](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_cert/authkey_5_getTeamId.png)

+ On JiGuang console, go to your application's application settings, select "Token Authentication Configuration" for iOS authentication method, upload APNs Auth Key file, and fill in your KEY ID, Team ID, and specified application's Bundle ID. JiGuang will authenticate your application in backend.
![](https://img.jiguang.cn/docs/2023/jpush/client/iOS/assets/16569056089569.jpg)


## Creation of Provisioning Profile

+ Prerequisite for creating Provisioning Profile is that App ID of Bundle ID used by application to be released has been created on Apple Developer website, and iOS Development certificate has been created for this App ID.

+ Click button in figure on [Provisioning Profile page of Apple developer account](https://developer.apple.com/account/ios/profile/) to create Provisioning Profile
![go_to_add_pp](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_cert/pp_1_addPP.png)

+ Select environment of this Provisioning Profile and click [Continue]:
![select_type](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_cert/pp_2_selectType.png)

+ Select App ID to create Provisioning Profile for and click [Continue]:
![select_appid](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_cert/pp_3_selectAppId.png)

+ Select developer certificate it belongs to (multiple developer certificates created here, suggest creating only one for easier management). For convenience, selected [Select All], then click [Continue] to enter next step:
![select_cert](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_cert/pp_4_selectCert.png)

+ Select devices to install this Provisioning Profile on (generally select [Select All]), click [Continue]:
![select_device](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_cert/pp_5_selectDevice.png)

+ Fill in Profile Name for this Provisioning Profile, click [generate] to complete creation.
![pp_name](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_cert/pp_6_ppName.png)

+ After filling in Profile Name, click [generate] to complete creation, then click [DownLoad] to download Provisioning Profile
![pp_download](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_cert/pp_7_downloadPP.png)

+ Double-click downloaded Provisioning Profile to add to xcode.

## XCode Certificate Configuration Tutorial

After integrating JPush SDK and uploading p12 certificate used for push by referring to [iOS SDK Integration Guide](ios_guide_new/), you need to configure certificate before compiling and running. Steps are as follows:

+ Open Bundle identifier item in xxx-info.plist and fill in bundle id uploaded to JPush console:
![settings_bundle](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_cert/xcode_2_bundle.png)

+ Click project, select target TARGETS and enter Build Setting interface, search for "Code signing", configure as shown in figure
![build_settings](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_cert/xcode_1_buildsettings_cs.png)



