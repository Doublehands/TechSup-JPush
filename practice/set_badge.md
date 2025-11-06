# How to Implement Badge Number
## Channel Support Description
Due to limitations of different phone systems, only some channels support badge display, support situation as follows:
| Phone Type | JiGuang Channel | Vendor Channel | Need Configuration |
| --- | --- | --- | --- |
| iOS | - | Support | Yes |
| Huawei | Support​ | Support | Yes |
| Honor | Support​ | Support | Yes |
| Xiaomi | Support | Support | No |
| vivo | Support | Support | Yes |
| OPPO | Not support | Support | Yes |
| Meizu | Not support | Not support | - |

> Note: Only JPush SDK 4.4.0 and above versions support vivo badge.

## iOS Badge
 JPush encapsulates badge function, allows application to upload badge value to JPush server, JPush backend helps manage push badge value corresponding to each user, simplifying push badge setting operation.
### Supported Versions
Start supporting version: 1.7.4
### Upload Local Badge Value
Set badge value stored in JPush server, interface as follows:
```
+ (BOOL)setBadge:(int)value
```

- value value range: [0,99999]
- Locally still need to call `[application setApplicationIconBadgeNumber:0] ` function to set badge value displayed on icon.

### Server Side Settings
Server side needs to set badge value under ios field when pushing.

| Keyword | Type | Option | Meaning | Description |
| --- | --- | --- | --- | --- |
| badge | int | Optional | <div style="width: 50pt">Application Badge</div> | <li>Can be set to N, +N, -N, N value range is [0,99]. If uploaded badge value value is 10, indicates badge will be set to N, 10+N, 10-N (value defaults to clear badge when less than 0).<li>Is 0 or empty string, indicates clear badge.<li>If not filled, indicates not change badge number.<li>JPush official server-side SDK will default fill badge value as "+1", details refer to: <a href="https://community.jiguang.cn/article/464967">badge +1</a>. |

```
//Server side sends json message string
{
    "notification": {
        "ios": {
            "alert": "hello, JPush!",
            "badge": "+1" //Can pass value N, +N, -N, 0 indicates clear.
        }
    }
}
```


### Clear Badge
1.When clicking notification, client needs to call native interface `setApplicationIconBadgeNumber` to clear local badge display value.

```
- (void)applicationWillEnterForeground:(UIApplication *)application {
  [application setApplicationIconBadgeNumber:0];
  [application cancelAllLocalNotifications];
}
```

2.Clear badge value stored in JPush server, that is` [setBadge:0]`, interface as follows:

```
+ (void)resetBadge
```

## Huawei/Honor Badge
### Supported Versions
Huawei start supporting version: 3.3.6
Honor start supporting version: 4.7.0
### Client Configuration
Huawei devices EMUI 8.0 and above, Honor devices Magic UI 5.0+ support badge number display, need to configure specified permission in AndroidManifest.xml:

```
<uses-permission android:name="com.huawei.android.launcher.permission.CHANGE_BADGE "/>
<uses-permission android:name="com.hihonor.android.launcher.permission.CHANGE_BADGE" />
```

