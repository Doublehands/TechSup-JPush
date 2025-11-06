# iOS Quick Integration

This document aims to guide users to quickly integrate push services. For detailed integration steps, please refer to [SDK Integration Guide](/jpush/client/iOS/ios_guide_new).

## Add Project Configuration

### Import Method

1. It is recommended to use Cocoapods import method to select the latest version for integration

```
pod 'JCore' // Optional, can also be automatically obtained by pod 'JPush'
pod 'JPush' // Required

Note: If you cannot import the latest version, please execute the command pod repo update master to upgrade the pod library on your local machine, then pod 'JPush' again
```

2. If you need to install a specific version, use the following method (using JPush 4.8.0 version as an example):

```
pod 'JCore', '3.2.3'    // Optional, can also be automatically obtained by pod 'JPush'
pod 'JPush', '4.8.0'    // Required
```

### Notes

- App review notes for Apple App Store, [view solutions](/jpush/client/iOS/ios_guide_new#导入-sdk).
- App choose to use version without IDFA, [view solutions](/jpush/client/iOS/ios_guide_new#导入-sdk).
- For manual integration, [view integration tutorial](/jpush/client/iOS/ios_guide_new#导入-sdk/).

## Initialize Push Service

### Global Configuration

```
<key>NSAppTransportSecurity</key>
  <dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
  </dict>
```

### Add Header Files

Please add the following code to the header file reference location in AppDelegate.m.

```
// Import header files required for JPush functionality
#import "JPUSHService.h"
#import <UserNotifications/UserNotifications.h>
```

### Add Delegate

Add Delegate for AppDelegate, reference code:

```
@interface AppDelegate ()<JPUSHRegisterDelegate>

@end
```

### Add Initialization Code

#### Add APNs Initialization Code

```
Please add the following code to
-(BOOL)application:(UIApplication *)application
didFinishLaunchingWithOptions:(NSDictionary *)launchOptions{

  //【Register Notification】Notification callback delegate (optional)
	JPUSHRegisterEntity * entity = [[JPUSHRegisterEntity alloc] init];
  entity.types = JPAuthorizationOptionAlert|JPAuthorizationOptionBadge|JPAuthorizationOptionSound|JPAuthorizationOptionProvidesAppNotificationSettings;
  [JPUSHService registerForRemoteNotificationConfig:entity delegate:self];
}

Please add the following code to
- (void)application:(UIApplication)application
didRegisterForRemoteNotificationsWithDeviceToken:(NSData)deviceToken {

    //sdk register DeviceToken
    [JPUSHService registerDeviceToken:deviceToken];

}
```

#### Add JPush Initialization Code

```
Please add the following code to

-(BOOL)application:(UIApplication *)application

didFinishLaunchingWithOptions:(NSDictionary *)launchOptions{

  //【Initialize sdk】
  // notice: New registration method added in version 2.1.5, changed to report IDFA. If not using IDFA, pass nil directly
  [JPUSHService setupWithOption:launchOptions appKey:appKey
                        channel:channel
               apsForProduction:isProduction
          advertisingIdentifier:advertisingId];

}
```

##### Parameter Description:

- appKey
  - Select the application in the JiGuang Console, click "Settings" to get its appkey value. Please ensure that the appkey configured in the application is consistent with the appkey generated after creating the application on the JiGuang Console.
- channel
  - Specifies the download channel of the application package. For convenience of channel statistics, the specific value is defined by yourself, such as: App Store.
- apsForProduction
  - New in version 1.3.1, used to identify the APNs certificate environment used by the current application.
  - 0 (default value) means development certificate is used, 1 means production certificate is used to publish the application.
  - Note: The value of this field should be consistent with the certificate environment configured in Build Settings' Code Signing.
- advertisingIdentifier
  - See [About IDFA](/jpush/client/iOS/ios_guide_new#添加初始化-jpush-代码) for details.

## Verify Push Results

- After integration is complete, debug the project on a real device. If the following log is output in the console, it means you have successfully integrated.

```
2022-01-10 12:05:38.914868+0800 PushTest[329:9045]  | JIGUANG | I - [JIGUANGTcpEventController]
----- register result -----
uid: 58446934317
registrationID:1517bfd3f70cc645a1c
```

- Get the registrationID from the log and [create a push](/jpush/quickstart/creat_push) in the JiGuang Console to experience the notification push service.
- After the push is completed, you can view detailed data such as push status, push channel, and delivery rate in [Push History](/jpush/quickstart/push_record).
