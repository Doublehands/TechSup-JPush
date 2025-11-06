# iOS Notification Permission Category Description
## Scheduled Notification Summary
iOS 15 introduced the Scheduled Notification Summary feature, which ensures important information is received promptly while greatly reducing interruptions during work.
- Immediate Push: After APNs delivers the notification to the device, the system will immediately push the message.
- Scheduled Notification Summary: According to the user's set schedule, notifications received throughout the day are consolidated for convenient quick review. The summary is intelligently sorted by priority, placing the most relevant notifications at the top.

### Setup Method
1. Enable "Scheduled Summary" in "Settings - Notifications".<br/>

<img src=assets/16727283769430.jpg width=50% /><br/>

2. Set the time to receive summaries and which apps to include in the summary.<br/>
<img src=assets/16727291858956.jpg width=50% /><br/>


3. After successful setup, two options will appear in the "Notification Delivery" section of the corresponding App's notification interface: "Immediate Push" and "Scheduled Notification Summary".

4. Select "Scheduled Notification Summary". If the "Time Sensitive Notifications" feature is not enabled, pushes will only display at the set times.<br/>
<img src=assets/16727285401920.jpg width=50% /><br/>

## Always Deliver Immediately
Time Sensitive Notifications and Communication Notifications do not belong to scheduled notification summaries. To always deliver immediately, you can enable Time Sensitive Notifications and Communication Notifications features.
> After enabling Communication Notifications, users can customize the image on the left side of the notification.

<img src=assets/16727294139438.jpg width=50% /><br/>

### Time Sensitive Notifications
#### Apply for Permission
1. Enable Targets -> Capabilities -> Time Sensitive Notifications option. 
![](https://img.jiguang.cn/docs/2023/jpush/practice/assets/16727305727874.jpg)

2. Enable the Time Sensitive Notifications feature for your APP on the Apple developer website.<br/>
<img src=assets/16727308607779.jpg width=60% /><br/>

#### Get Switch Status

```
@property (NS_NONATOMIC_IOSONLY, readonly) UNNotificationSetting timeSensitiveSetting API_AVAILABLE(macos(12.0), ios(15.0), watchos(8.0)) API_UNAVAILABLE(tvos);
```
Example:
```
UNUserNotificationCenter *center = [UNUserNotificationCenter currentNotificationCenter];

    [center getNotificationSettingsWithCompletionHandler:^(UNNotificationSettings * _Nonnull settings) {

        NSLog(@"%ld",(long)settings.timeSensitiveSetting);

    }];
```

### Communication Notifications
1. Enable Targets -> Capabilities -> Communication Notifications option.<br/> 
![](https://img.jiguang.cn/docs/2023/jpush/practice/assets/16727314417257.jpg)<br/>
2. Enable the Communication Notifications feature for your APP on the Apple developer website.<br/>
![](https://img.jiguang.cn/docs/2023/jpush/practice/assets/16727315105197.jpg)<br/>

3. In the infoplist file, add a key named NSUserActivityTypes with an array value containing INSendMessageIntent and INStartCallIntent.<br/>
![](https://img.jiguang.cn/docs/2023/jpush/practice/assets/16727365826699.jpg)

#### Get Switch Status
```
@property (NS_NONATOMIC_IOSONLY, readonly) UNNotificationSetting directMessagesSetting API_AVAILABLE(macos(12.0), ios(15.0), watchos(8.0)) API_UNAVAILABLE(tvos);
```

## Display App Notification Settings
To display "App Notification Settings" at the bottom of the APP's notification settings page, you can add JPAuthorizationOptionProvidesAppNotificationSettings when requesting APNs permissions.
> This feature was added in iOS 12.

![](https://img.jiguang.cn/docs/2023/jpush/practice/assets/16727321940885.jpg)