### Console Settings
If integrated vendor channel, need to go to [Message Push]-[Push Settings]-[Integration Settings]-[Huawei/Honor] click edit to configure application entry Activity class. Note must be application entry Activity class, and Honor and Huawei vendor configuration must be consistent, otherwise cannot display badge.<br />![](https://img.jiguang.cn/docs/2023/jpush/practice/assets/16444801314570.jpg)

### Server Side Settings
After completing client and console configuration, when server side pushes, configure badge_class, badge_add_num or badge_set_num fields under android field, then can display badge.
>- badge_add_num indicates setting badge number cumulative value, cumulate on basis of original badge.
>- badge_set_num indicates setting badge number fixed value.

| Keyword | Type | Option | Meaning | Description |
| --- | --- | --- | --- | --- |
| badge_add_num | int | Optional | Set badge number cumulative value, cumulate on basis of original badge |<li> This property currently only takes effect for Huawei EMUI 8.0 and above, Xiaomi MIUI 6 and above, vivo, Honor devices. <li> If this field is not filled, indicates not change badge number. <li> Value range is: 1-99, if set number within value range, badge_add_num data configured for next notification bar message will be added to original badge quantity, suggest setting value to 1.<br/> Example: badge_add_num value is 1, original badge number is 2, after sending this badge message, application badge number displays as 3.<li> For Huawei / Honor channel, if badge_set_num and badge_add_num both exist, use badge_set_num as standard.|
| badge_set_num | int | Optional | Set badge number fixed value |<li> This property currently only takes effect for Huawei EMUI 8.0 and above, Honor devices when using vendor channel. If badge_set_num and badge_add_num both exist, use badge_set_num as standard.  <li> Value range is: 0-99, if set number within value range, badge_set_num number configured for corresponding next notification bar message is badge value. Example: badge_set_num value is 1, regardless of application's previous badge number, after sending this badge message, application badge number all displays as 1. |
| badge_class | string | Optional | <div style="width: 60pt"> Application entry Activity class corresponding to desktop icon, such as "com.test.badge.MainActivity"</div> | <li>Only takes effect when Huawei and Honor channel push, if this value fills in non-main Activity class, follows vendor limitation logic.<li>If need to implement badge cumulative function, need to use with badge_add_num, both need to coexist, missing one will not work.<li>If need to implement badge fixed value function, need to use with badge_set_num, both need to coexist, missing one will not work.</td> |

```
//Server side sends json message string
{
    "notification": {
        "android": {
            "alert": "hello, JPush!",
            "badge_add_num": 1, //Badge increase value, value range 1-99
            "badge_set_num": 1, //Badge fixed value, value range 0-99
            "badge_class": "com.test.badge.MainActivity", //Default is APP's main Activity
        }
    }
}
```



### Clear Badge
When clicking notification, client needs to manually clear badge number:
#### Interface Definition

```java
public static void setBadgeNumber(Context context, int num)
```

#### Parameter Description

- context is application's ApplicationContext
- num new badge number, passing negative number will be corrected to 0

Example as follows:

```
JPushInterface.setBadgeNumber(this,0);
```

## Xiaomi Badge
Xiaomi MIUI 6 and above devices support badge number, Xiaomi system automatically handles badge number display function, default receives notification +1 processing, opens App to clear.
## vivo Badge
> vivo devices only support displaying badge when using JiGuang channel.

### Supported Versions
Start supporting version: 4.4.5
### Client Configuration
1.vivo needs to configure specified permission in AndroidManifest.xml:

```
<uses-permission android:name="com.vivo.notification.permission.BADGE_ICON" /> />
```

2."Desktop Icon Badge" defaults to closed, requires user to manually open.

- Open path: "Settings"-"Notification and Status Bar"-"Application Notification Management"-Application Name-"Desktop Icon Badge".
- Applications that haven't successfully accessed "Desktop Icon Badge" have no "Desktop Icon Badge" option.
- Depending on OS version differences, "Desktop Icon Badge" name may be "Application Icon Mark" or "Desktop Badge".

3.Only when using JiGuang channel, with `onNotifyMessageArrived` callback premise, badge can take effect.
### Server Side Settings
After completing client configuration, when server side pushes, configure badge_add_num and badge_class fields under android field, then can display badge.

| Keyword | Type | Option | Meaning | Description |
| --- | --- | --- | --- | --- |
| badge_add_num | int | Optional | Badge number, value range 1-99 | <li> If this field is not filled, indicates not change badge number; <li> If set number within value range, badge_add_num data configured for next notification bar message will increase with previous badge quantity.<br/>Suggest badge_add_num configure as 1; Example: badge_add_num configure 1, application's previous badge number is 2, after sending this badge message, application badge number displays as 3. |

```
//Server side sends json message string
{
    "notification": {
        "android": {
            "alert": "hello, JPush!",
            "badge_add_num": 1, //Badge increase value, value range 1-99
            "badge_class": "com.test.badge.MainActivity", //Default is APP's main Activity
        }
    }
}
```

### Clear Badge
When clicking notification, client needs to manually clear badge number:
#### Interface Definition

```java
public static void setBadgeNumber(Context context, int num)
```

#### Parameter Description

- context is application's ApplicationContext
- num new badge number, passing negative number will be corrected to 0

Example as follows:

```
JPushInterface.setBadgeNumber(this,0);
```
