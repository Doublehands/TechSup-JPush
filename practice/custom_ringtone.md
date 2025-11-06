# How to Implement Custom Ringtone
Both notifications and custom messages support custom ringtones, implementation methods as follows:

| Message Type | Implementation Method | Notes |
| --- | --- | --- |
| Notification |  <div style="width: 220pt">1. Client creates custom channel and sets custom ringtone. 2. Server side specifies channel ID (channel_id) for push delivery.</div> | Only some vendor channels support custom ringtones, details refer to [Supported Channels Description](#supported-channels-description). |
| <div style="width: 60pt">Custom Message</div> | After client receives custom message callback, handles ringing logic by itself. | Custom message callback depends on JiGuang Push long connection, App must be online to receive custom messages, otherwise cannot handle broadcast logic. |

## Supported Channels Description
| Message Type |  <div style="width: 120pt">Channel</div> | Note |
| --- | --- | --- |
| Notification | <li>JiGuang Channel<li>FCM Channel<li>OnePlus OPPO Channel<li>Xiaomi Channel<li>Huawei Channel<li>APNs Channel<br /> | <li>Xiaomi needs to apply and create on Xiaomi official website.<li>Huawei only [data processing location](https://developer.huawei.com/consumer/cn/doc/development/HMSCore-Guides/android-config-agc-0000001050170137#section3380135485) in overseas regions supports channel id, China region needs to deliver Huawei's sound and default_sound fields to set custom ringtone.<li>Other channels directly create channel with custom ringtone, bring channel_id when pushing for delivery.<br /> |
| <div style="width: 60pt">Custom Message</div> | <li>JiGuang Channel</li> | Custom message callback depends on JiGuang Push long connection, App must be online to receive custom messages, otherwise cannot handle broadcast logic. |

> Starting from Android 8.1 (API level 27), applications cannot make notification sounds more than once per second. If your app posts multiple notifications within one second, they will all display as expected, but only the first notification per second will make a sound.

## JiGuang/OPPO/FCM Channel Notification Implementation
### Client Settings
1.Place sound file under project src/main/res/raw, this file corresponds to sound field specified by server side (adapts to systems below 8.0).<br />
2.Create channel and set sound, details refer to [NotificationChannel Configuration](/jpush/client/Android/android_api#notificationchannel-configuration).

```
private void initChannel(){if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {NotificationManager nm = (NotificationManager) getSystemService(Context.NOTIFICATION_SERVICE);
            if (nm != null){NotificationChannelGroup notificationChannelGroup = new NotificationChannelGroup("MyGroupId", "Custom Notification Group");
                nm.createNotificationChannelGroup(notificationChannelGroup);

                NotificationChannel notificationChannel = new NotificationChannel("m_channel123", "Custom Notification 1", NotificationManager.IMPORTANCE_HIGH);
                notificationChannel.setGroup("MyGroupId");
                notificationChannel.enableLights(true);
                notificationChannel.enableVibration(true);
                notificationChannel.setSound(Uri.parse("android.resource:// package name /raw/ ringtone file name"), null); 

                nm.createNotificationChannel(notificationChannel);
            }
        }
    }
```

### Server Side Settings
When pushing, need to configure sound and channel_id fields under notification, channel_id needs to be consistent with [channel created by client](#client-settings).

| Keyword | Type | Option | Meaning | Description |
| --- | --- | --- | --- | --- |
| sound | String | Optional | Fill in ringtone file name under /res/raw/ path in Android project, no file extension needed | Note: For Android 8.0 and above, when channel_id is passed, this property does not take effect. |
| channel_id | String | Optional | Notification bar message classification | No more than 1000 bytes, starting from Android 8.0 can perform [NotificationChannel Configuration](/jpush/client/Android/android_api#notificationchannel-configuration), here specify notification bar display effect according to channel_id. |

Example as follows:

```java
{
    "notification": {
        "android": {
            "alert": "message alert",
            "title": "title", // If both sound and channel_id are passed, channel_id's ringtone will take precedence
            "sound": "coin", //Value requirements please see field description in above table
            "channel_id": "m_channel123"
        }
    }
}
```

## Xiaomi Channel Notification Implementation
Starting from February 1, 2023, Xiaomi Push divides messages into two categories: "Private Message" and "Public Message", message category is distinguished by Channel, and on Android 8.0 and above versions notification effect also follows Channel effect, setting custom ringtone when sending messages will not take effect, need to set custom ringtone when creating new Channel.​
### Channel Application Method
Application method can refer to Xiaomi official documentation [channel application and access method](https://dev.mi.com/console/doc/detail?pId=2422#_2).

### Server Side Processing
When pushing, specify channel_id field under notification for delivery.


When pushing, specify options.third_party_channel.xiaomi.channel_id field for delivery.

| Keyword | Type | Option | Meaning | Parent Item |Description |
| --- | --- | --- | --- | --- | --- |
| classification | int | Optional | Message type classification |options|JiGuang does not judge or calibrate specified message type, will adapt Android vendor channel with message type specified by developer. Default is 0 if not filled.<li>0: Represents operational message.<li>1: Represents system message.|
| channel_id | string | Optional | android notification channel_id |options.third_party_channel.xiaomi | <li>No more than 1000 bytes, starting from Android 8.0 can perform [NotificationChannel Configuration](/jpush/client/Android/android_api#notificationchannel-configuration), here specify notification bar display effect according to channel ID.<li>android also has channel_id field, takes effect for JiGuang channel and supported vendor channels.<li>If this field is not filled, use channel id field defined in android. If this field is filled, prioritize using this field.|

Example as follows:
```java
{
    "options": {
        "classification":1,
        "third_party_channel": {
            "xiaomi": {
                "channel_id": "channel id registered on Xiaomi push platform"
            }
        }
    }
}
```

## Huawei Channel Notification Implementation
According to message content, Huawei Push classifies notifications into two major categories: Service & Communication and Information & Marketing, and differentially manages reminder methods and message styles for different category messages, specifically as follows:

| Message Type | Service & Communication | Information & Marketing |
| --- | --- | --- |
| Push Content | Includes social communication messages and service reminder messages. | Includes information messages and marketing messages, refers to activity information, content recommendations, information etc. sent by operators to users. |
| Reminder Method (EMUI 10.0 and above) | Lock screen, ringtone, vibration | Silent notification, only displays message in pull-down notification bar |
| Message Style | Text + small image | Only text |
| Configuration Method | Need to apply to Huawei for self-classification permission, after audit approval will trust classification information provided by developer, messages do not go through intelligent classification. | Default |

**Note: Starting from November 2021, if your application's data processing location applied on Huawei official website is China region, channel_id field is invalid, so Huawei channel only overseas regions can use channel_id to implement custom ringtone.**
![](https://img.jiguang.cn/docs/2023/jpush/practice/assets/16449135579407.jpg)

> - Custom channel function no longer applies to applications with [data processing location](https://developer.huawei.com/consumer/cn/doc/development/HMSCore-Guides/android-config-agc-0000001050170137#section3380135485) in China region, your push messages will be classified as [Service & Communication](https://developer.huawei.com/consumer/cn/doc/HMSCore-Guides/message-classification-0000001149358835#section5101818813) or [Information & Marketing](https://developer.huawei.com/consumer/cn/doc/HMSCore-Guides/message-classification-0000001149358835#section174056776) messages according to intelligent classification system or message self-classification permission confirmed message level.
> - Silent notification refers to message arriving at terminal with no vibration, ringtone, status bar icon, pop-up and lock screen, only displays in pull-down notification bar interface.
> - Corresponding channel switch control and reminder method on user terminal determine message final reminder method.

### China Region Settings
If your application's data processing location applied on Huawei official website is China region, can implement custom ringtone by carrying sound and default_sound fields when server side first pushes [Service & Communication message](https://developer.huawei.com/consumer/cn/doc/HMSCore-Guides/message-classification-0000001149358835#section5101818813) to application, sound, default_sound and importance parameters are all under option.third_party_channel.huawei field.<br/>
> Note: Since ringtone is property of notification channel, ringtone is only valid when first creating channel (setting sound), cannot be modified subsequently.
#### Server Side Settings

| Keyword | Type | Option | Meaning | Parent Item |Description |
| --- | --- | --- | --- | --- |--- |
| classification | int | Optional | Message type classification |options|JiGuang does not judge or calibrate specified message type, will adapt Android vendor channel with message type specified by developer. Default is 0 if not filled.<li>0: Represents operational message.<li>1: Represents system message (Service & Communication message).|
| sound | string | Optional | Huawei custom ringtone | options.third_party_channel.huawei |<li>Ringtone file must be placed under application's /res/raw path, for example "/res/raw/shake.mp3", corresponding sound value parameter is "/raw/shake", no extension needed, supported formats include MP3, WAV, MPEG etc.<li>Only valid when first pushing Service & Communication message to application, needs to be used together with default_sound.  |
| default_sound | boolean | Optional | Huawei default ringtone control switch |options.third_party_channel.huawei |When setting custom ringtone, used together with sound field, and default_sound value set to false. Note: Since ringtone is property of notification channel, custom ringtone is only valid when first creating channel (setting sound), cannot be modified subsequently.<li>true: Use system default ringtone.<li>false: Use sound custom ringtone.|
| importance | string | Optional | Huawei notification bar message intelligent classification | options.third_party_channel.huawei |<li>When value is "LOW", indicates message is Information & Marketing type.<li>When value is "NORMAL", indicates message is Service & Communication type.|

```java
{
    "platform": "all",
    "audience": {
        "registration_id": ["1104a8979278ae64e75"]
    },
    "notification": {
        "android": {
            "alert": "message alert"
        }
    },
    "options": {
        "classification":1,//Indicates message is Service & Communication type
        "third_party_channel": {
            "huawei": {
                "sound":"******",  //Value requirements please see field description in above table
                "default_sound":false,
                "importance": "NORMAL"//Indicates message is Service & Communication type
            }
        }
    }
}
```

### Overseas Region Settings
#### Client Settings
If your application's data processing location applied on Huawei official website is non-China region, can use custom channel to set custom ringtone, client settings details refer to [Create Custom Channel](#client-settings).
#### Huawei Self-classification Permission Application
After creating channel, need to apply for Service & Communication type notifications, application details see [Huawei Message Classification Management Scheme](https://developer.huawei.com/consumer/cn/doc/development/HMSCore-Guides/message-classification-0000001149358835).
> - If application does not have self-classification permission, application's push messages will be automatically classified through intelligent classification.
> - If application has self-classification permission, will trust classification information provided by developer, messages do not go through intelligent classification.

#### Server Side Settings
After message classification application audit passes, can specify channel_id and importance parameters under options.third_party_channel.huawei field for delivery.

| Keyword | Type | Option | Meaning | Description |
| --- | --- | --- | --- | --- |
| channel_id | string | Optional | Notification bar message classification | No more than 1000 bytes, starting from Android 8.0 can perform [NotificationChannel Configuration](/jpush/client/Android/android_api#notificationchannel-configuration), here specify notification bar display effect according to channel_id.|
| importance | string | Optional | Huawei notification bar message intelligent classification | <li>When value is "LOW", indicates message is Information & Marketing.<li>When value is "NORMAL", indicates message is Service & Communication.|

```java
{
    "platform": "all",
    "audience": {
        "registration_id": ["1104a8979278ae64e75"]
    },
    "notification": {
        "android": {
            "alert": "message alert"
        }
    },
    "options": {
        "third_party_channel": {
            "huawei": {
                "channel_id": "custom channel id"
                "importance": "NORMAL"//Indicates message is Service & Communication type
            }
        }
    }
}
```

## APNs Channel Notification Implementation

### Format Requirements
- Format must be one of Linear PCM, MA4 (IMA/ADPCM), alaw, μLaw, and duration requirement is under 30s, otherwise will be system default ringtone, details see [official developer documentation](https://developer.apple.com/documentation/usernotifications/unnotificationsound#2943048).

### Client Settings
Client needs to import sound file into project, operation steps: Select project Target -> Build Phrases -> Copy Bundle Resources
![jpush_ios_v](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_voice.png)

### Server Side Settings
Need to specify sound parameter under iOS platform, specific value passed is sound file name + extension.

| Keyword | Type | Option | Meaning | Description |
| --- | --- | --- | --- |--- |
| sound | string or JSON Object | Optional |Ringtone | Notification alert sound or warning notification. Specific description as follows:<li> Normal notification: string type. If no this field, then this message has no sound alert; has this field, if found specified sound then plays that sound, otherwise plays default sound. If this field is empty string, iOS 7 is default sound, iOS 8 and above systems is no sound. Description: JPush official SDK will default fill sound field, provide another method to close sound, details check each SDK's source code.<li>Warning notification: JSON Object. Supports official defined [payload](https://developer.apple.com/documentation/usernotifications/setting_up_a_remote_notification_server/generating_a_remote_notification#2990112) structure, in this structure includes critical, name and volume and other officially supported keys.|

```java
{
    "platform": "all",
    "audience": {
        "registration_id": [
            "1104a8979278ae64e75"
        ]
    },
    "notification": {
        "ios": {
            "alert": "hello, JPush!",
            "sound": "sound.caf",
        }
    },
    "options": {
        "apns_production": false
    }
}
```


## Custom Message Implementation
If need to dynamically broadcast custom ringtone, can deliver custom message, client handles play logic by itself in custom message callback.

**Android Platform:**<br />
```
import cn.jpush.android.service.JPushMessageService;

public class PushMessageService extends JPushMessageService {
    private static final String TAG = "PushMessageService";
    @Override
    public void onMessage(Context context, CustomMessage customMessage) {Log.e(TAG,"[onMessage]"+customMessage);
        // Handle broadcast in this callback

  }
```
**iOS Platform:**
<br />Getting iOS push content needs to register notification in delegate class and implement callback method.<br />Add following code in method- (BOOL)application:(UIApplication _)application didFinishLaunchingWithOptions:(NSDictionary _) launchOptions:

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
