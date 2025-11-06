# iOS SDK Integration Guide

## SDK Description

### Applicable Versions

This document matches SDK version: r2.1.5 and later.
[View recent updates](/jpush/jpush_changelog/updates_iOS) to learn about latest SDK updates.
Xcode 6 and above can use new version Push SDK, Xcode 5 environment needs to run old version SDK (1.7.4)
> Note: iOS SDK 4.9.0 and above versions need to use Xcode 14 and above versions, please pay attention to upgrading!

### Resource Files

#### JPUSH v5.0.1 and Above Versions
* Libs folder: Contains jpush-ios-x.x.x.xcframework, jcore-ios-x.x.x.xcframework (Please note: Simulator does not support APNs)
* Libs-noidfa folder: Contains static library file jcore-noidfa-ios-x.x.x.xcframework
* Libs-NotificationServiceExtension folder: Contains jpush-extension-ios-x.x.x.xcframework file, this directory is NotificationServiceExtension SDK, needs to be integrated when using APNs display statistics.
* JiguangDemo folder: Example

#### JPUSH v5.0.1 and Below Versions
* Libs folder: Contains header file JPUSHService.h, static library files jpush-ios-x.x.x.a, jcore-ios-x.x.x.a (Please note: Simulator does not support APNs) (v4.6.0 and v4.6.4 versions in addition to JPUSHService.h, jpush-ios-x.x.x.a, jcore-ios-x.x.x.a, also added three files JAdService.h, JPUSHService+inapp.h, JPUSHService+inapp.m)
* Libs-noidfa folder: Contains static library file jcore-noidfa-ios-x.x.x.a
* Libs-NotificationServiceExtension folder: Contains JPushNotificationExtensionService.h and jpush-extension-ios-x.x.x.a files, this directory is NotificationServiceExtension SDK, needs to be integrated when using APNs display statistics.
* JiguangDemo folder: Example


### DEMO Usage

Enter JiguangDemo directory, execute pod install command to install sdk, open JiguangDemo.xcworkspace to run.

```
JiguangDemo is a Demo assembled from multiple SDKs, managed using cocoapods. If manual integration is needed, please refer to [Manual Import] section.
```

## Create Application

- Create application on JPush management Portal, after successful creation AppKey is automatically generated to identify the application.

- Upload APNs certificate or configure Token Authentication on push settings iOS module. If not familiar with APNs certificate please refer to: [iOS Certificate Settings Guide](ios_cer_guide)

- Detailed illustrations see Quick Start》[Create Application](/jpush/quickstart/creat_app)

## Configure Project

### Import SDK

#### Option 1: Cocoapods Import

##### 1. Use Standard Version
```
pod 'JPush'	     // Required
pod 'JOperate'   // Optional, after integrating JiGuang Analytics SDK, can support behavior-triggered push messages, push conversion rate statistics, user behavior analysis and user tags and other functions
pod 'JCore'	     // Optional, can also be automatically obtained by pod 'JPush'

Note: If unable to import latest version, please execute pod repo update master command to upgrade local pod library, then pod 'JPush' again
```

