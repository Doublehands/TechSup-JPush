# iOS SDK FAQ

<style>
img[alt=jpush_ios] { width: 800px; }
img[alt=jpush_ios_5] { width: 500px; }
</style>

## iOS 9 Integration 

### iOS 9 Changes Affecting SDK:

+ Added bitCode encoding format. When SDK does not support bitCode, users cannot enable bitCode option during integration.
	+ Phenomenon: User cannot compile after integrating SDK, error log contains bitCode related error information
+ Uses https connection by default. If request is http, need to manually configure plist to support http service. Currently all our server requests use http service.
	+ Phenomenon: After user integrates SDK, all JPush related http services show connection error or connection timeout, may be this problem.

### bitCode Solution

JPush iOS SDK v1.8.7 and above versions already support iOS 9 new feature bitCode. JMessage iOS SDK v2.0.0 and above versions support bitCode.

### Https Solution

When SDK does not provide https address version

+ User needs to actively add NSAppTransportSecurity type Dictionary in current project's Info.plist.
+ Add NSAllowsArbitraryLoads type Boolean under NSAppTransportSecurity, set value to YES



## How iOS Pushes Custom Sound

Client needs to import sound file into project, select project Target -> Build Phrases -> Copy Bundle Resources
![jpush_ios_v](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_voice.png)

When pushing on server side, need to specify sound parameter under iOS platform. Specific value to pass is sound file name + suffix.




## Why iOS Cannot Receive Push Messages?

If you confirm AppKey settings in SDK client and Portal are consistent, and other steps are correctly operated according to documentation, but still cannot receive push messages. Then there is a certain possibility that certificate you uploaded on Portal is not APNs (Push) certificate. iOS push environment specified when pushing needs to be same environment as application certificate.

Please refer to [iOS Certificate Setup Guide](ios_cer_guide) to check again whether certificate selection is correct.    

Please note: Necessary condition for iOS to receive messages is: application certificate must correspond to certificate you uploaded to jpush portal. If your program runs directly on xcode, your application deployment environment must be development state to receive APNS messages.    

