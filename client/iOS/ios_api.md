# iOS SDK API Guide

## Tags and Alias API (iOS)

### Function Description

<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px; padding-bottom: 0;margin-bottom: 0;">
<p>Warm reminder, please pay attention to handling call back results when setting tags and aliases.</p>
<p>Only when call back return value is 0 is setting successful, can push to target. Otherwise server API will return 1011 error. All callback functions run on main thread.</p>
</div>

Provides several related APIs for operating alias and tags.

These APIs can be called anywhere in the App.

#### Alias

For users who have installed the application, give an alias to identify. When pushing messages to the user later, can use this alias to specify.  
Each user can only specify one alias.

For different users within the same application, recommend using different aliases. This way, can uniquely determine user based on alias as much as possible.

System does not limit one alias to only specify one user. If one alias is specified to multiple users, when sending message to this alias, server-side API will send message to these multiple users simultaneously.

Example: In a game where users need to log in, alias may be set as userid. When game is operating, find that user hasn't played game for 3 days, then call server-side API based on userid to send notification to client to remind user.

**Note: JiGuang on 2020/03/10 limited upper limit of「Alias Setting」, maximum allows binding 10 devices. If need higher upper limit, please [contact business](https://www.jiguang.cn/accounts/business_contact?fromPage=push), details please read [announcement](https://community.jiguang.cn/notice/197).**

- JPush Android v3.5.8 and above, JPush iOS v3.3.2 and above versions will return error code: 6027.

- JPush Android v3.5.8 and below, JPush iOS v3.3.2 and below versions will return error code: 6017.

#### Tag

For users who have installed the application, tag them. Main purpose is to facilitate developers to batch deliver Push messages based on tags.

Can tag each user with multiple tags.

Example: game, old_page, women

### Add Tags

Call this API to add tags, returns result in block

Note: This interface is addition logic, not overwrite logic

#### Supported Versions

Start supporting version: 3.0.6

#### Interface Definition

    + (void)addTags:(NSSet<NSString *> *)tags
     completion:(JPUSHTagsOperationCompletion)completion
            seq:(NSInteger)seq;

#### Parameter Description

- tags

  - Cannot set nil or empty set ([NSSet set])
  - Set member type required to be NSString type
  - Each call sets at least one tag
  - Valid tag composition: letters (case sensitive), numbers, underscores, Chinese characters, special characters@!#$&\*+=.|
  - Limitation: Each tag naming length limited to 40 bytes, maximum supports setting 1000 tags, but total length cannot exceed 5K bytes. (Judgment length needs to use UTF-8 encoding)
  - Single device maximum supports setting 1000 tags. App global tag quantity unlimited

- completion

  - Used for callback to return corresponding parameter tags. And return corresponding status code: 0 is success, other return codes please refer to error code definition. seq is session sequence number passed in when calling

- seq

  - Sequence number passed in when requesting, will be returned as-is in callback

### Override Tags

Call this API to set tags, returns result in block

Note: This interface is overwrite logic, not addition logic, calling this interface will overwrite all previously set tags

#### Supported Versions

Start supporting version: 3.0.6

#### Interface Definition

    + (void)setTags:(NSSet<NSString *> *)tags
     completion:(JPUSHTagsOperationCompletion)completion
            seq:(NSInteger)seq;

#### Parameter Description

- tags

  - Cannot set nil or empty set ([NSSet set])
  - Set member type required to be NSString type
  - Each call sets at least one tag
  - Valid tag composition: letters (case sensitive), numbers, underscores, Chinese characters, special characters@!#$&\*+=.|
  - Limitation: Each tag naming length limited to 40 bytes, maximum supports setting 1000 tags, but total length cannot exceed 5K bytes. (Judgment length needs to use UTF-8 encoding)
  - Single device maximum supports setting 1000 tags. App global tag quantity unlimited

- completion

  - Used for callback to return corresponding parameter tags. And return corresponding status code: 0 is success, other return codes please refer to error code definition. seq is session sequence number passed in when calling

- seq

  - Sequence number passed in when requesting, will be returned as-is in callback

### Query Tags

#### Interface Definition

    + (void)getAllTags:(JPUSHTagsOperationCompletion)completion
            seq:(NSInteger)seq;

#### Parameter Description

- completion

  - Callback returned tags is query result. Returns corresponding status code: 0 is success, other return codes please refer to error code definition. seq is session sequence number passed in when calling

- seq

  - Sequence number passed in when requesting, will be returned as-is in callback

### Validate Tag

Call this API to validate whether target tag has been set

#### Supported Versions

Start supporting version: 3.0.6

#### Interface Definition

    + (void)validTag:(NSString *)tag
     completion:(JPUSHTagValidOperationCompletion)completion
            seq:(NSInteger)seq;

#### Parameter Description

- tag

  - Cannot set nil or empty string
  - Valid tag composition: letters (case sensitive), numbers, underscores, Chinese characters, special characters@!#$&\*+=.|
  - Limitation: Each tag naming length limited to 40 bytes (Judgment length needs to use UTF-8 encoding)

- completion

  - Callback returns corresponding parameter tag. And returns corresponding status code: 0 is success, other return codes please refer to error code definition. seq is session sequence number passed in when calling
  - View isBind property in callback to see if already set, YES means already set

- seq

  - Sequence number passed in when requesting, will be returned as-is in callback

### Delete Tags

Call this API to delete specified tags

#### Supported Versions

Start supporting version: 3.0.6

#### Interface Definition

    + (void)deleteTag:(NSString *)tag
     completion:(JPUSHTagsOperationCompletion)completion
            seq:(NSInteger)seq;

#### Parameter Description

- tag

  - Cannot set nil or empty string
  - Valid tag composition: letters (case sensitive), numbers, underscores, Chinese characters, special characters@!#$&\*+=.|
  - Limitation: Each tag naming length limited to 40 bytes (Judgment length needs to use UTF-8 encoding)

- completion

  - Used for callback to return corresponding parameter tags. And return corresponding status code: 0 is success, other return codes please refer to error code definition. seq is session sequence number passed in when calling

- seq

  - Sequence number passed in when requesting, will be returned as-is in callback

### Set Tags Callback (Tags Block)

    typedef void (^JPUSHTagsOperationCompletion)(NSInteger iResCode, NSSet *iTags, NSInteger seq);
    typedef void (^JPUSHTagValidOperationCompletion)(NSInteger iResCode, NSSet *iTags, NSInteger seq, BOOL isBind);

### Set Alias

Call this API to set alias

#### Supported Versions

Start supporting version: 3.0.6

#### Interface Definition

    + (void)setAlias:(NSString *)alias
      completion:(JPUSHAliasOperationCompletion)completion
             seq:(NSInteger)seq;

#### Parameter Description

- alias
  - Cannot set nil or empty string @""
  - Each call sets valid alias, overwriting previous setting
  - Valid alias composition: letters (case sensitive), numbers, underscores, Chinese characters, special characters@!#$&\*+=.|
  - Limitation: alias naming length limited to 40 bytes. (Judgment length needs to use UTF-8 encoding)

* completion

  - Callback returns corresponding parameter alias. And returns corresponding status code: 0 is success, other return codes please refer to error code definition. seq is session sequence number passed in when calling

* seq

  - Sequence number passed in when requesting, will be returned as-is in callback

### Delete Alias

Call this API to delete alias, returns result in block

#### Supported Versions

Start supporting version: 3.0.6

#### Interface Definition

    + (void)deleteAlias:(JPUSHAliasOperationCompletion)completion
                seq:(NSInteger)seq;

#### Parameter Description

- completion

  - Callback returned tags is nil. Returns corresponding status code: 0 is success, other return codes please refer to error code definition. seq is session sequence number passed in when calling

- seq

  - Sequence number passed in when requesting, will be returned as-is in callback

### Query Alias

Call this API to query current alias, returns result in block

#### Supported Versions

Start supporting version: 3.0.6

#### Interface Definition

    + (void)getAlias:(JPUSHAliasOperationCompletion)completion
             seq:(NSInteger)seq;

#### Parameter Description

- completion

  - Callback returned tags is query result. Returns corresponding status code: 0 is success, other return codes please refer to error code definition. seq is session sequence number passed in when calling

- seq

  - Sequence number passed in when requesting, will be returned as-is in callback

### Set Alias Callback (Alias Block)

    typedef void (^JPUSHAliasOperationCompletion)(NSInteger iResCode, NSString *iAlias, NSInteger seq);

### Set Alias and Tags (with Callback)

Call this API to set both alias and tags simultaneously, supports callback function.

Need to understand that this interface is overwrite logic, not incremental logic. That is, new call will overwrite previous settings.

After previous call, if need to change alias and tags again, just need to call this API again.

#### Supported Versions

Start supporting version: 1.4.0

#### Interface Definition

    + (void)setTags:(NSSet *)tags alias:(NSString *)alias callbackSelector:(SEL)cbSelector object:(id)theTarget;

#### Parameter Description

- alias
  - nil This call does not set this value.
  - Empty string (@"") indicates cancel previous setting.
  - Each call sets valid alias, overwriting previous setting.
  - Valid alias composition: letters (case sensitive), numbers, underscores, Chinese characters, special characters (2.1.9 support) @!#$&\*+=.|.
  - Limitation: alias naming length limited to 40 bytes. (Judgment length needs to use UTF-8 encoding)

* tags

  - nil This call does not set this value.
  - Empty set ([NSSet set]) indicates cancel previous setting.
  - Set member type required to be NSString type
  - Each call sets at least one tag, overwriting previous setting, not addition.
  - Valid tag composition: letters (case sensitive), numbers, underscores, Chinese characters, special characters (2.1.9 support) @!#$&\*+=.|.
  - Limitation: Each tag naming length limited to 40 bytes, maximum supports setting 1000 tags, but total length cannot exceed 7K bytes. (Judgment length needs to use UTF-8 encoding)
  - Single device maximum supports setting 1000 tags. App global tag quantity unlimited.

* callbackSelector

  - nil This call does not need Callback.
  - Used for callback to return corresponding parameters alias, tags. And return corresponding status code: 0 is success, other return codes please refer to error code definition.
  - Callback function please refer to SDK implementation.

* theTarget

  - Parameter value is instance object that implements callbackSelector.
  - nil This call does not need Callback.

```
-(void)tagsAliasCallback:(int)iResCode
                    tags:(NSSet*)tags
                   alias:(NSString*)alias
{
    NSLog(@"rescode: %d, \ntags: %@, \nalias: %@\n", iResCode, tags , alias);
}

```

### Set Alias and Tags (background)

Call this API to set both alias and tags in background simultaneously, no need to handle setting result, SDK will automatically retry on failure

Need to understand that this interface is overwrite logic, not incremental logic. That is, new call will overwrite previous settings.

After previous call, if need to change alias and tags again, just need to call this API again.

Need to note that this background mode setting and non-background setting are two different settings, do not affect each other, meaning non-background setting will not terminate current ongoing background setting, unless another background setting occurs.

#### Supported Versions

Start supporting version: 2.1.0

#### Interface Definition

```
+ (void)setTags:(NSSet *)tags aliasInbackground:(NSString *)alias;
```

#### Parameter Description

- alias
  - nil This call does not set this value.
  - Empty string (@"") indicates cancel previous setting.
  - Each call sets valid alias, overwriting previous setting.
  - Valid alias composition: letters (case sensitive), numbers, underscores, Chinese characters, special characters (2.1.9 support) @!#$&\*+=.|.
  - Limitation: alias naming length limited to 40 bytes. (Judgment length needs to use UTF-8 encoding)

* tags

  - nil This call does not set this value.
  - Empty set ([NSSet set]) indicates cancel previous setting.
  - Set member type required to be NSString type
  - Each call sets at least one tag, overwriting previous setting, not addition.
  - Valid tag composition: letters (case sensitive), numbers, underscores, Chinese characters, special characters (2.1.9 support) @!#$&\*+=.|.
  - Limitation: Each tag naming length limited to 40 bytes, maximum supports setting 1000 tags, but total length cannot exceed 7K bytes. (Judgment length needs to use UTF-8 encoding)
  - Single device maximum supports setting 1000 tags. App global tag quantity unlimited.

```
[JPUSHService setTags:tags aliasInbackground:alias];
```

### Set Alias and Tags (with block)

Call this API to set both alias and tags simultaneously, returns setting result through block.

Need to understand that this interface is overwrite logic, not incremental logic. That is, new call will overwrite previous settings.

After previous call, if need to change alias and tags again, just need to call this API again.

#### Supported Versions

Start supporting version: 2.1.0

#### Interface Definition

```
+ (void)setTags:(NSSet *)tags alias:(NSString *)alias fetchCompletionHandle:(void (^)(int iResCode, NSSet *iTags, NSString *iAlias))completionHandler
```

#### Parameter Description

- alias
  - nil This call does not set this value.
  - Empty string (@"") indicates cancel previous setting.
  - Each call sets valid alias, overwriting previous setting.
  - Valid alias composition: letters (case sensitive), numbers, underscores, Chinese characters, special characters (2.1.9 support) @!#$&\*+=.|.
  - Limitation: alias naming length limited to 40 bytes. (Judgment length needs to use UTF-8 encoding)

* tags

  - nil This call does not set this value.
  - Empty set ([NSSet set]) indicates cancel previous setting.
  - Set member type required to be NSString type
  - Each call sets at least one tag, overwriting previous setting, not addition.
  - Valid tag composition: letters (case sensitive), numbers, underscores, Chinese characters, special characters (2.1.9 support) @!#$&\*+=.|.
  - Limitation: Each tag naming length limited to 40 bytes, maximum supports setting 1000 tags, but total length cannot exceed 7K bytes. (Judgment length needs to use UTF-8 encoding)
  - Single device maximum supports setting 1000 tags. App global tag quantity unlimited.

* (void (^)(int iResCode, NSSet *iTags, NSString *iAlias))completionHandler

  - completionHandler used to handle setting return result
  - iResCode returned result status code
  - iTags and iAlias return set tag and alias

```
[JPUSHService setTags:tags alias:alias fetchCompletionHandle:^(int iResCode, NSSet *iTags, NSString *iAlias){
 NSLog(@"rescode: %d, \ntags: %@, \nalias: %@\n", iResCode, iTags, iAlias);
}];
```

### Set Tags (Old)

Call this API to set tags, supports callback function.

This method is simplified version of setTagsWithAlias (with Callback), for situation of only changing tags.

<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px; padding-bottom: 0;margin-bottom: 0;">
<p>Usage Recommendation</p>
<br>
<p>If alias / tags to be set are dynamic, may cause entire call to fail due to invalid alias / tags when calling setTagsWithAlias.</p>
<br>
<p>Calling this method to only set tags can eliminate possible impact of invalid alias on this call.</p>
</div>

#### Supported Versions

Start supporting version: 1.4.0

#### Interface Definition

    + (void)setTags:(NSSet *)tags callbackSelector:(SEL)cbSelector object:(id)theTarget;

#### Parameter Description

- tags

  - nil This call does not set this value.
  - Empty set ([NSSet set]) indicates cancel previous setting.
  - Each call sets at least one tag, overwriting previous setting, not addition.
  - Valid tag composition: letters (case sensitive), numbers, underscores, Chinese characters, special characters (2.1.9 support) @!#$&\*+=.|.
  - Limitation: Each tag naming length limited to 40 bytes, maximum supports setting 1000 tags, but total length cannot exceed 7K bytes. (Judgment length needs to use UTF-8 encoding)
  - Single device maximum supports setting 1000 tags. App global tag quantity unlimited.

- callbackSelector

  - nil This call does not need Callback.
  - Used for callback to return corresponding parameters alias, tags. And return corresponding status code: 0 is success, other return codes please refer to error code definition.
  - Callback function please refer to SDK implementation.

- theTarget

  - Parameter value is instance object that implements callbackSelector.
  - nil This call does not need Callback.

```
    - (void)tagsAliasCallback:(int)iResCode tags:(NSSet*)tags alias:(NSString*)alias {
                NSLog(@"rescode: %d, \ntags: %@, \nalias: %@\n", iResCode, tags , alias);}
```

### Set Alias (Old)

Call this API to set alias, supports callback function.

This method is simplified version of setTagsWithAlias (with Callback), for situation of only changing alias.

#### Supported Versions

Start supporting version: 1.4.0

#### Interface Definition

        + (void)setAlias:(NSString *)alias callbackSelector:(SEL)cbSelector object:(id)theTarget;

#### Parameter Description

- alias
  - Empty string (@"") indicates cancel previous setting.
  - Each call sets valid alias, overwriting previous setting.
  - Valid alias composition: letters (case sensitive), numbers, underscores, Chinese characters, special characters (2.1.9 support) @!#$&\*+=.|.
  - Limitation: alias naming length limited to 40 bytes. (Judgment length needs to use UTF-8 encoding)
- callbackSelector
  - nil This call does not need Callback.
  - Used for callback to return corresponding parameters alias, tags. And return corresponding status code: 0 is success, other return codes please refer to error code definition.
  - Callback function please refer to SDK implementation.
- theTarget

  - Parameter value is instance object that implements callbackSelector.
  - nil This call does not need Callback.

```
    - (void)tagsAliasCallback:(int)iResCode tags:(NSSet*)tags alias:(NSString*)alias {
            NSLog(@"rescode: %d, \ntags: %@, \nalias: %@\n", iResCode, tags , alias)        }
```

### Filter Valid Tags

Used to filter out correct usable tags.

If total quantity exceeds maximum limit then returns maximum quantity of earlier usable tags.

<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px; padding-bottom: 0;margin-bottom: 0;">
<p>Usage Recommendation</p>
<br>
 <p>When setting tags, if one tag is invalid, then entire setting process fails.</p>
<br>
 <p>If App's tags will be dynamically set during running process, and there are invalid characters for JPush SDK tag regulations, then may cause one invalid tag to lead to all tags in this call update failure.</p>
<br>
 <p>At this time you can call this method filterValidTags to filter out invalid tags, get valid tags, then call JPush SDK's set tags / alias method.</p>
</div>

#### Supported Versions

Start supporting version: 1.4.0

#### Interface Definition

    + (NSSet*)filterValidTags:(NSSet*)tags;

#### Parameter Description

- tags
  - Original tag set.

#### Interface Return

Valid tag set.

Return error code reference: [Error Code Definition](ios_code)

## In-App Message

### Supported Versions

Starting from v5.0.0 version

### Function Description

To use in-app message function, need to configure this interface.
In-app messages will trigger display logic when page switches, and in-app messages can specify pages for display.
This interface synchronizes page enter and leave actions to SDK, SDK will process in-app message display logic based on this logic.


### Interface Definition

```
+ (void)pageEnterTo:(NSString *)pageName
+ (void)pageLeave:(NSString *)pageName;
```
### Call Example
#### Call Description

Please use pageEnterTo: and pageLeave: interfaces in pairs, call pageEnterTo: when entering page, call pageLeave: when leaving page.

#### Call Example

```
// For example can call in pairs in ViewController's viewDidAppear: and viewDidDisappear: methods
- (void)viewDidAppear:(BOOL)animated {
  [super viewDidAppear:animated];
  [JPUSHService pageEnterTo:@"AViewController"];
}

- (void)viewDidDisappear:(BOOL)animated {
  [super viewDidDisappear:animated];
  [JPUSHService pageLeave:@"AViewController"];
}
```

## Get APNs (Notification) Push Content

### Supported Versions

Initial version.
### Function Description

When iOS device receives a push (APNs), when user clicks push notification to open application, application handles differently based on state need to add code in following two methods in AppDelegate to get apn content

- If App state is not running, this function will be called, if launchOptions contains UIApplicationLaunchOptionsRemoteNotificationKey indicates user clicked apn notification causing app to be started running; if does not contain corresponding key value indicates App is not started because of clicking apn, may be started by directly clicking icon or other.

```
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions;
// apn content acquisition:
NSDictionary *remoteNotification = [launchOptions objectForKey: UIApplicationLaunchOptionsRemoteNotificationKey]
```

- Based on iOS 6 and below system versions, if App state is in foreground or clicks notification bar notification message, then this function will be called, and can determine whether program is running in foreground through whether AppDelegate's applicationState is UIApplicationStateActive. This situation is handled in this function:

```
- (void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo;

```

- Based on iOS 7 and above system versions, if using iOS 7 Remote Notification feature then processing function needs to use

```
- (void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo fetchCompletionHandler:(void (^)(UIBackgroundFetchResult))completionHandler;
```

- Based on iOS 10 and above system versions, original [application: didReceiveRemoteNotification:] will be deprecated by system,  
  Replaced by new UserNotifications Framework's [UNUserNotificationCenterDelegate willPresentNotification:withCompletionHandler:]  
   or [UNUserNotificationCenterDelegate didReceiveNotificationResponse:withCompletionHandler:] methods.  
  In version 2.1.9 and above can implement SDK encapsulated JPUSHRegisterDelegate protocol methods, adapt iOS10 new delegate protocol methods.  
  That is following two methods:

```
- (void)jpushNotificationCenter:(UNUserNotificationCenter *)center willPresentNotification:(UNNotification *)notification withCompletionHandler:(void (^)(NSInteger))completionHandler;
// NSDictionary * userInfo = notification.request.content.userInfo;
// APNs content is userInfo

- (void)jpushNotificationCenter:(UNUserNotificationCenter *)center didReceiveNotificationResponse:(UNNotificationResponse *)response withCompletionHandler:(void (^)())completionHandler;
// NSDictionary * userInfo = response.notification.request.content.userInfo;
// APNs content is userInfo
```

### Sample Code

```
// NS_DEPRECATED_IOS(3_0, 10_0, "Use UserNotifications Framework's -[UNUserNotificationCenterDelegate willPresentNotification:withCompletionHandler:] or -[UNUserNotificationCenterDelegate didReceiveNotificationResponse:withCompletionHandler:] for user visible notifications and -[UIApplicationDelegate application:didReceiveRemoteNotification:fetchCompletionHandler:] for silent remote notifications")
- (void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo {
  // Get APNs standard information content
  NSDictionary *aps = [userInfo valueForKey:@"aps"];
  NSString *content = [aps valueForKey:@"alert"]; //Push display content
  NSInteger badge = [[aps valueForKey:@"badge"] integerValue]; //badge quantity
  NSString *sound = [aps valueForKey:@"sound"]; //Play sound

  // Get Extras field content
  NSString *customizeField1 = [userInfo valueForKey:@"customizeExtras"]; //Extras field in server side, key is defined by yourself
  NSLog(@"content =[%@], badge=[%d], sound=[%@], customize field  =[%@]",content,badge,sound,customizeField1);

  // iOS 10 and below Required
  [JPUSHService handleRemoteNotification:userInfo];
}

//iOS 7 Remote Notification
- (void)application:(UIApplication *)application didReceiveRemoteNotification:  (NSDictionary *)userInfo fetchCompletionHandler:(void (^)(UIBackgroundFetchResult))completionHandler {

  NSLog(@"this is iOS7 Remote Notification");

  // iOS 10 and below Required
  [JPUSHService handleRemoteNotification:userInfo];
  completionHandler(UIBackgroundFetchResultNewData);
}

# pragma mark- JPUSHRegisterDelegate // Version 2.1.9 new JPUSHRegisterDelegate, need to implement following two methods

// iOS 10 Support
- (void)jpushNotificationCenter:(UNUserNotificationCenter *)center  willPresentNotification:(UNNotification *)notification withCompletionHandler:(void (^)(NSInteger))completionHandler {
  // Required
  NSDictionary * userInfo = notification.request.content.userInfo;
  if([notification.request.trigger isKindOfClass:[UNPushNotificationTrigger class]]) {
    [JPUSHService handleRemoteNotification:userInfo];
  }
  else {
     // Local notification
  }
  completionHandler(UNNotificationPresentationOptionAlert); // Need to execute this method, choose whether to alert user, can choose to set Badge, Sound, Alert three types
}

// iOS 10 Support
- (void)jpushNotificationCenter:(UNUserNotificationCenter *)center didReceiveNotificationResponse:(UNNotificationResponse *)response withCompletionHandler: (void (^)())completionHandler {
  // Required
  NSDictionary * userInfo = response.notification.request.content.userInfo;
  if([response.notification.request.trigger isKindOfClass:[UNPushNotificationTrigger class]]) {
    [JPUSHService handleRemoteNotification:userInfo];
  }
  else {
     // Local notification
  }
  completionHandler();  // System requires executing this method
}
```

- Based on iOS12 and above versions, UserNotifications Framework adds callback method [userNotificationCenter:openSettingsForNotification:], in version 3.1.1 and above JPUSHRegisterDelegate also adds corresponding callback method. When entering application from notification interface outside application or notification settings interface, this method will callback.

```
// iOS 12 Support
- (void)jpushNotificationCenter:(UNUserNotificationCenter *)center openSettingsForNotification:(UNNotification *)notification{
  if (notification) {
    //Enter application directly from notification interface
  }else{
    //Enter application from notification settings interface
  }
}
```

Reference documentation: [Handling Local and Remote Notifications][0]

## Get Custom Message Push Content

<a name="message"></a>

### Supported Versions

r1.2.5 and later.

### Function Description

Can only receive custom message push when running in foreground.

Get user pushed custom message content and title and additional fields etc from JPush server.

### Implementation Method

Getting iOS push content needs to register notification in delegate class and implement callback method.

Add following code in method- (BOOL)application:(UIApplication \*)application didFinishLaunchingWithOptions:(NSDictionary \*) launchOptions:

```
    NSNotificationCenter *defaultCenter = [NSNotificationCenter defaultCenter];
    [defaultCenter addObserver:self selector:@selector(networkDidReceiveMessage:) name:kJPFNetworkDidReceiveMessageNotification object:nil];
```

Implement callback method networkDidReceiveMessage

```
    - (void)networkDidReceiveMessage:(NSNotification *)notification {
        NSDictionary * userInfo = [notification userInfo];
        NSString *content = [userInfo valueForKey:@"content"];
        NSString *messageID = [userInfo valueForKey:@"_j_msgid"];
        NSDictionary *extras = [userInfo valueForKey:@"extras"];
        NSString *customizeField1 = [extras valueForKey:@"customizeField1"]; //Extras additional field passed by server side, key is defined by yourself  
    }
```

#### Parameter Description:

content: Get push content

messageID: Get push messageID (key is @"\_j_msgid")

extras: Get user custom parameters

customizeField1: Get custom value based on custom key

For more implementation refer to demo in [SDK download package](/jpush/resources).

## Get In-App Alert Push Content

### Supported Versions
v4.6.0 and later versions

### Function Description
In-App Alert: When sending notification, for target users who have closed notification permission, will use a local notification to replace push for alert.

Can only receive in-app alert messages when APP is running in foreground. Using this function needs to enable "In-App Alert" switch in advanced settings when pushing notifications on push platform.

By setting delegate for in-app alert function and implementing corresponding delegate methods, can get in-app alert content title and additional fields etc.

### Implementation Method

Add Delegate

```
@interface AppDelegate ()<JPushNotiInMessageDelegate>

@end
```

Set delegate

Please add following code to -(BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions

```
[JPUSHService setNotiInMessageDelegate:self];
```

Add in-app alert callback delegate methods

```
#pragma mark - JPushNotiInMessageDelegate

// In-app alert display callback
- (void)jPushNotiInMessageDidShowWithContent:(NSDictionary *)content {
  NSString *messageID = [content valueForKey:@"_j_msgid"];
  NSDictionary *aps = [content valueForKey:@"aps"];
  id customizeField1 = [content valueForKey:@"customizeField1"]; // Additional field key in push platform advanced settings
}

// In-app alert click callback
- (void)jPushNotiInMessageDidClickWithContent:(NSDictionary *)content {
  NSString *messageID = [content valueForKey:@"_j_msgid"];
  NSDictionary *aps = [content valueForKey:@"aps"];
  id customizeField1 = [content valueForKey:@"customizeField1"]; // Additional field key in push platform advanced settings
}
```

#### Parameter Description:

- messageID: Get push (key is @"_j_msgid")

- aps: Get push content

- customizeField1: Get custom value based on custom key (custom key in push platform advanced settings additional field)

## Get In-App Message Push Content

### Supported Versions
v5.0.0 and later versions

### Function Description
In-App Message: APP can only receive in-app messages when running in foreground. In-app messages are now divided into three types: banner, interstitial and fullscreen.

By setting delegate for in-app message function and implementing corresponding delegate methods, can get in-app message content.

### Implementation Method

Add Delegate

```
@interface AppDelegate ()<JPUSHInAppMessageDelegate>

@end
```

Set delegate

Please add following code to -(BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions

```
[JPUSHService setInAppMessageDelegate:self];
```

Add in-app message callback delegate methods

```
#pragma mark - JPushInAppMessageDelegate
// Display callback
- (void)jPushInAppMessageDidShow:(JPushInAppMessage *)inAppMessage {
  NSString *messageId = inAppMessage.mesageId;
  NSString *title = inAppMessage.title;
  NSString *content = inAppMessage.content;
  // ... For more parameter acquisition please view JPushInAppMessage
  NSLog(@"jPushInAppMessageDidShow - messageId:%@, title:%@, content:%@",messageId,title,content);
}

// Click callback
- (void)jPushInAppMessageDidClick:(JPushInAppMessage *)inAppMessage {
  NSString *messageId = inAppMessage.mesageId;
  NSString *title = inAppMessage.title;
  NSString *content = inAppMessage.content;
  // ... For more parameter acquisition please view JPushInAppMessage
  NSLog(@"jPushInAppMessageDidClick - messageId:%@, title:%@, content:%@",messageId,title,content);
}

```

## Get RegistrationID

#### RegistrationID Definition

Applications that have integrated JPush SDK when first successfully registering to JPush server, JPush server will return a unique identifier for that device - RegistrationID. JPush SDK will broadcast RegistrationID to application.

Application can save this RegistrationID to its own application server, then can push messages or notifications to device based on RegistrationID.

### Get registrationID(with block)

#### Supported Versions

Start supporting version: 2.1.9.

#### Interface Definition

```
+ (void)registrationIDCompletionHandler:(void(^)(int resCode,NSString *registrationID))completionHandler;
```

#### Parameter Description

| - (void(^)(int resCode,NSString \*registrationID))completionHandler
  - completionHandler used to handle setting return result
  - resCode returned result status code
  - registrationID return registrationID

```
[JPUSHService registrationIDCompletionHandler:^(int resCode, NSString *registrationID) {
    NSLog(@"resCode : %d,registrationID: %@",resCode,registrationID);
}];
```

<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px; padding-bottom: 0;margin-bottom: 0;">
<p>Warm tip:</p>
  <br>
<p>Recommend using this interface to get registrationID, calling this interface in simulator resCode returns 1011, registrationID returns nil.</p>
</div>

### Get registrationID

Call this API to get RegistrationID corresponding to application. Only returns corresponding value when application successfully registers to JPush server, otherwise returns empty string.

#### Supported Versions

Start supporting version: 1.7.0.

#### Interface Definition

+(NSString \*)registrationID

<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px; padding-bottom: 0;margin-bottom: 0;">
<p>Warm tip:</p>
  <br>
<p>iOS 9 system, after app uninstall and reinstall, devicetoken returned by APNs will change, developers need to get device's latest Registration id. Please call </p>"RegistrationID" interface in implementation method of kJPFNetworkDidLoginNotification to get RegistrationID.
</div>

### Additional Notes

#### Push Messages and Notifications Through RegistrationID

Can push messages and notifications through RegistrationID, refer to documentation [Push API v3](/jpush/server/push/rest_api_v3_push#push-target), when audience parameter is RegistrationID can push based on RegistrationID.

<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px; padding-bottom: 0;margin-bottom: 0;">
<p>Note: To use this function, client App must integrate JPush iOS SDK version r1.7.0 and above</p>
</div>

## Set Badge

### Supported Versions

v1.7.4 and later versions

### Function Description

badge is a number used by iOS to mark application status, appears in upper right corner of program icon.
JPush encapsulates badge function, allows application to upload badge value to JPush server, JPush background helps manage push badge value corresponding to each user, simplifies setting push badge operation.

In actual application, developers can directly increase or decrease badge value, no need to maintain correspondence between users and badge values themselves.
When pushing message, only need [set badge +1](/jpush/server/push/rest_api_v3_push#ios), JiGuang will automatically +1 on each user's badge value stored in server then deliver to user.

### Set Badge

API setBadge

Set badge value stored in JPush server

#### Interface Definition

```
+ (BOOL)setBadge:(int)value
```

#### Parameter Description

- value value range: [0,99999]

<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px; padding-bottom: 0;margin-bottom: 0;">
<p>Locally still must call UIApplication:setApplicationIconBadgeNumber function to set badge value displayed on icon</p>
</div>

<br>

- Return value
  - Returns TRUE within value's value range, otherwise returns FALSE

### Clear Badge

API resetBadge

Clear badge value stored in JPush server, that is [setBadge:0]

#### Interface Definition

```
+ (void)resetBadge
```

## Local Notification

### Supported Versions

v1.8.0 and later versions, v2.1.9 version has updates

### Function Description

When iOS device receives a local notification, when user clicks notification to open application, application handles differently based on state need to add code in following two methods in AppDelegate to get local notification content

- If App state is not running, this function will be called, if launchOptions contains UIApplicationLaunchOptionsLocalNotificationKey indicates user clicked local notification causing app to be started running; if does not contain corresponding key value indicates App is not started because of clicking local notification, may be started by directly clicking icon or other.

```
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions;
// Local notification content acquisition: NSDictionary *localNotification = [launchOptions objectForKey: UIApplicationLaunchOptionsLocalNotificationKey]
```

- If App state is in foreground or background running, then this function will be called, and can determine whether program is running in foreground through whether AppDelegate's applicationState is UIApplicationStateActive. This situation is handled in this function:

```
// NS_DEPRECATED_IOS(4_0, 10_0, "Use UserNotifications Framework's -[UNUserNotificationCenterDelegate willPresentNotification:withCompletionHandler:] or -[UNUserNotificationCenterDelegate didReceiveNotificationResponse:withCompletionHandler:]")
- (void)application:(UIApplication *)application didReceiveLocalNotification:(UILocalNotification *)notification;
// Local notification is notification
```

- On iOS 10 and above above methods will be deprecated by system, replaced by new UserNotifications Framework's -[UNUserNotificationCenterDelegate willPresentNotification:withCompletionHandler:] or -[UNUserNotificationCenterDelegate didReceiveNotificationResponse:withCompletionHandler:] methods. For this, SDK encapsulates JPUSHRegisterDelegate protocol, only need to implement corresponding protocol methods to adapt iOS10 new delegate methods, consistent with above remote push new callback methods, that is following methods:

```
- (void)jpushNotificationCenter:(UNUserNotificationCenter *)center willPresentNotification:(UNNotification *)notification withCompletionHandler:(void (^) (NSInteger))completionHandler;
   // if (![notification.request.trigger isKindOfClass:[UNPushNotificationTrigger class]]) {
   // Local notification is notification
   // }

- (void)jpushNotificationCenter:(UNUserNotificationCenter *)center didReceiveNotificationResponse:(UNNotificationResponse *)response withCompletionHandler: (void (^)())completionHandler;
  // if (![response.notification.request.trigger isKindOfClass:[UNPushNotificationTrigger class]]) {
  // Local notification is response.notification
  // }
```

### Register/Update Local Notification

#### Supported Versions

v2.1.9 and later versions

#### Function Description

API used to register or update push (supports iOS 10, and compatible with iOS 10 and below versions)

#### Interface Definition

```
+ (void)addNotification:(JPushNotificationRequest *)request;
```

#### Parameter Description

- request [JPushNotificationRequest] entity type, can pass in push properties

#### Call Description

Passing existing push's request.requestIdentifier in request updates existing push, otherwise registers new push.

#### Code Example

```
- (void)testAddNotification {
  JPushNotificationContent *content = [[JPushNotificationContent alloc] init];
  content.title = @"Test Notifications";
  content.subtitle = @"2016";
  content.body = @"This is a test code";
  content.badge = @1;
  content.categoryIdentifier = @"Custom Category Name";

  // Reminder after 5s iOS 10 and above support
  JPushNotificationTrigger *trigger1 = [[JPushNotificationTrigger alloc] init];
  trigger1.timeInterval = 5;
  //Repeat 1 time per hour iOS 10 and above support
  JPushNotificationTrigger *trigger2 = [[JPushNotificationTrigger alloc] init];
  trigger2.timeInterval = 3600;
  trigger2.repeat = YES;

  //Reminder every Monday morning 8:00, iOS 10 and above support
  NSDateComponents *components = [[NSDateComponents alloc] init];
  components.weekday = 2;
  components.hour = 8;
  JPushNotificationTrigger *trigger3 = [[JPushNotificationTrigger alloc] init];
  trigger3.dateComponents = components;
  trigger3.repeat = YES;

  //#import <CoreLocation/CoreLocation.h>
  //Reminder when reaching certain location, iOS 8 and above support
  CLLocationCoordinate2D cen = CLLocationCoordinate2DMake(37.335400, -122.009201);
  CLCircularRegion *region = [[CLCircularRegion alloc] initWithCenter:cen
                                                               radius:2000.0
                                                           identifier:@"jiguang"];
  JPushNotificationTrigger *trigger4 = [[JPushNotificationTrigger alloc] init];
  trigger4.region = region;

  //Reminder after 5s, iOS 10 and below support
  JPushNotificationTrigger *trigger5 = [[JPushNotificationTrigger alloc] init];
  trigger5.fireDate = [NSDate dateWithTimeIntervalSinceNow:5];

  JPushNotificationRequest *request = [[JPushNotificationRequest alloc] init];
  request.requestIdentifier = @"sampleRequest";
  request.content = content;
  request.trigger = trigger1;//trigger2;//trigger3;//trigger4;//trigger5;
  request.completionHandler = ^(id result) {
    NSLog(@"Result return: %@", result);
  };
  [JPUSHService addNotification:request];
}
```

### Remove Local Notification

#### Supported Versions

v2.1.9 and later versions

#### Function Description

API used to remove pending push or already displayed in notification center push (supports iOS 10, and compatible with iOS 10 and below versions)

#### Interface Definition

```
+ (void)removeNotification:(JPushNotificationIdentifier *)identifier;
```

#### Parameter Description

- identifier [JPushNotificationIdentifier] entity type

#### Call Description

- iOS 10 and above, if identifier is set to nil, removes all pushes displayed in notification center and pending push requests, can also set identifier.delivered and identifier.identifiers to remove corresponding pushes displayed in notification center or pending push requests, if identifier.identifiers is set to nil or empty array removes all pushes displayed in notification center or pending push requests under corresponding flag; iOS 10 and below, if identifier is set to nil, removes all pushes, identifier.delivered property invalid, can also pass specific push object through identifier.notificationObj to remove this push.

#### Code Example

```
- (void)testRemoveNotification {
  JPushNotificationIdentifier *identifier = [[JPushNotificationIdentifier alloc] init];
  identifier.identifiers = @[@"sampleRequest"];
  identifier.delivered = YES;  //iOS 10 and above valid, equals YES removes in displayed in notification center, equals NO removes in pending; iOS 10 and below invalid
  [JPUSHService removeNotification:identifier];
}

- (void)testRemoveAllNotification {
  [JPUSHService removeNotification:nil];  // iOS 10 and below removes all pushes; iOS 10 and above removes all pushes displayed in notification center and pending push requests

//  //iOS 10 and above support
//  JPushNotificationIdentifier *identifier = [[JPushNotificationIdentifier alloc] init];
//  identifier.identifiers = nil;
//  identifier.delivered = YES;  //Equals YES removes all displayed in notification center, equals NO removes all pending
//  [JPUSHService removeNotification:identifier];
}
```

### Find Local Notification

#### Supported Versions

v2.1.9 and later versions

#### Function Description

API used to find push (supports iOS 10, and compatible with iOS 10 and below versions)

#### Interface Definition

```
+ (void)findNotification:(JPushNotificationIdentifier *)identifier;
```

#### Parameter Description

- identifier [JPushNotificationIdentifier] entity type

#### Call Description

- iOS 10 and above can set identifier.delivered and identifier.identifiers to find corresponding pushes displayed in notification center or pending push requests, if identifier.identifiers is set to nil or empty array returns all pushes displayed in notification center or pending push requests under corresponding flag; iOS 10 and below identifier.delivered property invalid, if identifier.identifiers is set to nil or empty array returns all untriggered pushes.
- Must set identifier.findCompletionHandler callback to get find result, returns corresponding object array through (NSArray \*results).

#### Code Example

```
- (void)testFindNotification {
  JPushNotificationIdentifier *identifier = [[JPushNotificationIdentifier alloc] init];
  identifier.identifiers = @[@"sampleRequest"];
  identifier.delivered = YES;  //iOS 10 and above valid, equals YES finds in displayed in notification center, equals NO finds in pending; iOS10 and below invalid
  identifier.findCompletionHandler = ^(NSArray *results) {
  NSLog(@"Return result is: %@", results); // iOS 10 and below returns UILocalNotification object array, iOS10 and above returns UNNotification or UNNotificationRequest object array based on delivered passed value
};
  [JPUSHService findNotification:identifier];
}

- (void)testFindAllNotification {
  JPushNotificationIdentifier *identifier = [[JPushNotificationIdentifier alloc] init];
  identifier.identifiers = nil;
  identifier.delivered = YES;  //iOS 10 and above valid, equals YES finds all displayed in notification center, equals NO finds all pending; iOS 10 and below invalid
  identifier.findCompletionHandler = ^(NSArray *results) {
  NSLog(@"Return result is: %@", results); // iOS 10 and below returns UILocalNotification object array, iOS 10 and above returns UNNotification or UNNotificationRequest object array based on delivered passed value
};
  [JPUSHService findNotification:identifier];
}
```

### Register Local Notification (Old)

#### Function Description

API used to register local notification

<div style="font-size:13px;background: #ffa07a;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px; padding-bottom: 10;margin-bottom: 0;">
After version v2.1.9 will be deprecated, replaced by AddNotification method, recommend abandoning use early.
</div>

#### Interface Definition

```
+ (UILocalNotification *)setLocalNotification:(NSDate *)fireDate
                                    alertBody:(NSString *)alertBody
                                        badge:(int)badge
                                  alertAction:(NSString *)alertAction
                                identifierKey:(NSString *)notificationKey

                                     userInfo:(NSDictionary *)userInfo
                                    soundName:(NSString *)soundName;
```

iOS 8 new parameter usage API. For non-iOS 8 versions or don't need to use iOS 8 new features please use above API

```

+ (UILocalNotification *)setLocalNotification:(NSDate *)fireDate
                                    alertBody:(NSString *)alertBody
                                        badge:(int)badge
                                  alertAction:(NSString *)alertAction
                                identifierKey:(NSString *)notificationKey
                                     userInfo:(NSDictionary *)userInfo
                                    soundName:(NSString *)soundName
                                       region:(CLRegion *)region
                           regionTriggersOnce:(BOOL)regionTriggersOnce
                                     category:(NSString *)category
```

#### Parameter Description

- fireDate Local push trigger time
- alertBody Local push display content
- badge Badge number. If don't need to change badge pass -1
- alertAction Pop-up button display content (iOS 8 defaults to "Open", others default to "Launch")
- notificationKey Local push identifier
- userInfo Custom parameters, can be used to identify push and add additional information
- soundName Local notification sound name setting, empty for default sound
- region
- regionTriggersOnce
- category

#### Call Description

fireDate must be greater than current time, and cannot be empty. Number of registered notifications must be less than 64.

#### Code Example

```
[JPUSHService setLocalNotification:[NSDate dateWithTimeIntervalSinceNow:100]
                      alertBody:@"alert content"
                          badge:1
                    alertAction:@"buttonText"
                  identifierKey:@"identifierKey"
                       userInfo:nil
                      soundName:nil];
```

### Find Local Notification (Old)

#### Function Description

API used to get UILocationNotification object with custom identifierKey identifier

<div style="font-size:13px;background: #ffa07a;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px; padding-bottom: 10;margin-bottom: 0;">
After version v2.1.9 will be deprecated, replaced by FindNotification method, recommend abandoning use early.
</div>

#### Interface Definition

```
+ (NSArray *)findLocalNotificationWithIdentifier:(NSString *)notificationKey;
```

#### Parameter Description

- notificationKey Identifier to get notification object

#### Call Description

API returns array, contains all LocalNotification objects matching identifierKey, if not found, is an empty array object.

#### Code Example

```
NSArray *LocalNotifications = [JPUSHService findLocalNotificationWithIdentifier:@"identifierKey"];
```

### Delete Local Notification (Old)

#### Function Description

API used to delete specified LocalNotification object

<div style="font-size:13px;background: #ffa07a;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px; padding-bottom: 10;margin-bottom: 0;">
After version v2.1.9 will be deprecated, replaced by RemoveNotification method, recommend abandoning use early.
</div>

#### Interface Definition

```
+ (void)deleteLocalNotification:(UILocalNotification *)localNotification;
```

#### Parameter Description

- localNotification Local notification object to delete

#### Call Description

API parameter localNotification cannot be nil.

#### Code Example

```
[JPUSHService deleteLocalNotification:localNotification];
```

### Delete Local Notification with Specified identifierKey (Old)

#### Function Description

API used to delete all notification objects with specified identifierKey identifier

<div style="font-size:13px;background: #ffa07a;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px; padding-bottom: 10;margin-bottom: 0;">
After version v2.1.9 will be deprecated, replaced by RemoveNotification method, recommend abandoning use early.
</div>

#### Interface Definition

```
+ (void)deleteLocalNotificationWithIdentifierKey:(NSString *)notificationKey;
```

#### Parameter Description

- notificationKey Identifier owned by notification to delete

#### Call Description

API parameter notificationKey cannot be nil.

#### Code Example

```
[JPUSHService deleteLocalNotificationWithIdentifierKey:@"identifierKey"];
```

### Clear All Registered Notifications (Old)

#### Function Description

API used to clear all registered notifications

<div style="font-size:13px;background: #ffa07a;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px; padding-bottom: 10;margin-bottom: 0;">
After version v2.1.9 will be deprecated, replaced by RemoveNotification method, recommend abandoning use early.
</div>

#### Interface Definition

```
+ (void)clearAllLocalNotifications;
```

#### Code Example

```
[JPUSHService clearAllLocalNotifications];
```
### Display Notification When APP in Foreground (iOS 10 and below)

#### Function Description

API used to still display notification when APP running in foreground. (Style is UIAlertView)

<div style="font-size:13px;background: #ffa07a;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px; padding-bottom: 10;margin-bottom: 0;">
iOS 10 and below can continue using, iOS 10 and above call completionHandler(UNNotificationPresentationOptionSound | UNNotificationPresentationOptionAlert); in [JPUSHRegisterDelegate jpushNotificationCenter:willPresentNotification:withCompletionHandler:] method, so after version v2.1.9 will be deprecated, recommend abandoning use early.
</div>

#### Interface Definition

```
+ (void)showLocalNotificationAtFront:(UILocalNotification *)notification
                       identifierKey:(NSString *)notificationKey;
```

#### Parameter Description

- notification Currently triggered UILocalNotification
- notificationKey Filter notifications that don't need foreground display. Only notifications with notificationKey identifier will display in foreground. If need all to display, this parameter passes nil.

#### Call Description

API must be placed in - (void)application:(UIApplication \*)application didReceiveLocalNotification:(UILocalNotification \*)notification (AppDelegate.m) Apple's callback function.

#### Code Example

```
- (void)application:(UIApplication *)application didReceiveLocalNotification:(UILocalNotification *)notification { [JPUSHService showLocalNotificationAtFront:notification identifierKey:@"identifierKey"]; }
```


## Set PUSH Switch

### Supported Versions

Starting from v5.0.0 version

### Function Description

Control JiGuang message status. After closing PUSH, will not receive JiGuang notification push, custom message push, liveActivity message push, default is enabled.

### Interface Definition

```
+ (void)setPushEnable:(BOOL)isEnable completion:(void (^)(NSInteger iResCode))completion;
```

### Call Example
#### Call Description

If don't want to receive JiGuang notification push, custom message push and liveActivity message push, can call this interface.

#### Code Example

```
[JPUSHService setPushEnable:YES completion:^(NSInteger iResCode) {
    if (iResCode == 0) {
      NSLog(@"success");
    }else {
      NSLog(@"fail code:%ld",(long)iResCode);
    }
  }];

```

## Set Whether to Allow Long Connection When Entering Background

### Supported Versions

Starting from v5.9.0 version

### Function Description

 Set whether to allow long connection when entering background. Default is NO, entering background will close long connection, returning to foreground will reconnect.
 Please call before initialization function.

### Interface Definition

```
+ (void)setBackgroundEnable:(BOOL)isEnable;
```

### Call Example
#### Call Description

isEnable: YES: allow, NO: not allow, default is NO, entering background will close long connection, returning to foreground will reconnect.

#### Code Example

```
  [JPUSHService setBackgroundEnable:YES];
```

## Log Level Setting

### Supported Versions

Starting from v1.8.0 version

### Enable Debug Mode

#### Function Description

API used to enable Debug mode, display more log information

#### Interface Definition

```
+ (void)setDebugMode;
```

#### Call Description

When need to understand more debugging information, call API to enable Debug mode

#### Code Example

```
[JPUSHService setDebugMode];
```

### Close Log Information

#### Function Description

API used to close log information (except necessary error information)

#### Interface Definition

```
+ (void)setLogOFF;
```

#### Call Description

When don't need any debugging information, call this API (recommend calling this API when releasing, to block log information, save performance consumption)

#### Code Example

```
[JPUSHService setLogOFF];
```

## Geographic Location Statistics

### Supported Versions

Starting from v1.8.0 version

<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px; padding-bottom: 0;margin-bottom: 0;">
<p>Warm tip: On iOS 11 to pop up dialog box to get geographic location, recommend configuring following 3 keys in info.plist.</p>

<p>NSLocationAlwaysAndWhenInUseUsageDescription</p>
<p>NSLocationAlwaysUsageDescription</p>
<p>NSLocationWhenInUseUsageDescription</p>
</div>

### Statistics User Geographic Information

#### Function Description

API used to statistics user geographic information.

#### Interface Definition

```
+ (void)setLatitude:(double)latitude longitude:(double)longitude;
```

#### Parameter Description

- latitude Geographic location latitude
- longitude Geographic location longitude

#### Call Description

Need to add CoreLocation.framework library, and import <CoreLocation/CoreLocation.h\> header file (#import <CoreLocation/CoreLocation.h \>)

Longitude and latitude need developers to call Apple's geographic location information API to get themselves.

#### Code Example

```
[JPUSHService setLatitude:100.0 longitude:100.0];
```

### Statistics Geographic Location Information

#### Function Description

API used to statistics geographic location information

#### Interface Definition

```
+ (void)setLocation:(CLLocation *)location;
```

#### Parameter Description

- location Current geographic location CLLocation object

#### Call Description

Need to add CoreLocation.framework library, and import <CoreLocation/CoreLocation.h\> header file (#import <CoreLocation/CoreLocation.h\>)

CLLocation object needs developers to call Apple's geographic location information API to get themselves.

#### Code Example

```
Add CoreLocation.framework in Build Phases Link Binary With Libraries
Add NSLocationAlwaysUsageDescription or NSLocationWhenInUseUsageDescription field in application's plist, content is whether allow alert content

# import <CoreLocation/CoreLocation.h>
@interface xxx : UIViewController<CLLocationManagerDelegate>
@property(nonatomic, strong) CLLocationManager *currentLoaction;

- (void)viewDidLoad {
  //Register LocationManager
  _currentLoaction = [[CLLocationManager alloc] init];
  _currentLoaction.delegate = self;
# ifdef __IPHONE_8_0
  if ([[UIDevice currentDevice].systemVersion floatValue] >= 8.0) {
    [_currentLoaction requestAlwaysAuthorization];
  }
# endif
    if ([CLLocationManager locationServicesEnabled]) {
        NSLog(@"Your device's [Settings]-[Privacy]-[Location] has been enabled");
        [_currentLoaction startUpdatingLocation];
    }
    else{
        NSLog(@"Your device's [Settings]-[Privacy]-[Location] has not been enabled yet");
  }
}

# ifdef __IPHONE_6_0
- (void)locationManager:(CLLocationManager *)manager
     didUpdateLocations:(NSArray *)locations {
  if ([[UIDevice currentDevice].systemVersion floatValue] >= 6.0) {
    CLLocation *newLocation = [locations lastObject];
    float longtitude = newLocation.coordinate.longitude;
    float latitude = newLocation.coordinate.latitude;
    [JPUSHService setLocation:newLocation];
    //[JPUSHService setLatitude:latitude longitude:longtitude];
    [manager stopUpdatingLocation];
  }
}
# endif

- (void)locationManager:(CLLocationManager *)manager
    didUpdateToLocation:(CLLocation *)newLocation
           fromLocation:(CLLocation *)oldLocation {
  if ([[UIDevice currentDevice].systemVersion floatValue] < 6.0) {
    float longtitude = newLocation.coordinate.longitude;
    float latitude = newLocation.coordinate.latitude;
    [JPUSHService setLocation:newLocation];
    //[JPUSHService setLatitude:latitude longitude:longtitude];
    [manager stopUpdatingLocation];
  }
}

- (void)locationManager:(CLLocationManager *)manager
       didFailWithError:(NSError *)error{
//Geographic location error handling
}
```

## Set Mobile Number

### Supported Versions

Starting from v3.0.8 version

### Function Description

For SMS supplementary function. After setting mobile number, can implement "Push not reach SMS reach" notification method, improve push arrival rate.

### Implementation Method

#### Interface Definition

```
+ (void)setMobileNumber:(NSString *)mobileNumber completion:(void (^)(NSError *error))completion
```

#### Parameter Description

- mobileNumber Mobile number. Can only start with "+" or number, following content can only contain "-" and numbers, and length cannot exceed 20. If pass nil or empty string is unbind number operation
- completion Response callback. If successful error is empty, if failed error carries error code and error message, specific error codes see error code definition

#### Call Description

This interface call frequency has limit, maximum 3 times within 10s. Recommend calling this interface after successful login. Result information returns asynchronously through completion, can also set completion to nil to not process result information.

#### Code Example

```
[JPUSHService setMobileNumber:@"xxx" completion:^(NSError *error) {
        if (error) {
          NSLog(@"error:%@", error);
        }
        else {
            // success
        }
      }];
```

## Geofence

### Function Description

<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px; padding-bottom: 0;margin-bottom: 0;">
<p>Warm reminder, when using geofence pay attention to first configure location permission, then select Location updates in BackgroundModes.</p>
iOS 11 and above versions must have geographic location Always Use permission to take effect.
</div>
<br>
Geofencing (Geo-fencing) is a new LBS application, is to use a virtual fence to enclose a virtual geographic boundary. When phone enters or leaves a specific geographic area, phone can receive automatic notifications and warnings.

### Inject Geofence Trigger Callback Method

Call this API to inject geofence trigger callback method

#### Supported Versions

Start supporting version: 3.1.2

#### Interface Definition

    + (void)registerLbsGeofenceDelegate:(id<JPUSHGeofenceDelegate>)delegate withLaunchOptions:(NSDictionary *)launchOptions;

#### Parameter Description

- delegate
  - JPUSHGeofenceDelegate type delegate
  - Has three delegate methods callback to developer, specific usage refer to interface description below
- launchOptions
  - NSDictionary type, dictionary passed in application:didFinishlaunchOptions:.

#### Call Description

Call in AppDelegate's application:didFinishlaunchOptions:

```
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    [JPUSHService registerLbsGeofenceDelegate:self withLaunchOptions:launchOptions];
}
```

### Delete Geofence

Call this API to delete geofence

#### Supported Versions

Start supporting version: 3.2.1

#### Interface Definition

    + (void)removeGeofenceWithIdentifier:(NSString *)geofenceId;

#### Parameter Description

- geofenceId
  - String type, geofence id, geofence id is generated when creating geofence.

#### Call Description

```
[JPUSHService removeGeofenceWithIdentifier:@"geofenceId"];
```

### Set 'Inside Circle' Geofence Detection Cycle

Call this API to set 'inside circle' geofence detection cycle, defaults to check once every 15 minutes

#### Supported Versions

Start supporting version: 3.6.0

#### Interface Definition

    + (void)setGeofenecePeriodForInside:(NSInteger)seconds;

#### Parameter Description

- seconds
  - Seconds

#### Call Description

```
[JPUSHService setGeofenecePeriodForInside:30];
```

### Geofence Trigger Callback

Delegate 

Geofence trigger callback

#### Supported Versions

Start supporting version: 3.6.0

#### Interface Definition

- (void)jpushGeofenceRegion:(NSDictionary _)geofence
  error:(NSError _)error;

#### Parameter Description

- geofence
  - Geofence information
- error
  - Error information

### Pull Geofence List Callback

Delegate 

Pull geofence list callback

#### Supported Versions

Start supporting version: 3.6.0

#### Interface Definition

    - (void)jpushCallbackGeofenceReceived:(NSArray<NSDictionary*> *)geofenceList

#### Parameter Description

- geofenceList
  - Geofence list

### Callback Triggered When Entering Geofence

Delegate 

Callback triggered when user enters geofence area.

#### Supported Versions

Start supporting version: 3.1.2, expired in version 3.6.0, new version can directly use jpushGeofenceRegion interface

#### Interface Definition

    - (void)jpushGeofenceIdentifer:(NSString * _Nonnull)geofenceId didEnterRegion:(NSDictionary * _Nullable)userInfo error:(NSError * _Nullable)error;

#### Parameter Description

- geofenceId
  - Geofence unique id
  - NSString string type
- userInfo
  - NSDictionary type.
  - Related display information callback when triggering geofence
- error
  - Error information

### Callback Triggered When Leaving Geofence

Delegate 

Callback triggered when user leaves geofence area.

#### Supported Versions

Start supporting version: 3.1.2, expired in version 3.6.0

#### Interface Definition

    - (void)jpushGeofenceIdentifer:(NSString * _Nonnull)geofenceId didExitRegion:(NSDictionary * _Nullable)userInfo error:(NSError * _Nullable)error;

#### Parameter Description

- geofenceId
  - Geofence unique id
  - NSString string type
- userInfo
  - NSDictionary type.
  - Related display information callback when triggering geofence
- error
  - Error information

### Set Geofence Maximum Monitoring Count

Call this API to set geofence maximum monitoring count, default value is 10

#### Supported Versions

Start supporting version: 3.1.2

#### Interface Definition

    + (void)setGeofeneceMaxCount:(NSInteger)count;

​

#### Parameter Description

- count
  - Type required to be NSInteger type
  - Default value is 10
  - iOS system requires maximum cannot exceed 20, otherwise will report error.

## Notification Permission

### Check Notification Authorization Status

Call this API to check notification authorization status, returns result in block

#### Supported Versions

Start supporting version: 3.2.8

#### Interface Definition

```
+ (void)requestNotificationAuthorization:(void (^)(JPAuthorizationStatus status))completion;
```

#### Parameter Description

- completion
  - Authorization status result returns JPAuthorizationStatus type status value
  - JPAuthorizationStatus type definition see JPushService.h internal declaration

#### Call Description

This interface recommend calling at appropriate time, note when first launching application register remote push, system will pop up prompt box, best to call after user chooses whether to allow.

#### Code Example

```
[JPUSHService requestNotificationAuthorization:^(JPAuthorizationStatus status) {
    // run in main thread, you can custom ui
    NSLog(@"notification authorization status:%lu", status);
    // [self alertNotificationAuthorization:status];
 }];
```

### Jump to System Settings Application Settings Interface

Call this API to jump to system settings application settings interface, returns result in block

#### Supported Versions

Start supporting version: 3.2.8

#### Interface Definition

```
+ (void)openSettingsForNotification:(void (^)(BOOL success))completionHandler NS_AVAILABLE_IOS(8_0);
```

#### Parameter Description

- completionHandler
  - Jump success result return, YES is success, NO is failure

#### Call Description

This interface affected by system jump interface, iOS 8 and above valid, iOS8 and below not supported.

#### Code Example

```
if(@available(iOS 8.0, *)) {
  [JPUSHService openSettingsForNotification:^(BOOL success) {
    NSLog(@"open settings %@", success?@"success":@"failed");
  }];
}
```

### Monitor Notification Authorization Status Return Result

Delegate 

Implement this API to monitor notification authorization status return result

#### Supported Versions

Start supporting version: 3.2.8

#### Interface Definition

```
- (void)jpushNotificationAuthorization:(JPAuthorizationStatus)status withInfo:(NSDictionary *)info;
```

#### Parameter Description

- status
  - JPAuthorizationStatus type, authorization notification status, definition value see JPushService.h internal declaration
- info
  - NSDictionary type, more information, reserved parameter, currently contains type field, can distinguish calling this API method

#### Call Description

This method is one of JPUSHRegisterDelegate protocol methods, needs to set JPUSHRegisterDelegate to take effect.

#### Code Example

```
# pragma mark- JPUSHRegisterDelegate

- (void)jpushNotificationAuthorization:(JPAuthorizationStatus)status withInfo:(NSDictionary *)info {
  NSLog(@"receive notification authorization status:%lu, info:%@", status, info);
  // [self alertNotificationAuthorization:status];
}
```

## Notification Service Extension Related Interfaces

### Supported Versions

Notification Service Extension SDK v1.0.0 (released with JPush iOS SDK 3.0.7 version) and later versions

### Function Description

Use Notification Service Extension SDK to report push delivery and display situation

### Set appkey Interface

jpushSetAppkey:

Set appkey interface, must call in advance

#### Interface Definition

```
+ (void)jpushSetAppkey:(NSString *)appkey
```

#### Parameter Description

- appkey needs to keep consistent with JPush SDK's appkey in main app

### Message Display Statistics

jpushReceiveNotificationRequest:with:

Message display statistics interface, call this interface to report JPush related data in APNs message body

#### Interface Definition

```
+ (void)jpushReceiveNotificationRequest:(UNNotificationRequest *)request with:(void (^)(void))completion
```

#### Parameter Description

- request UNNotificationRequest
- completion Message delivery and display report callback, please execute display APNs and other operations in this callback

### Close Log

setLogOff

Close log  
Default is enabled, recommend closing when releasing to reduce unnecessary IO

#### Interface Definition

```
+ (void)setLogOff
```

## Voip Push

#### Function Description

- After iOS 8 introduced a Voip push based on PushKit framework, can wake up APP when user's APP is killed and execute code.
<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px; padding-bottom: 0;margin-bottom: 0;">
<p>Warning: After iOS 13 Apple no longer allows PushKit application in non-Voip call scenarios, if need to use Pushkit need to access Callkit interface.</p>
</div>

#### Supported Versions

JPush 3.3.2 and later versions, JCore version must be 2.2.4 and later versions

### Submit Token

registerVoipToken:

Submit Token to JiGuang server

#### Interface Definition

```
+ (void)registerVoipToken:(NSData *)voipToken;
```

### Parameter Description

- voipToken System returned Voiptoken

### Handle Voip Message

handleVoipNotification:

Handle received Voip message, for statistics Voip delivery situation

### Interface Definition

```
+ (void)handleVoipNotification:(NSDictionary *)remoteInfo;
```

### Parameter Description

- remoteInfo Message content

## LiveActivity
LiveActivity is a function launched in iOS 16.1.
With ActivityKit framework, you can start real-time activities to see real-time update content from your application in Dynamic Island and lock screen. For example, sports applications allow users to start real-time activities, during matches real-time activities can see information updates at a glance (details refer to [iOS Version Features Guide](/jpush/client/iOS/ios_new_fetures#liveactivity-real-time-activity)).

<br/>

In addition, also need to note: Apple will have quantity limit on LiveActivity push notifications sent per hour. If you have frequent LiveActivity push notification update needs, need to add NSSupportsLiveActivitiesFrequentUpdates entry in info.plist file and set its boolean value to YES (more information please refer to [iOS LiveActivity](https://developer.apple.com/documentation/activitykit/updating-and-ending-your-live-activity-with-activitykit-push-notifications)).

<br/>

* Starting from iOS17.2, Apple allows using push to start a liveactivity, this operation depends on pushToStartToken.
Monitor pushToStartTokenUpdates: function to get liveactivity's pushToStartToken changes and report it to JiGuang.


### Report liveActivity's PushToStartToken (Start token)
Method - registerLiveActivity:pushToStartToken:completion:seq:

Call this API to report liveActivity's pushToStartToken, returns result in block.

#### Supported Versions

Start supporting version: 5.5.0

#### Interface Definition

```          
        + (void)registerLiveActivity:(NSString *)activityAttributes
            pushToStartToken:(nullable NSData *)pushToStartToken
                  completion:(nullable JPUSHLiveActivityTokenCompletion)completion
                        seq:(NSInteger)seq;

```
        
#### Parameter Description

* activityAttributes

  * Property type defined by certain liveActivity


* pushToStartToken

  * pushToStartToken corresponding to this liveactivity

* completion

  *Used for callback to return corresponding status code: 0 is success, other return codes please refer to error code definition. seq is session sequence number passed in when calling

* seq

  * Sequence number passed in when requesting, will be returned as-is in callback

* LiveActivity pushToStartToken Report Callback (Block)

```    

    typedef void (^JPUSHLiveActivityTokenCompletion)(NSInteger iResCode, NSString *iLiveActivityId, NSData *pushToken, NSInteger seq);

```


### Report liveActivity's PushToken

Method - registerLiveActivity:pushToken:completion:seq:

Call this API to report a liveActivity's PushToken, returns result in block.

#### Supported Versions

Start supporting version: 4.9.0

#### Interface Definition

```
   + (void)registerLiveActivity:(NSString *)liveActivityId
                   pushToken:(NSData  * _Nullable)pushToken
                  completion:(JPUSHLiveActivityTokenCompletion _Nullable )completion
                         seq:(NSInteger)seq;
```

#### Parameter Description

* liveActivityId

    * Cannot set nil, liveActivityId maximum 64 bytes.
    * Identifies a certain liveActivity, defined by developer, recommend unique. JiGuang determines target group through this liveActivityId. This type must be NSString type.
    * When liveActivity's pushToken changes, please call this interface to report in time.
    * When liveActivity ends, please call this interface to report to SDK, pushToken pass nil.

* pushToken

    * pushToken corresponding to this liveactivity.

* completion 

    * Used for callback to return corresponding status code: 0 is success, other return codes please refer to error code definition. seq is session sequence number passed in when calling

* seq

    * Sequence number passed in when requesting, will be returned as-is in callback

### LiveActivity PushToken Report Callback (Block) 
    typedef void (^JPUSHLiveActivityTokenCompletion)(NSInteger iResCode, NSString *iLiveActivityId, NSData *pushToken, NSInteger seq);


[0]: https://developer.apple.com/library/content/documentation/NetworkingInternet/Conceptual/RemoteNotificationsPG/index.html#//apple_ref/doc/uid/TP40008194-CH3-SW1
[1]: https://github.com/ylechelle/OpenUDID


## Extended Business Related Settings

### Supported Versions

Starting from v5.3.0 version

### Interface Definition

```
+ (void)setCollectControl:(JPushCollectControl *)control;
```
### Call Example
#### Call Description

Use this interface to control SDK's data collection.
Configurable data collection items, see JPushCollectControl.

#### Call Example

```
  JPushCollectControl *control = [[JPushCollectControl alloc] init];
  control.gps = NO; // Set to NO, close geofence push. Default is YES.
  [JPUSHService setCollectControl:control];

```

## Set User Segmentation Push Function Switch

### Supported Versions

Starting from v5.4.0 version

### Interface Definition

```
+ (void)setSmartPushEnable:(BOOL)isEnable;
```
### Call Example
#### Call Description

Set user segmentation push function switch. YES: enable, NO: disable, default is enabled.

#### Call Example

```
  [JPUSHService setSmartPushEnable:YES];
```

## Set Application Data Insights Extended Function Switch

### Supported Versions

Starting from v5.7.0 version

### Interface Definition

```
+ (void)setDataInsightsEnable:(BOOL)isEnable;
```
### Call Example
#### Call Description

Set application data insights extended function switch. YES: enable, NO: disable, default is enabled.

#### Call Example

```
  [JPUSHService setDataInsightsEnable:YES];
```


## Page Statistics (Deprecated)

### Supported Versions

Starting from r1.7.0 version.

<div style="font-size:13px;background: #ffa07a;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px; padding-bottom: 10;margin-bottom: 0;">
This series of api functions on JPush has been deprecated.
</div>

### Function Description

This API is used for "user specified page usage duration" statistics, and report to server, display to developers on Portal. Page statistics integration correct, can get correct page access path, access depth (PV) data.

### API

#### Interface Definition

    + (void)startLogPageView:(NSString*)pageName;
    + (void)stopLogPageView:(NSString*)pageName;
    + (void)beginLogPageView:(NSString*)pageName duration:(int)seconds;

#### Parameter Description

- pageName Page custom name that needs statistics
- duration Custom page time

#### Call Description

Should add startLogPageView and stopLogPageView in all pages' viewWillAppear and viewWillDisappear that need statistics to statistics current page dwell time.

<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px; padding-bottom: 0;margin-bottom: 0;">
<p>Or directly use beginLogPageView to custom add page and time information.</p>
</div>

### Code Example

    - (void)viewWillAppear:(BOOL)animated
        {
            [super viewWillAppear:animated];
            [JPUSHService startLogPageView:@"PageOne"];
        }
    - (void)viewWillDisappear:(BOOL)animated
        {
            [super viewWillDisappear:animated];
            [JPUSHService stopLogPageView:@"PageOne"];
        }  
    －(void)trackView
       {
           [JPUSHService beginLogPageView:@"PageTwo" duration:10];
       }

