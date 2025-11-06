# iOS Notification Click Jump
Deliver additional parameters when pushing, client gets parameters and performs corresponding business jump logic.
## Server Side Usage
### Console Usage
![](https://img.jiguang.cn/docs/2023/jpush/practice/assets/16539793432334.jpg)


### API Usage
| Keyword | Type | Option | Meaning | Description |
| --- | --- | --- | --- | --- |
| extras | JSON Object | Optional | Additional fields | Customize Key / value information here for business use. |

```
"ios": {
    "alert": "hello, JPush!",
    "badge": 1,
    "extras": {
        "news_id": 134,
        "my_key": "a value"
    }
}
```

## Client Get Parameters
### Notification
When iOS device receives notification push (APNs), when user clicks push notification to open application, application handles differently based on running state:

- App running in foreground:

```
- (void)jpushNotificationCenter:(UNUserNotificationCenter *)center willPresentNotification:(UNNotification *)notification withCompletionHandler:(void (^)(NSInteger options))completionHandler {
  NSDictionary * userInfo = notification.request.content.userInfo;
  
  UNNotificationRequest *request = notification.request; // Request received from push
  UNNotificationContent *content = request.content; // Message content received from push
  
  NSNumber *badge = content.badge;  // Badge of push message
  NSString *body = content.body;    // Push message body
  UNNotificationSound *sound = content.sound;  // Sound of push message
  NSString *subtitle = content.subtitle;  // Subtitle of push message
  NSString *title = content.title;  // Title of push message
  
  if([notification.request.trigger isKindOfClass:[UNPushNotificationTrigger class]]) {
    [JPUSHService handleRemoteNotification:userInfo];
    NSLog(@"iOS10 received remote notification in foreground:%@", [self logDic:userInfo]);

    [rootViewController addNotificationCount];
  }
  else {
    // Identified as local notification
    NSLog(@"iOS10 received local notification in foreground:{\nbody:%@，\ntitle:%@,\nsubtitle:%@,\nbadge：%@，\nsound：%@，\nuserInfo：%@\n}",body,title,subtitle,badge,sound,userInfo);
  }
  completionHandler(UNNotificationPresentationOptionBadge|UNNotificationPresentationOptionSound|UNNotificationPresentationOptionAlert); // Need to execute this method, choose whether to alert user, can set Badge、Sound、Alert three types
}

```

- App in background (need to click notification to trigger callback):

```
- (void)jpushNotificationCenter:(UNUserNotificationCenter *)center didReceiveNotificationResponse:(UNNotificationResponse *)response withCompletionHandler:(void(^)(void))completionHandler {
  
  NSDictionary * userInfo = response.notification.request.content.userInfo;
  UNNotificationRequest *request = response.notification.request; // Request received from push
  UNNotificationContent *content = request.content; // Message content received from push
  
  NSNumber *badge = content.badge;  // Badge of push message
  NSString *body = content.body;    // Push message body
  UNNotificationSound *sound = content.sound;  // Sound of push message
  NSString *subtitle = content.subtitle;  // Subtitle of push message
  NSString *title = content.title;  // Title of push message
  
  if([response.notification.request.trigger isKindOfClass:[UNPushNotificationTrigger class]]) {
    [JPUSHService handleRemoteNotification:userInfo];
    NSLog(@"iOS10 received remote notification:%@", [self logDic:userInfo]);
    [rootViewController addNotificationCount];

  }
  else {
    // Identified as local notification
    NSLog(@"iOS10 received local notification:{\nbody:%@，\ntitle:%@,\nsubtitle:%@,\nbadge：%@，\nsound：%@，\nuserInfo：%@\n}",body,title,subtitle,badge,sound,userInfo);
  }
  
  completionHandler();  // System requires executing this method
}
```

- App not started state:

```
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions; 
// apn content acquisition:
NSDictionary *remoteNotification = [launchOptions objectForKey: UIApplicationLaunchOptionsRemoteNotificationKey]
```

### Custom Message
> - Can only receive custom message push when APP is running in foreground.
> - Get user pushed custom message content and title and additional fields etc. from JPush server.

**Implementation Method**<br />Getting iOS push content needs to register notification in delegate class and implement callback method.<br />Add following code in method- (BOOL)application:(UIApplication _)application didFinishLaunchingWithOptions:(NSDictionary _) launchOptions:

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
    NSString *customizeField1 = [extras valueForKey:@"customizeField1"]; //Extras additional field passed by server, key is defined by yourself  
}
```