>Tip: Currently when pushing via api, you can specify push environment through [parameter apns_production](/jpush/server/push/rest_api_v3_push#options-optional-parameters), false for development environment, true for production environment. Calling V3 api directly without this parameter defaults to production environment, using JiGuang official sdk that encapsulates V3 api defaults to development environment when without this parameter. If api has apns_production passed, it takes precedence.    


## Why Error "Did Fail To Register For Remote Notifications With Error" Appears at Startup

Following error message appears when program runs:

	did Fail To Register For Remote Notifications With Error: Error Domain=NSCocoaErrorDomain Code=3000 "Application's "aps-environment" entitlement string not found" UserInfo=0x1c55e000 {NSLocalizedDescription=Application's "aps-environment" entitlement string not found}
	
This is because your Provisioning Profile file does not have APNS capability. Please log in to Apple Developer website to set up certificate, update Provisioning Profile, re-import to Xcode.

Or refer to [this article for troubleshooting](http://blog.csdn.net/stefzeus/article/details/7418552).



## How to Get APN Message Content and Perform Jump or Response Processing When Receiving APN?

[Get APNs Push Content](/jpush/client/iOS/ios_api#get-apns-notification-push-content)



## How to Turn Off APN Push?

Can call following code to enter your app's settings page, click "Notification Settings", user can manually change "Allow Notifications" status.

```
// Can use this method on iOS 8 and above
[[UIApplication sharedApplication] openURL:[NSURL URLWithString:UIApplicationOpenSettingsURLString]] 
```

Or call unregister code to directly turn off APNS function
```
[[UIApplication sharedApplication] unregisterForRemoteNotifications]；
```
>Note: iOS 9 devices using this code to unregister APNs, then calling initialization code to restore APNs registration, need to kill application, then reopen application to have APNs prompt (this may be related to system bug itself).

## How to Change and Clear App badge number?

When pushing iOS notifications on JPush website, can specify badge parameter value in [Optional Settings], such as: 1 or "+1".  
For specifying badge parameter on api, see: [Push API](/jpush/server/push/rest_api_v3_push#ios)  
For interface to report badge to JPush server on client, see: [Set badge](/jpush/client/iOS/ios_api#set-badge)

For introduction about badge +1, see [APNs Notification badge](https://community.jiguang.cn/article/464571)


## Icon Badge number Clearing Method:

+ APN push content specifies badge number as 0;
+ Use following code in client code to clear local badge number: [[UIApplication sharedApplication] setApplicationIconBadgeNumber:0];

**Note**:

Badge accumulation can only be pushed through v3 api, and only version 1.7.4 and above can support.

<br />

## Why After Pushing an APN, Clicking APN Notification in Notification Center Opens App, But APN Notification Still Exists in Notification Center Instead of Being Deleted?

If Badge number is specified as 0 when pushing APN, may occur situation where after APN message in notification center is clicked, although called [[UIApplication sharedApplication] setApplicationIconBadgeNumber:0]; but APN message in notification center is not deleted. In this case can call following code to clear APN notification in notification center.

	[[UIApplication sharedApplication] setApplicationIconBadgeNumber:1];
	[[UIApplication sharedApplication] setApplicationIconBadgeNumber:0];

If there are still other messages, consider clearing local notification. ([[UIApplication sharedApplication] cancelAllLocalNotifications])


## How to Troubleshoot When "Not get deviceToken yet. Maybe: your certificate not configured APNs?..." Error Log Appears?

If above log appears, it means device token cannot be obtained for a period of time, then:

+ Confirm your app has configured apns permission. If apns permission is not configured, this error prompt should appear.
+ Confirm your app runs on iOS real device not simulator, and notification permission for corresponding app in notification center is not completely closed (at least one of alert/sound/badge permissions is open).
+ Confirm your network status. Connection with apple server is through tcp port 5223. Confirm whether corresponding port of your network is available. Can confirm this through following command:

		telnet 1-courier.push.apple.com 5223

+ Can breakpoint in following two functions in code to confirm device token acquisition status.

		- (void)application:(UIApplication *)application didRegisterForRemoteNotificationsWithDeviceToken:(NSData *)deviceToken;
		- (void)application:(UIApplication *)application didFailToRegisterForRemoteNotificationsWithError:(NSError *)error;


	If app runs into didFailToRegisterForRemoteNotificationsWithError, it means app's APNS permission problem or app runs on simulator, refer to [certificate setup documentation](ios_cer_guide).

	If app runs into didRegisterForRemoteNotificationsWithDeviceToken, it means running normally. Please confirm your code in this function has call to pass token to jpush:

		[JPUSHService registerDeviceToken:deviceToken];

+ If none of above two registerRemoteNotification functions entered, please confirm your code has function call to register and apply for apns:

		[JPUSHService registerForRemoteNotificationTypes:];
		
+ If above situations are all confirmed and have not entered any callback function in step 4, can judge that reason for unable to obtain token is device network connectivity issue with apple (note: a device only needs network interaction with apple to obtain token when has not applied for token before. Device that has already obtained token in某个environment can obtain token corresponding to that environment even without network (environments are divided into development/production)). In this case switching network can solve this problem in most cases.

+ If still have problems, please send results of above steps in email attachment form to JPush support email support@jiguang.cn, we will assist you in resolving this issue.


## Why Version Uploaded to appStore Cannot Receive Push?

+ Please confirm production certificate selected in xcode is consistent with bundleid of uploaded certificate;
+ If pushing on jpush website, please confirm whether production environment is selected for push object when creating new notification;
+ If v3 api push, please confirm whether apns_production parameter is used, and value is: true.


## iOS Platform Certificate Upload Always in Unverified Status

Reasons for certificate upload not passed are generally:

+ Wrong password;
+ Uploaded apns certificate environment inconsistent;
+ Certificate uploaded to console must be apns certificate. Non-apns certificate will bring errors. Other reasons may be developer certificate or private key exported from apns certificate

Please see error output content displayed after upload for details.



## Why Log Prints: you still need to add "remote-notification" to the list of your supported UIBackgroundModes in your Info.plist.
```
You've implemented -[ <UIApplicationDelegate\> application:didReceiveRemoteNotification:fetchCompletionHandler:], 
but you still need to add "remote-notification" to the list of your supported UIBackgroundModes in your Info.plist.
```

This is mainly to remind developers that if want to support UIBackgroundModes, need to enable Remote notifications. Specific operation can see: [iOS 7 Background Remote Notification](/jpush/client/iOS/ios_new_fetures#ios-7-background-remote-notification)


