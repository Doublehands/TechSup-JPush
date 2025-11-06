# iOS New Features Update Summary

## iOS 16 New Features
### Notification Style

Notification view on lock screen: You can choose to view notifications on lock screen in expanded list, stack or count view. Pinch with fingers to change layout when notifications display.

Notification animation: Notifications and notification summaries scroll out from bottom of lock screen, easy to view at a glance.

New look of notifications: Notifications use bold text and images, visual presentation is intuitive and eye-catching.


### Focus Mode Filter Criteria

When setting Focus mode, you can add filter criteria for App notifications, only notifications that meet filter criteria can be displayed.
Developers use AppIntents framework to let App support Focus mode filter criteria.

UNMutableNotificationContent class adds following property to set Focus mode filter criteria.
In Focus mode, only notifications matching filter criteria field will be displayed.

```
@property (NS_NONATOMIC_IOSONLY, readwrite, copy, nullable) NSString *filterCriteria API_AVAILABLE(macos(13.0), ios(16.0), watchos(9.0)); // default nil
```

Remote push notifications also support this field:

![](https://docs.jiguang.cn/jpush/client/iOS/assets/4.png)


### LiveActivity

LiveActivity is a function launched in iOS16.1.

With ActivityKit framework, you can start Live Activity to see real-time updated content from your application on Dynamic Island and lock screen. For example, sports application allows users to start Live Activity, during game can see information updates at a glance through Live Activity.

On lock screen, your Live Activity displays at bottom of screen. On devices supporting Dynamic Island, Live Activity also appears in Dynamic Island.

In your application, use ActivityKit to configure, start, update and end Live Activity, and use SwiftUI and WidgetKit widget extensions to create user interface for your Live Activity. This makes Live Activity presentation code similar to widget code and supports code sharing between your widgets and Live Activity.

However, compared to widgets, unlike widgets using timeline mechanism for updates, Live Activity receives updated data from your application using ActivityKit, or receives updates through remote push notifications.

![](https://docs.jiguang.cn/jpush/client/iOS/assets/5.png)

In addition, note that:
Apple has quantity limits on LiveActivity push notifications sent per hour. If you have frequent updates to LiveActivity push notifications needs, need to add NSSupportsLiveActivitiesFrequentUpdates entry in info.plist file and set its boolean value to YES (for more information, please refer to [iOS LiveActivity](https://developer.apple.com/documentation/activitykit/updating-and-ending-your-live-activity-with-activitykit-push-notifications)).


## iOS 15 New Features

iOS 15 new features include: mainly classified notifications, that is parameter interruptionLevel, achieving different response effects by setting different levels for notifications.

Reference API field: [interruption-level](https://docs.jiguang.cn/jpush/server/push/rest_api_v3_push#ios)

## iOS 14 New Features
iOS 14 new features mainly include APP Clip, clipboard and privacy protection new features, no notification related new features.
## iOS 13 New Features
iOS 13 new features mainly include Dark Mode, Swift UI new features, no notification related new features.
## iOS 12 New Features
### Push Grouping
In iOS 12, same type of notifications will be combined into one notification group, users can expand group by clicking notification group to see all notifications in group    
![jpush_ios](https://img.jiguang.cn/docs/2021/jpush/client/image/ios12_groupednotifications1.png)

Notification grouping uses two grouping methods: Automatic grouping and Thread identifier. Developers don't need to do extra operations for automatic grouping, system will group push according to App's bundleId. If need more detailed grouping of notifications, need to use Thread identifier.    
![jpush_ios](https://img.jiguang.cn/docs/2021/jpush/client/image/ios12_groupednotifications2.png)     
![jpush_ios](https://img.jiguang.cn/docs/2021/jpush/client/image/ios12_groupednotifications3.png) 
Users can set grouping (automatic, by app, off)

Thread identifier property already existed in iOS10, but grouping function was truly implemented in iOS12.

```
// The unique identifier for the thread or conversation related to this notification request. It will be used to visually group notifications together.
@property (NS_NONATOMIC_IOSONLY, copy) NSString *threadIdentifier __TVOS_PROHIBITED;

```

### Summary Format Setting
After notifications are automatically grouped, there will be a message summary at bottom. Default format is: There are n more notifications. This format can be customized.
First method: Format customization through UNNotificationCategory

```
+ (instancetype)categoryWithIdentifier:(NSString *)identifier
                               actions:(NSArray<UNNotificationAction *> *)actions
                     intentIdentifiers:(NSArray<NSString *> *)intentIdentifiers
         hiddenPreviewsBodyPlaceholder:(nullable NSString *)hiddenPreviewsBodyPlaceholder
                 categorySummaryFormat:(nullable NSString *)categorySummaryFormat
                               options:(UNNotificationCategoryOptions)options __IOS_AVAILABLE(12.0) __WATCHOS_PROHIBITED;

```

Second method: Customization through UNNotificationContent

```
/// The argument to be inserted in the summary for this notification.
@property (NS_NONATOMIC_IOSONLY, readonly, copy) NSString *summaryArgument __IOS_AVAILABLE(12.0) __WATCHOS_PROHIBITED __TVOS_PROHIBITED;

/// A number that indicates how many items in the summary are represented in the summary.
/// For example if a podcast app sends one notification for 3 new episodes in a show,
/// the argument should be the name of the show and the count should be 3.
/// Default is 1 and cannot be 0.
@property (NS_NONATOMIC_IOSONLY, readonly, assign) NSUInteger summaryArgumentCount __IOS_AVAILABLE(12.0) __WATCHOS_PROHIBITED __TVOS_PROHIBITED;

```

### Notification Management
Apple added a "Manage" button for messages, swipe message left to appear.    
![jpush_ios](https://img.jiguang.cn/docs/2021/jpush/client/image/ios12_groupednotifications4.png) 

### Provisional Authorization
Provisional authorization mainly manifests as two buttons when push message comes, actively letting users choose themselves    
![jpush_ios](https://img.jiguang.cn/docs/2021/jpush/client/image/ios12_groupednotifications5.png) 

### Critical Alerts
For situations like home security, health, public safety. This message requires user must take action. Simplest scenario is having camera installed at home, when we go to work, if someone is at home, camera will push message to us. This type of notification needs to apply for special certificate.

![jpush_ios](https://img.jiguang.cn/docs/2021/jpush/client/image/ios12_groupednotifications6.png) 


## iOS 10 New Features

### Description
iOS 10 added a large number of notification related new features, details refer to JiGuang official Blog.  
Please jump to: [iOS 10 New Features](https://community.jiguang.cn/article/464837)

## iOS 10 Service Extension

### Description
iOS 10 added Service Extension  
Official description diagram as follows  
![jpush_ios](https://img.jiguang.cn/docs/2021/jpush/client/image/ios10_service_extension.png)  
This means before APNs reaches our device, will go through another layer of Extension service that users can set independently for processing, adding diversity to APNs.

### Usage Method
Service Extension is easy to get started with, first we need to create a Service Extension service, as shown in figure  
![jpush_ios](https://img.jiguang.cn/docs/2021/jpush/client/image/create_service_extension.png)  

Then need to note several points here

+ Service Extension's Bundle Identifier cannot be same as Main Target's (that is your own App Target) Bundle Identifier, otherwise will report BundleID duplication error.
+ Service Extension's Bundle Identifier needs to be in Main Target's namespace, for example if Main Target's BundleID is io.jpush.xxx, then Service Extension's BundleID should be in format like io.jpush.xxx.yyy. If don't do this, you may encounter an error.

So now your Service Extension service has been successfully created, at this time you have successfully used Service Extension, but seems we haven't done any operations on it yet, look at your project, you got a class, this class contains two methods.

+ didReceiveNotificationRequest:(UNNotificationRequest \*)request withContentHandler:(void (^)(UNNotificationContent *contentToDeliver))contentHandler
+ serviceExtensionTimeWillExpire

Let's look at official explanation of first method: Call contentHandler with the modified notification content to deliver. If the handler is not called before the service's time expires then the unmodified notification will be delivered.
Simple explanation, when APNs comes, this method will be called, at this time you can process pushed content, then use contentHandler to complete this processing. But if time is too long, APNs will be displayed as is.
That is to say, we can process our notifications in this method, personalized display to users.
Second method is remedy for first method. Second method will callback before expiration, at this time you can do some emergency processing on your APNs message.


## iOS 9 Integration

### iOS 9 Changes Affecting SDK:

+ Added bitCode encoding format, when SDK does not support bitCode, users cannot enable bitCode option during integration.
	+ Phenomenon: User cannot compile after integrating SDK, error log contains bitCode related error information
+ Uses https connection by default, if request is http, need to manually configure plist to support http service, currently all our server requests use http service.
	+ Phenomenon: After user integrates SDK, all JPush related http services show connection error or connection timeout, may be this problem.

### bitCode Solution

+ JPush iOS SDK v1.8.7 and above versions already support iOS 9 new feature bitCode. JMessage iOS SDK v2.0.0 and above versions support bitCode.

### Https Solution

JPush 2.1.9 and above versions do not need to configure this step 

+ User needs to actively add NSAppTransportSecurity type Dictionary in current project's Info.plist.
+ Add NSAllowsArbitraryLoads type Boolean under NSAppTransportSecurity, set value to YES


## iOS 9 UIUserNotificationActionBehaviorTextInput

### Supported Versions
Starting from v1.8.0 version

1. Biggest change in iOS 9 push aspect is modification of push Category type, on basis of original push categories, added text Action type, purpose of this parameter is to register matters for quick text input through notifications.
2. These categories are composed of a series of UIUserNotificationCategory. Each UIUserNotificationCategory object allows adding a group of UIMutableUserNotificationAction type parameters to add items on notification bar. Now iOS9 added Text input type (UIUserNotificationActionBehaviorTextInput) to original UIMutableUserNotificationAction type, set through behavior (iOS9 only property).
3. iOS9 uses two new callback methods to handle button click events:

```
- (void)application:(UIApplication *)application handleActionWithIdentifier:(nullableNSString *)identifier forLocalNotification:(UILocalNotification *)notification withResponseInfo:(NSDictionary *)responseInfo completionHandler:(void(^)())completionHandler NS_AVAILABLE_IOS(9_0)

- (void)application:(UIApplication *)application handleActionWithIdentifier:(nullableNSString *)identifier forRemoteNotification:(NSDictionary *)userInfo withResponseInfo:(NSDictionary *)responseInfo completionHandler:(void(^)())completionHandler NS_AVAILABLE_IOS(9_0)

```

**Description**:

+ When Action is UIUserNotificationActionBehaviorTextInput, need to get input text content through UIUserNotificationActionResponseTypedTextKey of responseInfo, UIUserNotificationTextInputActionButtonTitleKey gets clicked button type.

+ When Action is UIUserNotificationActionBehaviorDefault, responseInfo is nil, distinguish clicked buttons through identifier to do processing. 

### Client Settings
**Set notifications with quick reply content**

```
# ifdef __IPHONE_9_0 
 UIMutableUserNotificationAction *replyAction = [[UIMutableUserNotificationAction alloc]init];
 replyAction.title = @"Reply";
 replyAction.identifier = @"comment-reply";
 replyAction.activationMode = UIUserNotificationActivationModeBackground;
 replyAction.behavior = UIUserNotificationActionBehaviorTextInput;
  
 UIMutableUserNotificationCategory *category = [[UIMutableUserNotificationCategory alloc]init];
 category.identifier = @"reply";
 [category setActions:@[replyAction] forContext:UIUserNotificationActionContextDefault];
# endif
```

**Use callback function**

```
- (void)application:(UIApplication *)application handleActionWithIdentifier:(nullable NSString *)identifier forRemoteNotification:(NSDictionary *)userInfo withResponseInfo:(NSDictionary *)responseInfo completionHandler:(void(^)())completionHandler NS_AVAILABLE_IOS(9_0) {if ([identifier isEqualToString:@"comment-reply"]) {NSString *response = responseInfo[UIUserNotificationActionResponseTypedTextKey];
 // Process input text
 }
 completionHandler();}
```

### Server Settings

Server side payload format: aps adds category field, when this field matches client UIMutableUserNotificationCategory's identifier, triggers set actions and button display.

```
payload example:
{"aps":{"alert":"example", "sound":"default", "badge": 1, "category":"reply"}}
```

## iOS 8 UILocalNotification


iOS 8 UILocalNotification added three parameters: region, regionTriggersOnce, category.

+ region: Used to control trigger notification when user enters or leaves a geographic location. To use this function, user needs to have CoreLocation "when-in-use" permission.
+ regionTriggersOnce(BOOL): When YES, notification will only trigger once, when NO, notification will trigger every time when entering or leaving.
+ category: If localNotification is registered through +[UIUserNotificationSettings settingsForUserNotificationTypes:userNotificationActionSettings:], can get registered category of this notification through this category.

### Client Settings

#### Using UILocalNotification

```
// set localNotification
  CLLocationCoordinate2D coordinate2D;
  coordinate2D.latitude = 100.0;
  coordinate2D.longitude = 100.0;
  CLRegion *currentRegion =
      [[CLCircularRegion alloc] initWithCenter:coordinate2D
                                        radius:CLLocationDistanceMax
                                    identifier:@"test"];
 
  [APService setLocalNotification:[NSDate dateWithTimeIntervalSinceNow:120]
                        alertBody:@"test ios8 notification"
                            badge:0
                      alertAction:@"Cancel"
                    identifierKey:@"1"
                         userInfo:nil
                        soundName:nil
                           region:currentRegion
               regionTriggersOnce:YES
                         category:@"test"];
```
</br>


## iOS 8 UIUserNotificationSettings

### Supported Versions
Starting from v1.8.0 version.

+ Biggest change in iOS 8 push aspect is modification of push registration interface, on basis of original push type, added categories parameter, purpose of this parameter is to register a group of button events associated with notifications.
+ These categories are composed of a series of UIUserNotificationCategory. Each UIUserNotificationCategory object contains information your app uses to respond to local or remote notifications. Each object's title is displayed as each button's title on notification to users. When user clicks某个button, system will call application's callback function [application:handleActionWithIdentifier:forRemoteNotification:completionHandler:](https://developer.apple.com/library/prerelease/ios/documentation/UIKit/Reference/UIApplicationDelegate_Protocol/index.html#//apple_ref/occ/intfm/UIApplicationDelegate/application:handleActionWithIdentifier:forRemoteNotification:completionHandler:) or [application:handleActionWithIdentifier:forLocalNotification:completionHandler:](https://developer.apple.com/library/prerelease/ios/documentation/UIKit/Reference/UIApplicationDelegate_Protocol/index.html#//apple_ref/occ/intfm/UIApplicationDelegate/application:handleActionWithIdentifier:forLocalNotification:completionHandler:).

### Client Settings

#### Using UIUserNotificationCategory

```
if ([[UIDevice currentDevice].systemVersion floatValue] >= 8.0) {NSMutableSet *categories = [NSMutableSet set];
 
 UIMutableUserNotificationCategory *category = [[UIMutableUserNotificationCategory alloc] init];
 
 category.identifier = @"identifier";
 
 UIMutableUserNotificationAction *action = [[UIMutableUserNotificationAction alloc] init];
 
 action.identifier = @"test2";
 
 action.title = @"test";
 
 action.activationMode = UIUserNotificationActivationModeBackground;
 
 action.authenticationRequired = YES;
 
 //YES displays red, NO displays blue
 action.destructive = NO;
 
 NSArray *actions = @[action];
 
 [category setActions:actions forContext:UIUserNotificationActionContextMinimal];
 
 [categories addObject:category];
}
```

#### Using UIUserNotificationType

```
if ([[UIDevice currentDevice].systemVersion floatValue] >= 8.0) {[APService registerForRemoteNotificationTypes:(UIUserNotificationTypeBadge | UIUserNotificationTypeSound | UIUserNotificationTypeAlert)                      categories:categories];
}else{[APService registerForRemoteNotificationTypes:(UIUserNotificationTypeBadge | UIUserNotificationTypeSound | UIUserNotificationTypeAlert)                      categories:nil];
}
```

#### Using Callback Function

```
// Called when your app has been activated by the user selecting an action from
// a remote notification.
// A nil action identifier indicates the default action.
// You should call the completion handler as soon as you've finished handling
// the action.
- (void)application:(UIApplication *)application handleActionWithIdentifier:(NSString *)identifier forRemoteNotification:(NSDictionary *)userInfo
  completionHandler:(void (^)())completionHandler {}
```

### Server Settings

Server side payload format: aps adds category field, when this field matches client UIMutableUserNotificationCategory's identifier, triggers set actions and button display.

```
payload example:
{"aps":{"alert":"example", "sound":"default", "badge": 1, "category":"identifier"}}

```

## iOS 7 Background Remote Notification


Biggest change in iOS 7 push aspect is allowing application to run a piece of code in background state after receiving notification, can be used to get content updates from server. Function usage scenarios: (multimedia) chat, Email updates, notification-based subscription content synchronization functions, improving end-user experience.

Comparison of Remote Notifications with previous versions can be seen at a glance by referring to following two Apple official images.

![jpush_ios](https://img.jiguang.cn/docs/2021/jpush/client/image/iOS6_push.jpg)

![jpush_ios](https://img.jiguang.cn/docs/2021/jpush/client/image/iOS7.png)

If only carrying content-available: 1 without carrying any badge, sound and message content parameters, can perform content updates without disturbing users, which is "Silent Remote Notifications".

![jpush_ios](https://img.jiguang.cn/docs/2021/jpush/client/image/silent.png)


### Client Settings

#### Enable Remote notifications

Need to modify application's Capabilities in Xcode to enable Remote notifications, please refer to figure:

![](https://img.jiguang.cn/docs/2021/jpush/client/image/Snip20131119_1.png)

#### Modify Notification Handler Function

After registering Background Modes -> Remote notifications, notification handler function all switch to following function, background push code is also called in this function.

	- (void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo fetchCompletionHandler:(void (^)(UIBackgroundFetchResult))completionHandler;

### Server Push Settings

Pushing message carrying content-available: 1 is necessary parameter for Background running, if not carrying this field then same as normal push before iOS7 version.

#### Using Web Portal Push

Select corresponding parameters in "Optional Settings".

![](https://img.jiguang.cn/docs/2021/jpush/client/image/push.png)

#### Using API Push

Just need to attach content-available":true field in ios of [Push API v3](/jpush/server/push/rest_api_v3_push#ios)

### Limitations and Notes

+ "Silent Remote Notifications" has certain frequency control under Apple's limitations, but specific frequency not detailed. So not all "Silent Remote Notifications" can reach client to trigger function as expected.
+ Runtime window provided to application under "Background" is limited, if need to download larger files please refer to Apple's NSURLSession introduction.
+ Premise of "Background Remote Notification" is that client needs to be in Background or Suspended state, if user kills application from background through App Switcher, application will not wake up to process background code.

For more detailed information please refer to Apple's official iOS development documentation.