##### 2. If need to install specific version use following method (taking JPush 4.8.0 version as example):
```
pod 'JCore', '3.2.3'	    //Optional, can also be automatically obtained by pod 'JPush'
pod 'JPush', '4.8.0'	    //Required
pod 'JOperate', '2.0.0'	  //Optional, after integrating JiGuang Analytics SDK, can support behavior-triggered push messages, push conversion rate statistics, user behavior analysis and user tags and other functions
```
> More functions and APIs of JiGuang Analytics SDK see [JiGuang Analytics SDK Integration Guide](https://docs.jiguang.cn/public_service/client/iOS/sdk_guide)

##### 3. Precautions

In case of no ads in App, still recommend developers use version that obtains IDFA, can refer to method mentioned in figure below to submit AppStore review. Of course, if developers don't want to use IDFA or worry about collecting IDFA without integrating any advertising services being rejected by Apple, we also prepared this no-IDFA version for developers to integrate.
Precautions:
- (1) Placing ads in App, obtaining IDFA can pass Apple review.
- (2) No ads in App, but due to previously placed specific ads, can refer to following checkboxes to pass Apple review.
![](https://img.jiguang.cn/docs/2021/jpush/client/image/cocoapods_intro.png)


#### Option 2: Manual Import

- Download [latest SDK](/jpush/resources) from JiGuang official website.
##### JPUSH v5.0.1 and Above Versions
- Unzip SDK package, in Xcode select "Add files to 'Your project name'...", add unzipped Libs subfolder (containing files jpush-ios-x.x.x.xcframework, jcore-ios-x.x.x.xcframework) to your project directory. If need to use noidfa version, replace jcore-ios-x.x.x.xcframework with jcore-noidfa-ios-x.x.x.xcframework file under Libs-noidfa.
##### JPUSH v5.0.1 and Below Versions
- Unzip SDK package, in Xcode select "Add files to 'Your project name'...", add unzipped Libs subfolder (containing files JPUSHService.h, jpush-ios-x.x.x.a, jcore-ios-x.x.x.a) (v4.6.0 and v4.6.4 versions contain JPUSHService.h, JAdService.h, JPUSHService+inapp.h, JPUSHService+inapp.m, jpush-ios-x.x.x.a, jcore-ios-x.x.x.a) to your project directory. If need to use noidfa version, replace jcore-ios-x.x.x.a with jcore-noidfa-ios-x.x.x.a file under Libs-noidfa.
- Add Framework
  - CFNetwork.framework
  - CoreFoundation.framework
  - CoreTelephony.framework
  - SystemConfiguration.framework
  - CoreGraphics.framework
  - Foundation.framework
  - UIKit.framework
  - Security.framework
  - libz.tbd (Xcode 7 and below versions is libz.dylib)
  - AdSupport.framework (Standard version needs, recommend adding, can also choose according to actual needs.)
  - UserNotifications.framework (Xcode 8 and above)
  - libresolv.tbd (JPush 2.2.0 and above versions need, Xcode 7 and below versions is libresolv.dylib)
  - WebKit.framework (JPush 3.3.0 and above versions need)
  - AppTrackingTransparency.framework(Xcode 12 and above, standard version needs, recommend adding, can also choose according to actual needs)
  - StoreKit.framework(JPush 3.3.6 and above versions need)

<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px; padding-bottom: 0;margin-bottom: 0;">	<p>Note:</p>
If integrating JPush 3.0.1 and above versions, and also integrating other JiGuang SDKs (such as: JMessage 3.0.0 and above versions)
<br>
1. Cocoapods import, recommend all update to latest online version, to avoid conflicts caused by inconsistent JCore versions.
<br>
2. Manual import, only need to keep one latest version of jcore-ios-x.x.x.xcframework (JPUSH v5.0.1 and below versions keep jcore-ios-x.x.x.a) static library file in project.
</div>

### Build Settings

If your project needs to support iOS systems below 7.0, please go to Build Settings to turn off bitCode option, otherwise will not compile normally.

- Set User Header Search Paths and Library Search Paths under Search Paths, for example if SDK folder (default is lib) is in same level directory as project file, then set both to "$(SRCROOT)/{static library folder name}".

### Capabilities

If using Xcode 8 and above environment for development, please enable Capabilities->Push Notifications option of Application Target, as shown in figure:
![](https://img.jiguang.cn/docs/2021/jpush/client/image/capabilities_intro.jpg)

If using Xcode 10 and above environment for development, please enable Capabilities-> Access WIFI Infomation option of Application Target.
![jpush_ios](https://img.jiguang.cn/docs/2021/jpush/client/image/Access_Wifi_Infortmation.jpg)

### Allow Xcode 7 to Support Http Transport Method

If you are using version 2.1.9 and above, no need to configure this step  
If using Xcode 7 or newer version, need to manually configure key and value in App project's plist to support http transport:

**Option 1: Configure by Domain**

- Add a Key in project's info.plist: NSAppTransportSecurity, type is dictionary type.
- Then add a NSExceptionDomains to it, type is dictionary type;
- Add domains that need to be supported to NSExceptionDomains. Where jpush.cn as Key, type is dictionary type.
- Each domain needs to set 2 properties: NSIncludesSubdomains, NSExceptionAllowsInsecureHTTPLoads.
  Both properties are Boolean type, values are YES, YES respectively.

As shown in figure:

![jpush_ios](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_http.png)

**Option 2: Global Configuration**

```
<key>NSAppTransportSecurity</key>
<dict>
	<key>NSAllowsArbitraryLoads</key>
	<true/>
</dict>
```

## Add Header File

Please add following code to location where AppDelegate.m imports header files.

```
// Import header file needed for JPush functionality
# import "JPUSHService.h"
// Header file needed to register APNs for iOS10
# ifdef NSFoundationVersionNumber_iOS_9_x_Max
# import <UserNotifications/UserNotifications.h>
# endif
// Header file needed to use idfa functionality (optional)
# import <AdSupport/AdSupport.h>
```

## Add Delegate

Add Delegate for AppDelegate.

Reference code:

```
@interface AppDelegate ()<JPUSHRegisterDelegate>

@end
```

## Add Initialization and Start Push Service Code

<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px; padding-bottom: 0;margin-bottom: 0;">	<p>Starting from version 2.1.0, API class name is JPUSHService, no longer using original APService.
</div>

### Add Initialize APNs Code

Please add following code to
-(BOOL)application:(UIApplication \*)application
didFinishLaunchingWithOptions:(NSDictionary \*)launchOptions

```
//Required
//notice: Version 3.0.0 and later registration can be written this way, can also continue using previous registration method
JPUSHRegisterEntity * entity = [[JPUSHRegisterEntity alloc] init];
entity.types = JPAuthorizationOptionAlert|JPAuthorizationOptionBadge|JPAuthorizationOptionSound|JPAuthorizationOptionProvidesAppNotificationSettings;
if ([[UIDevice currentDevice].systemVersion floatValue] >= 8.0) {
  // Can add custom categories
  // NSSet<UNNotificationCategory *> *categories for iOS10 or later
  // NSSet<UIUserNotificationCategory *> *categories for iOS8 and iOS9
}
[JPUSHService registerForRemoteNotificationConfig:entity delegate:self];
```

### Add Initialize JPush and Start Push Service Code

Please add following code to
-(BOOL)application:(UIApplication \*)application
didFinishLaunchingWithOptions:(NSDictionary \*)launchOptions

```
// Optional
// Get IDFA
// If need to use IDFA functionality please add this code and fill in corresponding value in advertisingIdentifier parameter of initialization method
  NSString *advertisingId;
  if (@available(iOS 14, *)) {
        [ATTrackingManager requestTrackingAuthorizationWithCompletionHandler:^(ATTrackingManagerAuthorizationStatus status) {
            if (status == ATTrackingManagerAuthorizationStatusAuthorized) {
                advertisingId = [[ASIdentifierManager sharedManager] advertisingIdentifier].UUIDString;
            }
        }];
    } else {
        // Use original method to access IDFA
        advertisingId = [[[ASIdentifierManager sharedManager] advertisingIdentifier] UUIDString];
    }

// Required
// init Push
// notice: New registration method added in SDK version 2.1.5, changed to can report IDFA, if not using IDFA directly pass nil
//After calling this API to initialize JiGuang Push service, will start JPush push service, will start collecting and reporting user personal information necessary for SDK business functions
[JPUSHService setupWithOption:launchOptions appKey:appKey
                      channel:channel
             apsForProduction:isProduction
        advertisingIdentifier:advertisingId];
```

##### Some Parameter Descriptions:

- appKey
  - Select application in JiGuang console, click "Settings" to get its appkey value. Please ensure appkey configured in application is consistent with appkey generated after creating application on JiGuang console.
- channel
  - Specifies download channel of application package, for convenience of channel statistics, specific value defined by yourself, such as: App Store.
- apsForProduction
  - New in version 1.3.1, used to identify APNs certificate environment used by current application.
  - 0 (default value) indicates using development certificate, 1 indicates using production certificate to publish application.
  - Note: Value of this field should be consistent with certificate environment configured in Code Signing of Build Settings.
- advertisingIdentifier
  - See [About IDFA](/jpush/client/iOS/ios_guide_new#about-idfa).

### Register APNs Success and Report DeviceToken

<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px; padding-bottom: 0;margin-bottom: 0;">	
<p>Warm tip:
	<br>
<p>	
For versions before JPush 3.0.9, must call this interface, can only log in to JiGuang and use notification and custom message functions after registering token.
	<br>
Starting from JPush 3.0.9 version, can also log in to JiGuang without calling this method. But cannot use APNs notification function, can only use JPush custom messages.
</div>

Please implement this callback method in AppDelegate.m and add code in callback method

```
- (void)application:(UIApplication *)application
didRegisterForRemoteNotificationsWithDeviceToken:(NSData *)deviceToken {

  /// Required - Register DeviceToken
  [JPUSHService registerDeviceToken:deviceToken];
}
```

### Implement Register APNs Failure Interface (Optional)

```
- (void)application:(UIApplication *)application didFailToRegisterForRemoteNotificationsWithError:(NSError *)error {
  //Optional
  NSLog(@"did Fail To Register For Remote Notifications With Error: %@", error);
}
```

### Add Handle APNs Notification Callback Method

Please implement this callback method in AppDelegate.m and add code in callback method

```
# pragma mark- JPUSHRegisterDelegate

// iOS 12 Support
- (void)jpushNotificationCenter:(UNUserNotificationCenter *)center openSettingsForNotification:(UNNotification *)notification{
  if (notification && [notification.request.trigger isKindOfClass:[UNPushNotificationTrigger class]]) {
    //Enter application directly from notification interface
  }else{
    //Enter application from notification settings interface
  }
}

// iOS 10 Support
- (void)jpushNotificationCenter:(UNUserNotificationCenter *)center willPresentNotification:(UNNotification *)notification withCompletionHandler:(void (^)(NSInteger))completionHandler {
  // Required
  NSDictionary * userInfo = notification.request.content.userInfo;
  if([notification.request.trigger isKindOfClass:[UNPushNotificationTrigger class]]) {
    [JPUSHService handleRemoteNotification:userInfo];
  }
  completionHandler(UNNotificationPresentationOptionAlert); // Need to execute this method, choose whether to alert user, can choose to set Badge, Sound, Alert three types
}

// iOS 10 Support
- (void)jpushNotificationCenter:(UNUserNotificationCenter *)center didReceiveNotificationResponse:(UNNotificationResponse *)response withCompletionHandler:(void (^)())completionHandler {
  // Required
  NSDictionary * userInfo = response.notification.request.content.userInfo;
  if([response.notification.request.trigger isKindOfClass:[UNPushNotificationTrigger class]]) {
    [JPUSHService handleRemoteNotification:userInfo];
  }
  completionHandler();	// System requires executing this method
}

- (void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo fetchCompletionHandler:(void (^)(UIBackgroundFetchResult))completionHandler {

  // Required, iOS 7 Support
  [JPUSHService handleRemoteNotification:userInfo];
  completionHandler(UIBackgroundFetchResultNewData);
}

- (void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo {

  // Required, For systems with less than or equal to iOS 6
  [JPUSHService handleRemoteNotification:userInfo];
}
```

### Add Handle JPush Custom Message Callback Method

If need to use JPush custom message function, please refer to [documentation](/jpush/client/iOS/ios_api#get-custom-message-push-content) to implement custom message processing callback method.

## Successful Run

Debug this project on real device, if console outputs following log then represents you have integrated successfully.

```
2016-08-19 17:12:12.745823 219b28[1443:286814]  | JPUSH | I - [JPUSHLogin]
----- login result -----
uid:5460310207
registrationID:171976fa8a8620a14a4
```

If encounter problems during debug run please refer to: [iOS SDK Debug Guide](ios_debug_guide)

## Advanced Features

### Get Registration ID Interaction Recommendation

Since all forms of JiGuang Push eventually convert to push to Registration ID, need to provide Registration ID when troubleshooting customer issues. To facilitate online customers accurately providing information and reduce communication costs, we recommend after completing SDK integration, display customer's Registration ID in UI that is relatively uncommonly used such as【About】,【Feedback】,【My】in App.

Example code:

```
[JPUSHService registrationIDCompletionHandler:^(int resCode, NSString *registrationID) {
    NSLog(@"resCode : %d,registrationID: %@",resCode,registrationID);
}];
```

Effect as shown in figure:

![](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_getrid.png)

### About IDFA

Starting from JPUSH v3.2.2 version, JiGuang provides idfa and noidfa two versions, JPUSH v3.2.6 and above versions provided by JCORE provide idfa and noidfa two versions, please pay attention to select version integration. idfa version is standard version, defaults to automatically collect IDFA data, noidfa version does not automatically collect. JiGuang recommends developers use idfa version. Of course, if developers don't want to use IDFA or worry about collecting IDFA without integrating any advertising services being rejected by Apple, we also prepared this no-IDFA version for developers to integrate, version integration methods:

- JPush 3.2.6 and above versions, if using JCore 2.1.4 and above versions, usage method as follows (taking JPush 4.8.0 version, JCore 3.2.3 version as example):
  ```
  pod 'JCore', '3.2.3-noidfa'	// Required
  pod 'JPush', '4.8.0'	// Required
  ```

- JPush 3.2.6 and above versions, if using JCore 2.1.2 and below versions, usage method as follows (taking JPush 3.2.6 version as example):
  ```
  pod 'JCore', '2.1.2'	// Required
  pod 'JPush', '3.2.6'	// Required
  ```
- JPush 3.2.2, 3.2.4 two versions, if using JCore 2.1.4 and above versions, usage method as follows (taking JPush 3.2.4 version as example):
  ```
  pod 'JCore', '2.1.4-noidfa'	// Required
  pod 'JPush', '3.2.4-noidfa'	// Required
  ```

- JPush 3.2.2, 3.2.4 two versions, if using JCore 2.1.2 and below versions, usage method as follows (taking JPush 3.2.4 version as example):
  ```
  pod 'JCore', '2.1.2'	// Required
  pod 'JPush', '3.2.4-noidfa'	// Required
  ```

```
On iOS14 need to request user permission, first need to configure "NSUserTrackingUsageDescription" and description text in Info.plist, then use requestTrackingAuthorizationWithCompletionHandler in ATTrackingManager in AppTrackingTransparency framework to request user permission, after user authorizes then access IDFA to obtain correct information.
```

r2.1.5 version adds an interface to upload IDFA string

     + (void)setupWithOption:(NSDictionary *)launchingOption
                      appKey:(NSString *)appKey
                     channel:(NSString *)channel
            apsForProduction:(BOOL)isProduction
       advertisingIdentifier:(NSString *)advertisingId;

If not using IDFA, can still use interface

    + (void)setupWithOption:(NSDictionary *)launchingOption
                      appKey:(NSString *)appKey
                     channel:(NSString *)channel
            apsForProduction:(BOOL)isProduction;

### JPush SDK Related Event Listening

Recommend developers add following types of notifications provided in API:

extern NSString \*const kJPFNetworkIsConnectingNotification; // Connecting

extern NSString \* const kJPFNetworkDidSetupNotification; // Establish connection

extern NSString \* const kJPFNetworkDidCloseNotification; // Close connection

extern NSString \* const kJPFNetworkDidRegisterNotification; // Register success

extern NSString \*const kJPFNetworkFailedRegisterNotification; //Register failed

extern NSString \* const kJPFNetworkDidLoginNotification; // Login success

<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px; padding-bottom: 0;margin-bottom: 0;">
<p>Warm tip:
  <br>
<p>Registration id needs to be obtained in method that adds registration kJPFNetworkDidLoginNotification notification, can also call [registrationIDCompletionHandler:] method, get through completionHandler
</div>

extern NSString \* const kJPFNetworkDidReceiveMessageNotification; // Receive custom message (non-APNs)

Among them, data passed by kJPFNetworkDidReceiveMessageNotification can be obtained through userInfo method in NSNotification, including title, content, extras information etc.

Please refer to documentation: [iOS SDK API](/jpush/client/iOS/ios_api)

### Notification Display Statistics

<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px; padding-bottom: 0;margin-bottom: 0;">
<p>Warm tip:
  <br>
<p>
iOS 10 new Notification Service Extension function, controlled by mutable-content field. 
	<br>
If using Web console, need to check "Optional settings" mutable-content option; if using RESTFul API need to set mutable-content field to true.
</div>

Starting from iOS JPush SDK 3.0.7 version, developers can use Notification Service Extension SDK to report display status of each APNs information.

**Usage Method:**

- Create a Service Extension service, details refer to [iOS 10 Service Extension](ios_new_fetures#ios-10-new-features).
- Cocoapods import
  ```
  pod 'JPushExtension'
  ```
- Call [jpushSetAppkey:] method to set your appkey, please note appkey here should be same as your JiGuang application's appkey.
- Call [jpushReceiveNotificationRequest:] method to report your apns message, complete display statistics; perform apns display in block callback of this method.

  ```
  # import "NotificationService.h"
  # import "JPushNotificationExtensionService.h"

  @implementation NotificationService

  - (void)didReceiveNotificationRequest:(UNNotificationRequest *)request withContentHandler:(void (^)(UNNotificationContent * _Nonnull))contentHandler {
  -
    [JPushNotificationExtensionService jpushSetAppkey:@"AppKey copied from JiGuang Portal application"];
    [JPushNotificationExtensionService jpushReceiveNotificationRequest:request with:^ {
      NSLog(@"apns upload success");
      contentHandler(request.content);
    }];

  }

  @end
  ```

## Voip Push

- After iOS 8 introduced a Voip push based on PushKit framework, can wake up APP when user's APP is killed and execute code.
- Voip does not distinguish development and production certificates, both Apple Push Notification service SSL (Sandbox & Production) and VoIP Services Certificate support Voip push

### Add PushKit.Framework Library

- Import PushKit.framework library in optional way
- Import header file #import &lt;PushKit/PushKit.h&gt;
- AppDelegate implement PKPushRegistryDelegate protocol

### Add Voip Permission

In Project-> Capabilities->Background Modes turn on Voice over IP option

### Code Implementation

- Implement Voip registration in didFinishLaunchingWithOptions method

  ```
  - (void)voipRegistration{
    dispatch_queue_t mainQueue = dispatch_get_main_queue();
    PKPushRegistry *voipRegistry = [[PKPushRegistry alloc] initWithQueue:mainQueue];
    voipRegistry.delegate = self;
    // Set the push type to VoIP
    voipRegistry.desiredPushTypes = [NSSet setWithObject:PKPushTypeVoIP];
  }
  ```

- Submit Token

  ```
  /// System returns VoipToken, report to JiGuang server
  - (void)pushRegistry:(PKPushRegistry *)registry didUpdatePushCredentials:(PKPushCredentials *)pushCredentials forType:(PKPushType)type{
      [JPUSHService registerVoipToken:pushCredentials.token];
  }
  ```

- Receive Voip push, call receipt interface, user statistics Voip delivery.

  ```
  - (void)pushRegistry:(PKPushRegistry *)registry didReceiveIncomingPushWithPayload:(PKPushPayload *)payload forType:(PKPushType)type{
    // Submit receipt to JiGuang server
    [JPUSHService handleVoipNotification:payload.dictionaryPayload];
  }

  - (void)pushRegistry:(PKPushRegistry *)registry didReceiveIncomingPushWithPayload:(PKPushPayload *)payload forType:(PKPushType)type withCompletionHandler:(void(^)(void))completion{
    // Submit receipt to JiGuang server
    [JPUSHService handleVoipNotification:payload.dictionaryPayload];
  }
  ```



## LiveActivity

- iOS 16.1 introduced a new feature LiveActivity (Real-time activities). Real-time activities display on lock screen interface, can help users get real-time updates on various things directly from lock screen.
- Use ActivityKit framework in main project to start, update, end real-time activities. Use SwiftUI and WidgetKit in widget extension to create Live Activity interface.
- Update, end real-time activities can not only use ActivityKit to implement. Can also use remote push to implement.
- LiveActivity remote push update function does not support p12 certificate. Requires user to configure p8 certificate.

- Below introduces how to support real-time activities in project. If you have already implemented, please focus on "Submit Token" module below.

### Add ActivityKit.Framework Library

- Main project import ActivityKit.Framework library in optional way

  ![](https://docs.jiguang.cn/jpush/client/iOS/assets/2.png)

- Import header file import ActivityKit

### Configure Project to Support LiveActivity 

- Add a key-value pair in main project's Info.plist file, key is NSSupportsLiveActivities, value is YES;

  ![](https://docs.jiguang.cn/jpush/client/iOS/assets/3.png)

- Create new Widget Extension, if project already has it, skip this step.
  
  ![](https://docs.jiguang.cn/jpush/client/iOS/assets/1-1.png)

  ![](https://docs.jiguang.cn/jpush/client/iOS/assets/1-2.png)

### Code Implementation

- Create a new swift file in main project code, define a set of ActivityAttributes and Activity.ContentState in it;
  
  Following code is example code, please write according to your own business.
  ContentState contains data that can be dynamically updated, when pushing LiveActivity notification through JiGuang, dynamically updated parameter names and types must correspond with those configured in ContentState. Otherwise will not update successfully.
  
  ```
  import ActivityKit

  @available(iOS 16.1, *)
  struct JGLAAttributes: ActivityAttributes {
      public typealias JGLAStatus = ContentState
      // ContentState contains data that can be dynamically updated.
      public struct ContentState: Codable, Hashable {
        var eventStr: String // Event name
        var eventTime: Int // Event time
      }
      // Following is static data, cannot be changed.
      var name: String // Display name
      var number: Int  // Number
  }
  ```

- Create real-time activity interface in Widget Extension.

  Create Widget and return an ActivityConfiguration.
  Following is example code, please write specific UI according to your own business.
   
  ```
  import ActivityKit
  import WidgetKit
  import SwiftUI
  @available(iOS 16.1, *)
  struct PizzaDeliveryActivityWidget: Widget {
    var body: some WidgetConfiguration {
      ActivityConfiguration(for: JGLAAttributes.self) { context in
        // Create the view that appears on the Lock Screen and as a
        // banner on the Home Screen of devices that don't support the
        // Dynamic Island.
        // Lock screen interface style. On devices that don't support Dynamic Island, if data updates, will prompt following interface in banner style on home screen.
        LockScreenLiveActivityView(context: context)
      } dynamicIsland: { context in
        // Following is Dynamic Island style
        DynamicIsland {
          // Create the expanded view.
          DynamicIslandExpandedRegion(.leading) {
            Text("L")
          }
          DynamicIslandExpandedRegion(.trailing) {
            Text("T")
          }
          DynamicIslandExpandedRegion(.center) {
            Text("C")
          }
          DynamicIslandExpandedRegion(.bottom) {
            Text("B")
          }
        } compactLeading: {
          // Create the compact leading view.
          Text("CL")
        } compactTrailing: {
          // Create the compact trailing view.
          Text("CT")
        } minimal: {
          // Create the minimal view.
          Text("M")
        }
        .keylineTint(.white)
      }
    }
  }
  // Lock screen interface style
  @available(iOS 16.1, *)
  struct LockScreenLiveActivityView: View {
    let context: ActivityViewContext<JGLAAttributes>
    
    var body: some View {
      VStack {
        Spacer()
        Text("JIGUANG: \(context.attributes.name)-\(context.attributes.number)")
        Spacer()
        HStack {
          Spacer()
          Text("eventStr: \(context.state.eventStr) , eventTime: \(context.state.eventTime)")
          Spacer()
        }
        Spacer()
      }
      .activitySystemActionForegroundColor(.indigo)
      .activityBackgroundTint(.cyan)
    }
  }

  ```
    
  //If your app supports both widgets and real-time activities. Please use WidgetBundle.
    
  ```
  import WidgetKit
  import SwiftUI
  @main
  struct DemoWidgetServiceBundle: WidgetBundle {
    var body: some Widget {
    DemoWidgetService()
      if #available(iOS 16.1, *) {
        PizzaDeliveryActivityWidget()
      }
    }
  }
  ```
   
- Start real-time activity

  After successful start, will display real-time activity on lock screen interface.

  ```
  // Initial state
        let initialContentState = JGLAAttributes.ContentState(eventStr: "begin", eventTime: 1)
        let activityAttributes = JGLAAttributes(name: "LiveActivity", number: "1")
        do {
          // Create Activity
          let jgActivity = try Activity.request(attributes: activityAttributes, contentState: initialContentState, pushType:PushType.token) 
          print("Requested a Live Activity \(String(describing: jgActivity.id)).")
        } catch (let error) {
          print("Error requesting Live Activity \(error.localizedDescription).")
        }

  ``` 

- Submit Token

  After successfully starting real-time activity, get system-returned real-time activity PushToken through pushTokenUpdates method.
  Call JiGuang's registerLiveActivity:pushToken:completion:seq api to report to JiGuang server.
  While reporting pushToken, need to report the identifier of this real-time activity to JiGuang server together. Need to use this identifier when pushing real-time activity through JiGuang. JiGuang server confirms push target according to this identifier. Please customize this real-time activity identifier, suggest can be unique.
  
  <div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px; padding-bottom: 0;margin-bottom: 0;">    <p>Note:</p>
  ActivityKit is swift language framework, and does not support direct oc call, when using this framework api, please call in swift file. Since JPush SDK is OC language, involves swift calling OC, need to create bridging file.
  And import in bridging file:
  <br>
  #import "JPUSHService.h"
  <br>
  </div>

  After successful reporting, can use real-time activity identifier to push updates.

  ```
  // System returns LiveActivity PushToken, report to JiGuang server
  for await pushtoken in jgActivity.pushTokenUpdates {
              let liveactivityId = "LiveActivity-01"
              // Register liveactivity with JiGuang, push notifications through liveactivityId on push platform to update
              JPUSHService.registerLiveActivity(liveactivityId, pushToken: pushtoken, completion: { code, liveactivityId, token, seq in
                print("registerLiveActivity liveactivityId:\(String(describing: liveactivityId)) token: \(pushtokenstr) result:\(code) seq:\(seq)")
              }, seq: seq())
            }
  ```

  When real-time activity ends, also call this interface to inform JiGuang server that this real-time activity has ended. pushToken parameter pass nil.

  ```
  Task {
            for await stateUpdate in jgActivity.activityStateUpdates {
              if stateUpdate == .dismissed || stateUpdate == .ended {
                // When liveactivity ends, register with JiGuang to clear pushToken
                JPUSHService.registerLiveActivity(liveactivityId, pushToken: nil, completion: { code, liveActivityId, token, seq in
                  print("registerLiveActivity liveactivityId:\(String(describing: liveActivityId)) token: nil result:\(code) seq:\(seq)")
                }, seq: seq());
              }
            }
          }
  ```
  
- Starting from iOS17.2, Apple allows using push to start a liveactivity, this operation depends on pushToStartToken.
Listen to pushToStartTokenUpdates: function to get changes of liveactivity's pushToStartToken, and report it to JiGuang server.

pushToStartToken may not have callback when App first starts. Need to create a LiveActivity locally first to trigger pushToStartToken callback. After that, starting App will trigger pushToStartToken callback.

```
 Task {
      if #available(iOS 17.2, *) {
        var beforeToken = "";
        for await pushtoken in Activity<JGLAAttributes>.pushToStartTokenUpdates {
          let pushtokenstr = pushtoken.map { String(format: "%02.2hhx", arguments: [$0]) }.joined()
          // Suggest doing deduplication processing here, because callback here may have multiple times, and value has not changed.
          if (beforeToken == pushtokenstr) {
            return
          }
          beforeToken = pushtokenstr
          
          // Report pushToStartToken to JiGuang server
          JPUSHService.registerLiveActivity("JGLAAttributes", pushToStartToken: pushtoken, completion: { code, alias, token, seq in
            print("register JGLAAttributes pushToStartToken result: \(pushtokenstr) result:\(code) seq:\(seq)")
          }, seq: seq())
          
        }
      } else {
        // Fallback on earlier versions
      }
    }
```

More functions can view demo.




## Technical Support

1. When problems occur:

- Please carefully read [iOS FAQ](../iOS/ios_faq/) documentation, check if there are omissions.
- You can go to JiGuang community to search similar problems
- Send email to our support [support&#64;jiguang.cn][4]

2. To solve problems faster, when seeking help, please provide following information:

- Product you need to consult is JPush, whether also using other JiGuang products
- What API you are calling, parameters passed, complete error information, time point when exception appeared
- If cannot receive messages, provide application's Appkey, message's Message ID, device's registration ID information
- If SDK problem please provide corresponding SDK version and complete log records, log information please upload TXT file
- Device with exception is iOS, list specific model and system
