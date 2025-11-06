# How to Implement Icon Settings
This document aims to guide users on how to set notification bar small icon, right-side icon and large image.<br />
<img src=assets/16450702979305.jpg width=50% />

##  iOS
### Small Icon
Enter Images.xcassets-AppIcon, set iPhone Notification icon, sizes are 40 x 40px and 60 x 60px respectively.

![](https://img.jiguang.cn/docs/2023/jpush/practice/assets/16450702738204.jpg)

> Additionally, for iOS you can also use server side to dynamically deliver relevant parameters, and cooperate with client code operation to achieve dynamic change of small icon effect, refer to: [iOS Push Dynamic Setting Small Icon](https://go48pg.yuque.com/go48pg/pa41sm/ql7sveloytztoegx?singleDoc#).

### Right-side Icon / Large Image
> When App is in foreground receives push pop-up, pull down message to view large image, no large image display in other situations.

#### Supported Versions
Starting from JPush iOS SDK v2.1.9, iOS 10 support.
#### Client Settings

- Create a Service Extension service, details refer to [iOS 10 Service Extension](/jpush/client/iOS/ios_new_fetures/#ios-10-service-extension).
- Import jpush-extension-ios-xxx.xcframework file into your Service Extension project. (Note: jpush extension SDK 2.0.0 and below versions please import both jpush-extension-ios-xxx.a and JPushNotificationExtensionService.h files into your Service Extension project)
- Add Framework: libz.tbd and libresolv.tbd.
- Call [jpushSetAppkey:] method to set your appkey, please note appkey here should be same as your JiGuang application's appkey.
- Get image link in [didReceiveNotificationRequest:] callback method, details refer to SDK demo, example as follows:

```
- (void)didReceiveNotificationRequest:(UNNotificationRequest *)request withContentHandler:(void (^)(UNNotificationContent * _Nonnull))contentHandler {
  self.contentHandler = contentHandler;
  self.bestAttemptContent = [request.content mutableCopy];
  self.bestAttemptContent.title = [NSString stringWithFormat:@"%@ [NotificationService]", self.bestAttemptContent.title];
  
  NSString * attachmentPath = self.bestAttemptContent.userInfo[@"my-attachment"];
  //if exist
  if (attachmentPath) {
    //download
    NSURL *fileURL = [NSURL URLWithString:attachmentPath];
    [self downloadAndSave:fileURL handler:^(NSString *localPath) {if (localPath) {UNNotificationAttachment * attachment = [UNNotificationAttachment attachmentWithIdentifier:@"myAttachment" URL:[NSURL fileURLWithPath:localPath] options:nil error:nil];
        self.bestAttemptContent.attachments = @[attachment];
      }
      [self apnsDeliverWith:request];
    }];
  }else{[self apnsDeliverWith:request];
  }
}

- (void)downloadAndSave:(NSURL *)fileURL handler:(void (^)(NSString *))handler {NSURLSession * session = [NSURLSession sharedSession];
  NSURLSessionDownloadTask *task = [session downloadTaskWithURL:fileURL completionHandler:^(NSURL * _Nullable location, NSURLResponse * _Nullable response, NSError * _Nullable error) {
    NSString *localPath = nil;
    if (!error) {NSString * localURL = [NSString stringWithFormat:@"%@/%@", NSTemporaryDirectory(),fileURL.lastPathComponent];
      if ([[NSFileManager defaultManager] moveItemAtPath:location.path toPath:localURL error:nil]) {localPath = localURL;}
    }
    handler(localPath);
  }];
  [task resume];
  
}
```

#### Server Side Settings
Image display needs to configure mutable-content and extras fields under ios.

| Keyword | Type | Option | Parent Item | Meaning | Description |
| --- | --- | --- | --- | --- | --- |
| mutable-content | boolean | Optional | notification.ios | Notification extension | When pushing with "mutable-content":true indicates supports iOS 10 UNNotificationServiceExtension, if not carrying this field is normal Remote Notification, details refer to: [UNNotificationServiceExtension](/jpush/client/iOS/ios_new_fetures/#ios-10-service-extension). |
| extras | JSON Object | Optional | notification.ios | Additional field | Customize key / value information here, this key (my-attachment) value needs to correspond with client value, client project gets url icon corresponding to key value to load. |

```
"notification": {
    "ios": {
        "alert": {
            "title": "title",
            "subtitle": "subtitle"
        },
        "mutable-content": true,
        "extras": {
            // This key (my-attachment) value needs to correspond with client value, client project gets url icon corresponding to key value to load.
            "my-attachment": "https://raw.githubusercontent.com/Tikon/imgRepo/master/ic_launcher.png"
        }
    }
}  
```

#### Console Delivery
![](https://img.jiguang.cn/docs/2023/jpush/practice/assets/16451665414757.jpg)

## Android
### Supported Versions
JiGuang channel starting from JPush Android SDK v3.1.7 support, vendor channel icons starting from JPush SDK 3.9.0 support.
### Channel Support Situation
| <div style="width: 60pt"> Channel </div> | <div style="width: 80pt"> Dynamic Setting Small Icon </div> | Right-side Icon | <div style="width: 60pt"> Large Image </div> |
| --- | --- | --- | --- |
| JiGuang | Support (depends on phone system itself support) | Support (depends on phone system itself support, Meizu phones themselves don't support)| Support (depends on phone system itself support) |
| Xiaomi | Not support | Not support | Not support |
| Huawei | Support (non-HarmonyOS 4.x system) | Support (only Service & Information messages support) | Not support |
| Honor | Not support | Support (marketing messages don't support) | Not support |
| oppo | Not support | Support | Support |
| FCM | Not support | Support | Support |
| Meizu | Not support | Not support | Not support |
| vivo | Not support | Not support | Not support |

> **Description:**
> - Huawei Service & Information message application refer to [Message Classification (Channel ID)](/jpush/client/Android/android_channel_id#huawei-message-classification-usage-guide)
> - Huawei HarmonyOS 4.x system does not support custom notification small icon.
> - OPPO single-point push does not support right-side icon and large image, if OPPO push target is less than 20, JiGuang backend calls OPPO's single-point push interface to deliver messages, details refer to [OPPO Documentation](https://open.oppomobile.com/new/developmentDoc/info?id=11257).
> - OPPO push target greater than 20 and ColorOS version >5.0, when connected to wifi, notification bar first message displays large image, non-first message doesn't display large image.
> - Starting from 2023.08, Xiaomi official no longer supports dynamic setting small icon, right-side icon, large image function when pushing on new devices/systems, also gradually covering historical devices and applications, equals no longer supporting dynamic setting small icon, right-side icon, large image function when pushing.

### Small Icon
#### Client Settings

- If project has `res/drawable-xxxx/jpush_notification_icon` resource, defaults to using jpush_notification_icon as notification small icon.
- If no jpush_notification_icon resource, defaults to using application icon.
- FCM channel set default small icon:

```
<!-- Set custom default icon. This is used when no icon is set for incoming notification messages.
     See README(https://goo.gl/l4GJaQ) for more. -->
<meta-data
    android:name="com.google.firebase.messaging.default_notification_icon"
    android:resource="@drawable/jpush_notification_icon" />
<!-- Set color used with incoming notification messages. This is used when no color is set for the incoming
     notification message. See README(https://goo.gl/6BKBk7) for more. -->
<meta-data
    android:name="com.google.firebase.messaging.default_notification_color"
    android:resource="@color/colorAccent" />
```

#### Server Side Settings
If need to dynamically set notification bar small icon, can configure small_icon_uri field under android, vendor channel can configure corresponding vendor's small_icon_uri field under options.third_party_channel, prioritize using vendor field, if vendor field not filled, use small_icon_uri field under android.
> **Note:** Starting from 2023.08, Xiaomi official no longer supports dynamic setting small icon, right-side icon, large image function when pushing on new devices/systems, also gradually covering historical devices and applications, equals no longer supporting dynamic setting small icon, right-side icon, large image function when pushing.

| Keyword | Type | Option |<div style="width: 50pt"> Parent Item</div> | Meaning | <div style="width: 150pt"> Description </div> |
| --- | --- | --- | --- | --- | --- |
| small_icon_uri | string | Optional | <div style="width: 50pt"> notification.<br/>android </div>  | Notification bar small icon | <li>Icon size no more than 30k (Note: Starting from JPush Android SDK v4.0.0 version, image size limit increased to 300k).<li>Can be network image starting with http or https.<li>Can be media_id value obtained through JiGuang image upload interface, details refer to [Image API](/jpush/server/push/rest_api_v3_image) (recommended).<li>If this field value is media_id, takes effect for other vendor channels, if not media_id, takes effect for messages delivered through Asus channel and JiGuang channel, doesn't affect request going through other vendor channels.<br /> |
| small_icon_uri | string | Optional | options.<br/>third_party_channel. Vendor | Vendor message small icon style | <li>Currently supports Huawei vendor.<li>Prioritize using vendor field, if vendor field not filled, use small_icon_uri field defined in android.<li>Huawei supports JiGuang media_id and Huawei vendor local path.<br /> |

Example as follows:

```
"notification": {
    "android": {
        "alert": "Hi, JPush!",
        "title": "Send to Android",
        // If this field value is JiGuang media_id, other vendor channels will also use this media_id for delivery, if not media_id, takes effect for Asus channel delivery and JiGuang self-owned channel delivery, doesn't affect request going through other vendor channels.
        "small_icon_uri": "jgmedia-2-98dc326f-f2f4-48ab-bb6b-1b87a803d699"
    }
},
"options": {
    "time_to_live": 60,
    "third_party_channel": {
        "huawei": {
            "distribution": "ospush",
            "small_icon_uri": "/raw/icon_hw" // Path specified by backend, client project needs to have this image, placement directory is res/raw/xxx.png               
        }
    }
}
```

### Right-side Icon / Large Image
Deliver specified parameters through server side to implement right-side icon and large image display.
> **Note:** Starting from 2023.08, Xiaomi official no longer supports dynamic setting small icon, right-side icon, large image function when pushing on new devices/systems, also gradually covering historical devices and applications, equals no longer supporting dynamic setting small icon, right-side icon, large image function when pushing.

#### Server Side Settings
| Keyword | Type | Option | Parent Item | Meaning |  <div style="width: 150pt"> Description </div>  |
| --- | --- | --- | --- | --- | --- |
| style | int | Optional | notification.<br />android | Notification bar style type | <li>Default is 0, also 1, 2, 3 available, used to specify which notification bar style to select, other values invalid.<li>Three options are bigText=1, Inbox=2, bigPicture=3.<br /> |
| big_pic_path | string | Optional | notification.<br />android | Large image notification bar style | <li>Available when style = 3, currently supports .jpg and .png format images.<li>Supports network image url, local image path, [JiGuang media_id](/jpush/server/push/rest_api_v3_image).<li>If http/https url, will automatically download; if want to specify local image prepared by developer, fill sdcard relative path.<br /> |
| large_icon | string | Optional | notification.<br />android | Notification bar large icon | <li>Icon size no more than 30k (Note: Starting from JPush Android SDK v4.0.0 version, image size limit increased to 300k).<li>Can be network image starting with http or https.<li>Can be icon path located in drawable resource folder.<li>Can be [media_id value](/jpush/server/push/rest_api_v3_image) obtained through JiGuang image upload interface.<li>If this field value is media_id, takes effect for other vendor channels, if not media_id, takes effect for messages delivered through Asus channel and JiGuang channel, doesn't affect request going through other vendor channels.<br /> |
| style | int | Optional | options.<br />third_party_channel. <br />Vendor | Vendor message large text /inbox/ large image style | <li>To adapt vendor message large text /inbox/ large image style, default is 0 if not filled.<li>Correspondence bigText=1, Inbox=2, bigPicture=3.<br /> |
| big_pic_path | string | Optional | options.<br />third_party_channel. <br />Vendor | Vendor large image notification bar style | <li>Supports oppo vendor.<li>Prioritize using vendor field, if vendor field not filled, use big_pic_path field defined in android.<li>Recommend using [JiGuang media_id](/jpush/server/push/rest_api_v3_image), need to use with respective vendor's style.<br /> |
| large_icon | string | Optional | options.<br />third_party_channel. <br />Vendor | Vendor message large icon style | <li>Supports Huawei, oppo vendors.<li>Prioritize using vendor field, if vendor field not filled, use large_icon field large_icon in android defined in android.<li>Huawei supports JiGuang media_id and network https path.<li>oppo supports JiGuang media_id and oppo vendor large icon id.<br /> |

Example as follows:

```
{
    "notification": {
        "android": {
            "alert": "Hi, JPush!",
            "title": "Send to Android",
            "large_icon": "jgmedia-2-98dc326f-f2f4-48ab-bb6b-1b87a803d699",
            "big_pic_path": "jgmedia-2-98dc326f-f2f4-48ab-bb6b-1b87a803d699",
            "style": 3
        }
    },
    "options": {
        "third_party_channel": {
            // Huawei only supports right-side icon, doesn't support large image
            "huawei": {
                "distribution": "ospush",
                "large_icon": "jgmedia-2-98dc326f-f2f4-48ab-bb6b-1b87a803d699",
                "style": 1
            },
            //oppo single push doesn't support large image and right-side icon, JiGuang internally currently if pushed OPPO target is less than 20 will use oppo single push interface to deliver push, so push target less than 20 large image and right-side icon don't take effect
            "oppo": {
                "distribution": "ospush",
                "large_icon": "jgmedia-2-98dc326f-f2f4-48ab-bb6b-1b87a803d699",
                "big_pic_path": "jgmedia-2-98dc326f-f2f4-48ab-bb6b-1b87a803d699",
                "style": 3
            }
        }
    }
}
```


## HarmonyOS
### Supported Versions
Vendor channel icons starting from JPush SDK 1.0.0 support.
### Channel Support Situation
| <div style="width: 60pt"> Channel </div> | <div style="width: 80pt"> Dynamic Setting Small Icon </div> | Right-side Icon | <div style="width: 60pt"> Large Image </div> |
| --- | --- | --- | --- |
| HarmonyOS | Not support | Support | Not support |


### Right-side Icon
Deliver specified parameters through server side to implement right-side icon display.

#### Server Side Settings
| Keyword | Type | Option | Parent Item | Meaning |  <div style="width: 150pt"> Description </div>  |
| --- | --- | --- | --- | --- | --- |
| large_icon | string | Optional | notification.<br />hmos | Notification bar large icon | <li>Icon size no more than 30k, image length*width<12800 pixels.<li>Must be network image starting with https.<br /> |


Example as follows:

```
{
    "notification": {
        "hmos": {
            "alert":"hmos alert",
            "title":"hmos titile",
            "intent": {
                "url":"scheme://test?key1=val1&key2=val2"
            },
            "badge_add_num":1,
            "extras": {
                "age":18
            },
            "category":"IM",
            "test_message":false,
            "receipt_id":"abc1212",
            "large_icon":"https://www.jiguang.cn/largeIcon.jpg"
        }
    }
}
```




## FAQ
### Small Icon
#### 1. Small icon displays as gray

- Original Google Android 5.0 and above ROMs will process small icons for Apps with target sdk greater than or equal to 21, adding a layer of color, causing icon to turn gray. We can define **icon with no shadow and gradient color, hollowed background** to **replace with same name** `res/drawable-xxxx/jpush_notification_icon` file in project, this method displays small icon can be gray (but icon has shape). Please strictly make image according to requirements, and replace **all icon files** under res folder with your own icon files.
- Due to some systems (OnePlus phones, Google phones android10 system etc.) have restrictions on icons, currently cannot handle.
- Xiaomi phone launcher may have cache, after configuring according to above requirements, need **restart phone** then test.
- Xiaomi phones whether using JiGuang channel or Xiaomi channel, both need to switch to native style to take effect.<br/>
  <img src=assets/16451665653188.jpg width=30% />

#### 2. Client changing icon doesn't take effect
Because system, vendor servers cache icons, Xiaomi and Meizu phones may have this phenomenon, recommend uninstall application, restart phone then reinstall new package and test.
### Right-side Icon / Large Image
#### Did above processing when pushing, right-side icon / large image still cannot display?

1.JiGuang Channel<br />
If using JiGuang channel also doesn't take effect, please confirm if user called [Set Default Notification Bar Style Builder Class](/jpush/client/Android/android_api#set-default-notification-bar-style-builder-class) interface to change JiGuang default style. If called, please delete this interface, uninstall and reinstall App then retry.<br />![](https://img.jiguang.cn/docs/2023/jpush/practice/assets/16451665754279.jpg)


2.APNs Channel<br />
iOS right-side icon and large image are one image for two uses, when App in foreground receives push pop-up, pull down message to view large image, other situations only display as right-side icon.<br />
<img src=assets/16451665969968.jpg width=40% /><img src=assets/16451665893362.jpg width=40% />
<br />

3.FCM Channel<br />
Firebase official website right-side icon and large image are one image for two uses, specify right-side icon and large image push, when message not expanded displays as right-side icon, when message expanded displays as large image, details as shown below.<br />
<img src=assets/16451666055640.jpg width=80% />
