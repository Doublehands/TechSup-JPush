# Push API
Push a notification or message to a single device or a list of devices.  
The content of the push can only be a push object represented in JSON.

<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px;">
<p> This is the latest version of the Push API.</p>
<p> Compared to API v2, the improvements in v3 are:</p>
<ul style="margin-bottom: 0;">
<li> Fully based on https and supports http2, no longer provides http access;</li>
<li> Uses HTTP Basic Authentication for access authorization. This allows the entire API request to be completed using common HTTP tools, such as: curl, browser plugins, etc.;</li>
<li> Push content fully uses JSON format;</li>
<li> Supported features have been improved: supports AND/OR operations on multiple tags; can send notifications or custom messages separately, or push notifications and custom messages simultaneously; Windows Phone currently only has notifications.</li>
</ul>
</div>


## API URL

https://api.jpush.cn/v3/push

## Call Authentication
For details, see the [Authentication Method](/jpush/server/push/server_overview#鉴权方式) description in the REST API Overview.

## Request Example
**Request Header**
```
> POST /v3/push HTTP/1.1
> Authorization: Basic N2Q0MzFlNDJkZmE2YTZkNjkzYWMyZDA0OjVlOTg3YWM2ZDJlMDRkOTVhOWQ4ZjBkMQ==
```
**Request Body**
```
{
    "platform": "all",
    "audience": {
        "tag": [
            "Shenzhen",
            "Beijing"
        ]
    },
    "notification": {
        "alert": "Hello, {{content}}!",
        "android": {
            "alert": "Hi, JPush!",
            "title": "Send to Android",
            "builder_id": 1,
            "large_icon": "http://www.jiguang.cn/largeIcon.jpg",
            "intent": {
                "url": "intent:#Intent;component=com.jiguang.push/com.example.jpushdemo.SettingActivity;end"
            },
            "extras": {
                "newsid": 321
            }
        },
        "ios": {
            "alert": "Hi, JPush!",
            "sound": "default",
            "badge": "+1",
            "thread-id": "default",
            "extras": {
                "newsid": 321
            }
        },
        "hmos" : {
            "alert":"hmos alert",
            "title":"hmos titile",
            "intent": {
                "url":"scheme://test?key1=val1&key2=val2"
            },
            "badge_add_num":1,
            "badge_set_num":1,
            "extras": {
                "age":18
            },
            "category":"IM",
            "test_message":false,
            "receipt_id":"abc1212",
            "large_icon":"https://www.jiguang.cn/largeIcon.jpg",
            "style":0,
            "push_type": 0
        },
        "voip": { // This feature requires JPush iOS SDK v3.3.2 and above
            "key": "value" // Any custom key/value pair, API transparently passes it down
        },
        "quickapp": {
            "alert": "Hi, JPush!",
            "title": "Send to QuickApp",
            "page": "/page1"
        }
    },
    "message": {
        "msg_content": "Hi,JPush",
        "content_type": "text",
        "title": "msg",
        "extras": {
            "key": "value"
        }
    },
    "sms_message": {
        "temp_id": 1250,
        "temp_para": {
            "code": "123456"
        },
        "delay_time": 3600,
        "active_filter": false
    },
    "options": {
        "time_to_live": 60,
        "apns_production": false,
        "apns_collapse_id": "jiguang_test_201706011100"
    },
    "callback": {
        "url": "http://www.bilibili.com",
        "params": {
            "name": "joe",
            "age": 26
        },
        "type": 3
    },
    "cid": "8103a4c628a0b98974ec1949-711261d4-5f17-4d2f-a855-5e5a8909b26e"
}
```


## Push Parameters
Push parameter structure. Note that some parameters cannot be used simultaneously. See table below for details:

| Keyword | Option | Meaning |
| --- | --- | --- |
| platform | Required | Push platform settings |
| audience | Required | Push device targeting |
| %% notification | Optional | <li>Notification content body, which is the content pushed to the client.</li><li>Must have either this or message, can both coexist.</li> |
| %%% alert| Optional | Notification content for each platform, see [alert](#alert). |
| %%% android| Optional | Notification on Android platform, see [android](#android). |
| %%% ios| Optional | APNs notification structure on iOS platform, see [ios](#ios). |
| %%% quickapp| Optional | Notification structure on QuickApp platform, see [quickapp](#quickapp).|
| %%% hmos| Optional | Notification structure on HarmonyOS platform, see [hmos](#hmos).|
| %%% voip| Optional | iOS VOIP feature. This type of push can coexist with iOS Notification, see [voip](#voip). |
| message | Optional | <li>Message content body, which is the content pushed to the client.</li><li>Must have either this or notification, can both coexist.</li> |
| inapp_message | Optional | <li>For notification bar message type, needs to be used together with notification parameter, can be set to enable this feature for users with notification permission turned off.</li><li>Cannot coexist with message.</li>|
| live_activity | Optional | <li>Live Activity content body.</li><li>Cannot coexist with notification or message, etc.</li>|
| sms_message | Optional | SMS channel supplementary delivery content body |
| options | Optional | Push parameters |
| callback | Optional | Callback parameters |
| notification_3rd | Optional | <li>Custom message to vendor notification content body.</li><li>Used together with message.</li> |
| cid | Optional | An identifier defined to prevent duplicate pushes on the server side caused by retries from the API caller. For how to obtain, see [Advanced API](https://docs.jiguang.cn/jpush/server/push/rest_api_v3_push_advanced#%E8%8E%B7%E5%8F%96%E6%8E%A8%E9%80%81%E5%94%AF%E4%B8%80%E6%A0%87%E8%AF%86cid). |



## platform: Push Platform

JPush currently supports Android, iOS, QuickApp, HarmonyOS four platforms for push. Their keywords are: "android", "ios", "quickapp", "hmos" respectively.

<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px;  padding-bottom: 0;margin-bottom: 0;">
<p> If the target platform is iOS platform, when pushing Notification, you need to set the push environment through the apns_production field in options. True means push to production environment, False means push to development environment; if not specified, it defaults to push to production environment; can only push to one environment at a time.</p>
</div>
<br>

Push to all platforms:

    {"platform" : "all"}

Specify specific push platforms:

    {"platform" : ["android", "ios","quickapp","hmos"] }

## audience: Push Target

Push device object, representing which device list a push can be pushed to. To determine the push device object, JPush provides multiple methods, such as: alias, tag, registration ID, segment, broadcast, etc.

### Push Target

Device selection methods other than broadcast are as follows:

<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr bgcolor="#D3D3D3">
            <th > Keyword </th>
            <th > Type </th>
            <th > Meaning </th>
            <th > Description </th>
            <th > Remarks </th>
        </tr>
        <tr >
            <td>all</td>
            <td>String</td>
            <td> Send broadcast</td>
            <td> Push to all devices </td>
            <td>  <li> Based on business optimization needs, JiGuang limited the frequency of "broadcast push" to 10 times per day on March 10, 2020. When the call limit is exceeded, error code 2008 will be returned. The official website console will adjust in sync with the Push API.</li><li>Note: This adjustment only limits broadcast, and does not affect pushes other than broadcast. If broadcast push requires higher frequency, please <a href="https://www.jiguang.cn/accounts/business_contact?fromPage=push"> contact sales </a>, for details please read the <a href="https://community.jiguang.cn/notice/197"> announcement </a>.</li></td>
        </tr>
        <tr >
        <tr >
            <td>tag</td>
            <td>JSON Array</td>
            <td> Tag OR</td>
            <td> Array. Multiple tags have an OR relationship, i.e., union. </td>
            <td>  <li> Use tags for large-scale device attribute and user attribute segmentation. This feature is a VIP user feature.</li><li> Maximum 20 tags per push.</li><li> Valid tag composition: letters (case-sensitive), numbers, underscores, Chinese characters, special characters @!#$&*+=.|￥.</li><li> Limit: The length of each tag is limited to 40 bytes. (Length judgment needs UTF-8 encoding)</li></td>
        </tr>
        <tr >
            <td>tag_and</td>
            <td>JSON Array</td>
            <td> Tag AND</td>
            <td> Array. Multiple tags have an AND relationship, i.e., intersection.</td>
            <td> <li>This feature is a VIP user feature. Note the distinction from tag.</li><li>Maximum 20 tags per push.</li></td>
        </tr>
        <tr >
            <td>tag_not</td>
            <td>JSON Array</td>
            <td> Tag NOT</td>
            <td> Array. For multiple tags, first take the union of multiple tags, then take the complement of the result.</td>
            <td><li> This feature is a VIP user feature.</li><li> Maximum 20 tags per push.</li></td>
        </tr>
        <tr >
            <td>alias</td>
            <td>JSON Array</td>
            <td> Alias </td>
            <td> Array. Multiple aliases have an OR relationship, i.e., union.</td>
            <td> <li>Use alias to identify a user. A device can only be bound to one alias, but multiple devices can be bound to the same alias.</li><li>Maximum 1000 aliases per push.</li><li> Valid alias composition: letters (case-sensitive), numbers, underscores, Chinese characters, special characters @!#$&*+=.|￥.</li><li> Limit: The length of each alias is limited to 40 bytes. (Length judgment needs UTF-8 encoding)</li></td>
        </tr>
        <tr >
            <td>registration_id</td>
            <td>JSON Array</td>
            <td> Registration ID</td>
            <td> Array. Multiple registration IDs have an OR relationship, i.e., union.</td>
            <td> <li>Device identifier. The client can obtain this value after integrating the SDK.</li><li>Maximum 1000 registration IDs per push.</li><li>If the number of registration_id values you push at one time exceeds 1000, you can directly use the <a href="https://docs.jiguang.cn/jpush/server/push/rest_api_v3_push_advanced#%E6%96%87%E4%BB%B6%E6%8E%A8%E9%80%81-api"> File Push </a> feature.</li></td>
        </tr>
        <tr >
            <td>segment</td>
            <td>JSON Array</td>
            <td> User Segment ID </td>
            <td> ID of user segment created on the page. Defined as an array, but currently limited to pushing only one at a time.</td>
            <td> Currently limited to pushing only one at a time.</td>
        </tr>
        <tr>
            <td>abtest</td>
            <td>JSON Array</td>
            <td>A/B Test ID</td>
            <td> ID of A/B test created on the page. Defined as an array, but currently limited to pushing only one at a time.</td>
            <td> Currently limited to pushing only one at a time.</td>
        </tr>
        <tr>
            <td>live_activity_id</td>
            <td>String</td>
            <td>Live Activity identifier</td>
            <td> Corresponds to the value of liveActivityId in iOS SDK, refer to client: registerLiveActivity.</td>
            <td> This method cannot be combined with other audience methods, for example, (live_activity + tag combination) is not allowed.</td>
        </tr>
    </table>

</div>

<br>
<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px;">
<p> At least one of the above types is required. If the value array length is 0, it means the type does not exist.</p>
<p> These types can coexist (except live_activity_id), and the implicit relationship of multiple items is AND, i.e., taking the intersection of several type results.</p>
<p> For example:

"audience" : {"tag" : [ "tag1", "tag2"],
"tag_and" : ["tag3", "tag4"],
"tag_not" : ["tag5", "tag6"]
}

First calculate the result of the "tag" field ***`tag1 or tag2=A`***;

Then calculate the result of the "tag_and" field ***`tag3 and tag4=B`***;

Then calculate the result of the "tag_not" field ***` not (tag5 or tag6)=C`***;

The final result of "audience" is ***`A and B and C`***. </p>

</div>
<br>

### Examples

- Push to all (broadcast):

```
{
   "platform": "all",
   "audience" : "all",
   "notification" : {
        "alert" : "Hi, JPush!",
        "android" : {
            "alert" : "Hi, JPush!"
        },
        "ios" : {
            "extras" : {
                "newsid" : 321
            }
        }
    }
}
```

- Push to multiple tags (satisfied by being in the range of any one tag): in Shenzhen, Guangzhou, or Beijing

```
{
    "audience" : {
        "tag" : [ "Shenzhen", "Guangzhou", "Beijing"]
    }
}
```

- Push to multiple tags (need to be in the range of multiple tags simultaneously): in Shenzhen and "female"

```
{
    "audience" : {
        "tag_and" : [ "Shenzhen", "female"]
    }
}
```

- Push to multiple aliases:

```
{
    "audience" : {
        "alias" : [ "4314", "892", "4531"]
    }
}
```

- Push to multiple registration IDs:

```
{
    "audience" : {
        "registration_id" : [ "4312kjklfds2", "8914afd2", "45fdsa31"]
    }
}
```

- Can simultaneously push to specified multiple types of push targets: in Shenzhen or Guangzhou, and "female" "member"

```
{
    "audience" : {
        "tag" : [ "Shenzhen", "Guangzhou"],
        "tag_and" : ["female", "member"]
    }
}
```


- Push to specified live activity:

```
{
    "audience" : {
        "live_activity_id" : "312kjklds2"
    }
}
```

## notification: Notification

The "notification" object is one of the entity content objects of a push (the other is "message"), and will be pushed to the client as a "notification".  
Its subordinate attributes include 4 types: 3 platform attributes and one "alert" attribute.


### alert

- The content of the notification on each platform may only have this one most basic attribute "alert".  
- The "alert" attribute at this position (directly under the notification object) is a quick definition. If the alert information on each platform is the same, this definition shall prevail. If each platform has a definition, it will override this definition here.
**Example:**
```
{
    "notification": {
        "alert": "Hello, JPush!"
    }
}
```


### android

Notification on Android platform. JPush SDK displays it according to a certain notification bar style.

Supported fields are:

<div class="table-d" align="center" >
    <table>
        <tr  bgcolor="#D3D3D3" >
            <th > Keyword </th>
            <th > Type </th>
            <th > Option </th>
            <th > Meaning </th>
            <th style="width:300px"> Description </th>
        </tr>
        <tr >
            <td>alert</td>
            <td>string</td>
            <td> Required </td>
            <td> Notification content </td>
            <td> <li>Specifying this will override the alert information specified at the upper level.</li><li>Content can be an empty string, indicating not displayed in the notification bar.</li><li>For limits on this field by various push channels, see <a href="/jpush/server/push/rest_api_v3_push#相关参考"> Push Limits </a>.</li></td>
        </tr>     
        <tr >
            <td>title</td>
            <td>string</td>
            <td> Optional </td>
            <td> Notification title </td>
            <td> <li>If specified, the place where the App name was originally displayed in the notification will display the title.</li><li>For limits on this field by various push channels, see <a href="/jpush/server/push/rest_api_v3_push#相关参考"> Push Limits </a>.</li></td>
        </tr>
        <tr >
            <td>builder_id</td>
            <td>int</td>
            <td> Optional </td>
            <td> Notification bar style ID</td>
            <td><li>Android SDK can <a href="/jpush/client/Android/android_api#通知栏样式定制-api"> set notification bar style </a>.</li><li>Specify notification style according to style ID.</li><li>Starting from Android 8.0, it is recommended to use <a href="/jpush/client/Android/android_api#notificationchannel-配置">NotificationChannel configuration </a>.</li></td>
        </tr>
        <tr >
            <td>channel_id</td>
            <td>String</td>
            <td> Optional </td>
            <td>android notification channel_id</td>
            <td> <li>Specify notification bar display effect according to channel ID, not exceeding 1000 bytes.</li><li>Starting from Android 8.0, you can do <a href="/jpush/client/Android/android_api#notificationchannel-配置">NotificationChannel configuration </a>.</li><li>The NIO, Xiaomi, OPPO and Huawei vendor parameters under options.third_party_channel also have a channel_id field. If filled, they take priority; if not filled, this field definition shall prevail.</li><li>Special note: According to <a href="https://dev.vivo.com.cn/documentCenter/doc/930#s-lo7yeb24">"vivo Local Notification"</a> regulations, remote Push delivered through the App's long connection through the JiGuang channel also belongs to the vivo local notification category. Developers must pay attention that the channel_id value specified here needs to be created in the App code layer first and needs to be reviewed by the vivo open platform</li></td>
        </tr>
        <tr >
            <td>category</td>
            <td>string</td>
            <td> Optional </td>
            <td> Notification bar message classification item </td>
            <td> <li>Completely dependent on the rom manufacturer's processing strategy for category.</li><li>Note 1: Starting from 2023.09.15, Huawei controls the push of its local notifications based on <a href="https://developer.huawei.com/consumer/cn/doc/development/HMSCore-Guides/message-classification-0000001149358835#section153801515616">"Huawei Message Classification Standard"</a>, reference: <a href="https://developer.huawei.com/consumer/cn/doc/development/hmscore-common-Guides/push_notice_local-0000001615143510">"Huawei Local Notification Frequency and Classification Control Notice"</a>, this field value corresponds to the Huawei "local notification" category value. When developers initiate a push through JiGuang service and pass this field value, please be sure to pass it according to Huawei's official requirements. JiGuang will automatically adapt the Huawei local notification importance value without additional processing by developers.</li><li>Note 2: Considering the situation where one push contains users of multiple vendors, it is recommended that the field value passed here correspond to the effect of the channel created in your APP development code (category value is consistent). It is best to create a new channelId to avoid previous creations that cannot be modified.</li><li>For official category classification value rules, you can also refer to <a href="https://docs.jiguang.cn/jpush/client/Android/android_channel_id#%E5%8D%8E%E4%B8%BA%E6%B6%88%E6%81%AF%E5%88%86%E7%B1%BB%E8%AF%B4%E6%98%8E">Huawei Message Classification Correspondence Table</a> </li></td>
        </tr>
        <tr >
            <td>priority</td>
            <td>int</td>
            <td> Optional </td>
            <td> Notification bar display priority </td>
            <td> <li> Default is 0, range is -2～2.</li><li>Note 1: Starting from 2023.09.15, Huawei controls the push of its local notifications based on <a href="https://developer.huawei.com/consumer/cn/doc/development/HMSCore-Guides/message-classification-0000001149358835#section153801515616">"Huawei Message Classification Standard"</a>, reference: <a href="https://developer.huawei.com/consumer/cn/doc/development/hmscore-common-Guides/push_notice_local-0000001615143510">"Huawei Local Notification Frequency and Classification Control Notice"</a>. When developers initiate a push through JiGuang service, if this field value is passed, please note that this field should be used together with category; conversely, if category is passed but this value is not passed, JiGuang will automatically help you adapt the priority.</li><li>When priority = -2, it corresponds to Huawei local notification importance level IMPORTANCE_MIN; when priority = 0, it corresponds to Huawei local notification importance level IMPORTANCE_DEFAULT.</li><li>For official message priority value rules, you can also refer to <a href="https://docs.jiguang.cn/jpush/client/Android/android_channel_id#%E5%8D%8E%E4%B8%BA%E6%B6%88%E6%81%AF%E5%88%86%E7%B1%BB%E8%AF%B4%E6%98%8E">Huawei Message Classification Correspondence Table</a></li><li>JiGuang value -2 ～-1 corresponds to FCM value normal, JiGuang value 0~2 corresponds to FCM value high.</li></td>
        </tr>
        <tr >
            <td>style</td>
            <td>int</td>
            <td> Optional </td>
            <td> Notification bar style type </td>
            <td> Used to specify notification bar style type, default is 0.<li>1: bigText</li><li>2: Inbox</li><li>3: bigPicture</li></td>
        </tr>
        <tr >
            <td>alert_type</td>
            <td>int</td>
            <td> Optional </td>
            <td> Notification alert method </td>
            <td> Optional range is -1～7, default is -1.
I.e. 0111 binary, the second digit from the left represents light, the third digit represents vibrate, and the fourth digit represents sound.
0: not effective, 1: effective. For example:
Notification.DEFAULT_ALL = -1, Notification.DEFAULT_SOUND = 1, Notification.DEFAULT_VIBRATE = 2, Notification.DEFAULT_LIGHTS = 4 any "or" combination.  </td>
        </tr>
        <tr >
            <td>big_text</td>
            <td>string</td>
            <td> Optional </td>
            <td> Big text notification bar style </td>
            <td> <li>Available when style = 1, content will be displayed in the notification bar as big text.</li><li>If <a href="/jpush/server/push/rest_api_v3_push#third_party_channel-说明"> vendor big_text</a> is not filled, the big_text field will also be used for display by default.</li><li> Supports api 16 and above rom.</li></td>
        </tr>
        <tr >
            <td>inbox</td>
            <td>JSONObject</td>
            <td> Optional </td>
            <td> Text entry notification bar style </td>
            <td> <li>Available when style = 2, each key's value in json will be displayed as text entries line by line.</li><li> If <a href="/jpush/server/push/rest_api_v3_push#third_party_channel-说明"> vendor inbox</a> is not filled, the inbox field will be used for display by default.</li><li>Supports api 16 and above rom.</li></td>
        </tr>
        <tr >
            <td>big_pic_path</td>
            <td>string</td>
            <td> Optional </td>
            <td> Big picture notification bar style </td>
            <td> For usage details, see <a href="/jpush/practice/set_icon#android。">Set Big Picture Documentation </a>.<li>Available when style = 3, currently supports .jpg and .png format images.</li><li>Supports network image url, local image path, <a href="/jpush/server/push/rest_api_v3_image"> JiGuang media_id</a> (recommended), if it is an http／https url, it will be downloaded automatically; if you want to specify a local image prepared by the developer, fill in the relative path of sdcard.<br /></li> <li> If <a href="/jpush/server/push/rest_api_v3_push#third_party_channel-说明"> vendor big_pic_path</a> is not filled, this field will be used for display by default.</li><li>Supports api 16 and above rom.</li></td>
        </tr>
        <tr class="parent">
            <td>extras</td>
            <td>JSON Object</td>
            <td> Optional </td>
            <td> Extended field </td>
            <td> <li>Customize Key / Value information in JSON format here for business use.</li><li>For some vendors' jump address exceptions, you can handle compatibility through third_url_encode. For details, refer to <a href="/jpush/faq/tech_faq#厂商通道无法跳转？"> Vendor Channel Cannot Jump Problem Analysis</a>.</li><li>When the notification content exceeds the vendor's limit, the vendor channel push will fail. You can configure xx_content_forshort parameter in extras to pass notification content for the corresponding vendor. For details, you can expand the table to view.</li>


</td>
        </tr>
        <tr class="child">
            <td>mipns_content_forshort</td>
            <td>string</td>
            <td> Optional </td>
            <td> Xiaomi notification content </td>
            <td> Due to Xiaomi's official notification content length limit of within 128 characters (both Chinese and English count as one), when the notification content (the value of JiGuang's "alert" field) length exceeds 128, the Xiaomi channel push will fail. At this time, when calling the JiGuang api to push notifications, you can use this field to pass notification content not exceeding 128 characters as the Xiaomi channel notification content.</td>
        </tr>
        <tr class="child">
            <td>oppns_content_forshort</td>
            <td>string</td>
            <td> Optional </td>
            <td> OPPO notification content </td>
            <td> Due to OPPO's official notification content length limit of within 50 characters (both Chinese and English count as one), when the notification content (the value of JiGuang's "alert" field) length exceeds 50, the OPPO channel push will fail. At this time, when calling the JiGuang api to push notifications, you can use this field to pass notification content not exceeding 50 characters as the OPPO channel notification content.</td>
        </tr>
        <tr class="child">
            <td>vpns_content_forshort</td>
            <td>string</td>
            <td> Optional </td>
            <td> vivo notification content </td>
            <td> Due to vivo's official notification content length limit of within 100 characters (both Chinese and English count as one), when the notification content (the value of JiGuang's "alert" field) length exceeds 100, the vivo channel push will fail. At this time, when calling the JiGuang api to push notifications, you can use this field to pass notification content not exceeding 100 characters as the vivo channel notification content.</td>
        </tr>
        <tr class="child">
            <td>mzpns_content_forshort</td>
            <td>string</td>
            <td> Optional </td>
            <td> Meizu notification content </td>
            <td> Due to Meizu's official notification content length limit of within 100 characters (both Chinese and English count as one), when the notification content (the value of JiGuang's "alert" field) length exceeds 100, the Meizu channel push will fail. At this time, when calling the JiGuang api to push notifications, you can use this field to pass notification content not exceeding 100 characters as the Meizu channel notification content.</td>
        </tr>
        <tr >
            <td>large_icon</td>
            <td>string</td>
            <td> Optional </td>
            <td> Notification bar large icon </td>
            <td>For usage details, see <a href="/jpush/practice/set_icon#android。">Set Icon Documentation </a>. <li>Icon size not exceeding 30 k (Note: Starting from JPush Android SDK v4.0.0, image size limit is increased to 300 k).</li><li>Supports network image url, local image path, <a href="/jpush/server/push/rest_api_v3_image"> JiGuang media_id</a> (recommended). If it is an http／https url, it will be downloaded automatically; if you want to specify a local image prepared by the developer, fill in the relative path of sdcard.</li><li>If this field value is media_id, it will take effect for other vendor channels; if not media_id, it will take effect for messages delivered through Asus channel and JiGuang channel, and will not affect requests through other vendor channels.</li><li>If <a href="/jpush/server/push/rest_api_v3_push#third_party_channel-说明"> vendor large_icon</a> is not filled, the large_icon field will be used for display by default.</li></td>
        </tr>
        <tr >
            <td>small_icon_uri</td>
            <td>string</td>
            <td> Optional </td>
            <td> Notification bar small icon </td>
            <td> For usage details, see <a href="/jpush/practice/set_icon#android。">Set Icon Documentation </a>. <li>Icon size not exceeding 30 k (Note: Starting from JPush Android SDK v4.0.0, image size limit is increased to 300 k).</li><li>Supports network images starting with http or https and <a href="/jpush/server/push/rest_api_v3_image">media_id value</a> obtained through JiGuang image upload interface (recommended).</li><li>If this field value is media_id, it will take effect for other vendor channels; if not media_id, it will take effect for messages delivered through Asus channel and JiGuang channel, and will not affect requests through other vendor channels.</li><li>If <a href="/jpush/server/push/rest_api_v3_push#third_party_channel-说明"> vendor small_icon_uri</a> is not filled, the small_icon_uri field will be used for display by default.</li></td>
        </tr>
        <tr >
            <td>icon_bg_color</td>
            <td>string</td>
            <td> Optional </td>
            <td> Set notification small icon background color </td>
            <td> <li>This field only takes effect when messages are delivered through JiGuang channel.</li><li>This field can help resolve the gray-white display of small icons on some devices, but ultimately still depends on the system's own support. It is recommended that developers do adaptation work when designing UI icons.</li><li>Needs to be used with Android JPush SDK v5.5.0 and above.</li></td>
        </tr>
         <tr >
            <td>intent</td>
            <td>JSON Object</td>
            <td> Optional </td>
            <td> Specify jump page </td>
            <td> Use the url in intent to specify the target page to jump to after clicking the notification;<li>When pushing via API, please be sure to fill in the intent field, otherwise clicking the notification may have no jump action. This field supports the following three types:<br/>
1. Jump to target page:<br/>intent:#Intent;action=action path;component= package name /Activity full name;end<br/>(OPPO and FCM channels must pass "action path", other vendors must pass "Activity full name", otherwise corresponding vendor unable to jump problem will occur)<br/>2. Jump to deeplink address:<br/>scheme://test?key1=val1&key2=val2<br/>3. App homepage: intent:#Intent;action=android.intent.action.MAIN;end (fixed as this address)</li></td>
        </tr>
        <tr >
            <td>uri_activity</td>
            <td>string</td>
            <td> Optional </td>
            <td> Specify jump page </td>
            <td><li>This field is not recommended for future use, please replace with the above intent field</li></td>
        </tr>
        <tr >
            <td>uri_action</td>
            <td>string</td>
            <td> Optional </td>
            <td> Specify jump page </td>
            <td><li>This field is not recommended for future use, please replace with the above intent field</li></td>
        </tr>
        <tr>
            <td>badge_add_num</td>
            <td>int</td>
            <td> Optional </td>
            <td> Set badge number accumulation value, accumulate on the basis of original badge </td>
            <td> <li> This attribute currently only takes effect for Huawei EMUI 8.0 and above, Xiaomi MIUI 6 and above, vivo, and Honor devices. </li><li> If this field is not filled, it means the badge number is not changed (for Xiaomi devices, due to system control, whether the push is delivered through JiGuang channel or vendor channel, even if not passed, it still defaults to +1 effect). </li><li> The value range is: 1-99. If a number within the value range is set, the badge_add_num data configured in the next notification bar message will be added to the original badge number. It is recommended to set the value to 1.<br/> Example: badge_add_num value is 1, original badge number is 2. After sending this badge message, the application badge number displays as 3.</li><li> For Huawei / Honor channel, if badge_set_num and badge_add_num exist at the same time, badge_set_num shall prevail; if both "badge_add_num" and "badge_set_num" are set to empty, the application badge number defaults to plus 1.</li></td>
        </tr>
        <tr>
            <td>badge_set_num</td>
            <td>int</td>
            <td> Optional </td>
            <td> Set badge number fixed value </td>
            <td> <li> This attribute currently only takes effect for Huawei EMUI 8.0 and above and Honor devices when delivered through vendor channel. If badge_set_num and badge_add_num exist at the same time, badge_set_num shall prevail; if both "badge_add_num" and "badge_set_num" are set to empty, the application badge number defaults to plus 1. </li> <li> The value range is: 0-99. If a number within the value range is set, the badge_set_num number configured in the corresponding next notification bar message is the badge value. Example: badge_set_num value is 1. No matter what the application's previous badge number was, after sending this badge message, the application badge number will display as 1.</li></td>
        </tr>
        <tr>
            <td>badge_class</td>
            <td>string</td>
            <td> Optional </td>
            <td style="word-break: break-all;"> Desktop icon corresponding application entry Activity class,
such as "com.test.badge.MainActivity"</td>
            <td>
<li> Only takes effect when pushing through Huawei and Honor channels. If this value is filled with a non-main Activity class, it is subject to vendor restriction logic.</li><li> To implement badge accumulation function, it needs to be used with badge_add_num. The two need to coexist, missing either one will not work.</li><li> To implement badge fixed value function, it needs to be used with badge_set_num. The two need to coexist, missing either one will not work.</li></td>
        </tr>
        <tr >
            <td>sound</td>
            <td>string</td>
            <td> Optional </td>
            <td> Ringtone </td>
            <td> <li>Fill in the ringtone file name in the /res/raw/ path of the Android project, without the file name suffix.</li><li>Note: For Android 8.0 and above, when channel_id is passed, this attribute does not take effect.</li></td>
        </tr>
        <tr >
            <td>show_begin_time</td>
            <td>string</td>
            <td> Optional </td>
            <td> Scheduled display start time (yyyy-MM-dd HH:mm:ss)</td>
            <td> <li>If this attribute is not filled, SDK displays immediately by default; if this attribute is filled, it will start displaying at the filled time point.</li><li>JPush Android SDK v3.5.0 and above supports this.</li><li>Scheduled display function currently adapted channels are: JiGuang, OPPO, vivo, Meizu.</li></td>
        </tr>
        <tr >
            <td>show_end_time</td>
            <td>string</td>
            <td> Optional </td>
            <td> Scheduled display end time (yyyy-MM-dd HH:mm:ss)</td>
            <td> <li>If this attribute is not filled, SDK will always display; if this attribute is filled, it will cancel display at the filled time point.</li><li>JPush Android SDK v3.5.0 and above supports this.</li><li>Scheduled display function currently adapted channels are: JiGuang, OPPO, vivo, Meizu.</li></td>
        </tr>
        <tr >
            <td>display_foreground</td>
            <td>string</td>
            <td> Optional </td>
            <td>Whether notification is displayed when APP is in foreground </td>
            <td> <li>When the value is "1", APP will pop up/display notification bar message in foreground.</li><li>When the value is "0", APP will not pop up/display notification bar message in foreground.</li><li> Note: By default, APP will pop up/display notification bar message in foreground. JPush Android SDK v3.5.8 and above supports this.</li><li>Foreground display function currently adapted channels are: JiGuang, Huawei, Xiaomi, vivo.</li></td>
        </tr>
        <tr >
            <td>custom_buttons</td>
            <td>JSON Array</td>
            <td> Optional </td>
            <td>Remote custom notification buttons</td>
            <td> Adapted for JiGuang channel and Huawei vendor channel. For complete code structure, refer to the code example below. Structure field description:
                <li>name: Button name, required, string type, needs to be a non-empty string. Length not more than 20 characters.</li>
                <li>action_type: Button action type, required, int type. 1 for intent jump, 2 for deeplink jump, 3 for enter app homepage, 4 for clear notification.</li>
                <li>action: Custom action, optional, string type. Required when action_type is 1, 2, and needs to be in corresponding jump format. Length not more than 300 characters.</li>
                <li>data: Optional, used for transparent transmission field to app after button click, string type, length not more than 100 characters.</li>
                <li>Note: This feature is supported starting from JPush Android SDK v5.9.0.</li>
            </td>
        </tr>
    </table>
</div>

<br>


```
{
    "notification" : {
        "android" : {
             "alert" : "hello, JPush!",
             "title" : "JPush test",
             "builder_id" : 3,
             "style":1,  // 1,2,3
             "alert_type":1, // -1 ~ 7
             "big_text":"big text content",
             "inbox":{},
             "big_pic_path":"picture url",
             "priority":0, // -2~2
             "category":"category str",
             "large_icon": "http://www.jiguang.cn/largeIcon.jpg",
             "intent": {
                "url": "intent:#Intent;component=com.jiguang.push/com.example.jpushdemo.SettingActivity;end"
             },
             "extras" : {
                  "news_id" : 134,
                  "my_key" : "a value"
             },
             "custom_buttons": [
                {
                    "name": "button1",
                    "action_type": 1,
                    "action": "intent:#Intent;action=com.example.ACTION_ONE;end",
                    "data": "this is button1"
                },
                {
                    "name": "button2",
                    "action_type": 2,
                    "action": "scheme://test?key1=val1&key2=val2",
                    "data": "this is button2"
                },
                {
                    "name": "button3",
                    "action_type": 3

                }
             ]
        }
    }
}
```

### ios

APNs notification structure on iOS platform.  
This notification content will be forwarded by JPush to the Apple APNs server and presented on iOS devices in the form of system notifications.  
This notification content complies with APNs specifications. Supported fields are as follows:

<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr  bgcolor="#D3D3D3" >
            <th > Keyword </th>
            <th > Type </th>
            <th width="6%"> Option </th>
            <th width="20%"> Meaning </th>
            <th > Description </th>
        </tr>
        <tr >
            <td>alert</td>
            <td>string or JSON Object</td>
            <td> Required </td>
            <td width="20%"> Notification content </td>
            <td> <li>The content specified here will override the alert information specified at the upper level.</li><li>If the content is empty, it will not be displayed in the notification bar.</li><li>Supports string format and also supports the officially defined <a href="https://developer.apple.com/library/content/documentation/NetworkingInternet/Conceptual/RemoteNotificationsPG/PayloadKeyReference.html"> alert payload</a> structure, which includes officially supported keys such as title and subtitle.</li></td>
        </tr>
        <tr >
            <td>sound</td>
            <td>string or JSON Object</td>
            <td> Optional </td>
            <td width="20%"> Notification alert sound or critical alert </td>
            <td> <li>Normal notification: string type. If this field is missing, the message will have no sound alert; if this field is present, the specified sound will be played if found, otherwise the default sound will be played. If this field is an empty string, iOS 7 uses the default sound, iOS 8 and above have no sound. Note: JPush official SDK will fill in the sound field by default, and provides another method to turn off sound. For details, check the source code of each SDK.            </li><li>Critical alert: JSON Object, supports the officially defined <a href="https://developer.apple.com/documentation/usernotifications/setting_up_a_remote_notification_server/generating_a_remote_notification#2990112"> payload</a> structure, which includes officially supported keys such as critical, name and volume.</li><li>Custom ringtone description: The format must be one of Linear PCM, MA4 (IMA/ADPCM), alaw, μLaw. Put the audio file in the project bundle directory, and the duration should be within 30s, otherwise it will be the system default ringtone. For details, see <a href="/jpush/practice/custom_ringtone#apns-通道通知实现"> Custom Ringtone</a>.</li></td>
        </tr>
        <tr >
            <td>badge</td>
            <td>string</td>
            <td> Optional </td>
            <td width="20%"> App badge </td>
            <td> <li>Can be set to N, +N, -N, where N value range is [0,99]. If the uploaded badge value is 10, it means the badge will be set to N, 10+N, 10-N (when the value is less than 0, the badge will be cleared by default).<li>If it is 0 or an empty string, it means clear the badge.</li><li>If not filled, it means do not change the badge number.</li><li>JPush official server SDK will fill the badge value as "+1" by default. For details, refer to: <a href="https://community.jiguang.cn/article/464967">badge +1</a>.</li></td>
        </tr>
        <tr >
            <td>content-available</td>
            <td>boolean</td>
            <td> Optional </td>
            <td width="20%"> Push wake-up </td>
            <td> When pushing with "content-available":true, it indicates Background Remote Notification. If this field is not included, it is a normal Remote Notification. For details, refer to: <a href="../../client/iOS/ios_new_fetures#ios-7-background-remote-notification">Background Remote Notification</a>.</td>
        </tr>
        <tr >
            <td>mutable-content</td>
            <td>boolean</td>
            <td> Optional </td>
            <td width="20%"> Notification extension </td>
            <td> iOS 10's new Notification Service Extension feature is used to report the delivery status of each APNs message. To use this feature, the client needs to implement the <a href="/jpush/client/iOS/ios_guide_new#通知展示统计">Service Extension interface</a>, and use the mutable-content field on the server side to complete the setting.<li>true: Indicates support for iOS 10's <a href="../../client/iOS/ios_new_fetures#ios-10-service-extension">UNNotificationServiceExtension</a> feature.</li><li>If this field is not included, it is a normal Remote Notification and cannot count arrival data.</li></td>
        </tr>
        <tr >
            <td>category</td>
            <td>string</td>
            <td> Optional </td>
            <td width="20%"> iOS category</td>
            <td>Supported since iOS 8, sets the "category" field value in the APNs payload. </td>
        </tr>
        <tr >
            <td>extras</td>
            <td>JSON Object</td>
            <td> Optional </td>
            <td width="20%"> Additional field </td>
            <td> Custom Key / value information here for business use. For details, refer to <a href="/jpush/practice/set_icon#右侧图标--大图片">How to set right icon/large image</a> and <a href="/jpush/practice/intent_ios">iOS notification click jump</a>.</td>
        </tr>
        <tr >
            <td>thread-id</td>
            <td>string</td>
            <td> Optional </td>
            <td width="20%"> Notification grouping </td>
            <td>iOS remote notifications use this property to group notifications. Notifications with the same thread-id are grouped together.</td>
        </tr>
        <tr >
            <td>interruption-level</td>
            <td>string</td>
            <td> Optional </td>
            <td width="20%"> Interruption level for notification priority and delivery time </td>
            <td>iOS 15 notification level. Value can only be one of active, critical, passive, time-sensitive. For details, refer to: <a href="https://developer.apple.com/documentation/usernotifications/unnotificationinterruptionlevel">UNNotificationInterruptionLevel</a>.</td>
        </tr>
    </table>
</div>

<br>
<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px;">
<p>iOS notifications need to be forwarded by JPush to the APNs server. APNs HTTP/2 push protocol supports transmitting 4096 bytes.</p>
<p>Because JPush needs to repackage and consider some security redundancy, the total length of "iOS":{ } and the content within the braces is required not to exceed: 3584 bytes. JPush uses utf-8 encoding, so a Chinese character occupies 3 bytes.</p>
</div>
<br>

**Server sends message string**

```
{
    "notification" : {
        "ios" : {
            "alert" : "hello, JPush!",
            "sound" : "sound.caf",
            "badge" : 1,
            "extras" : {
                "news_id" : 134,
                "my_key" : "a value"
            }
        }
    }
}
```

**Client receives apns**

```
{
    "_j_msgid" = 813843507;
    aps =     {
        alert = "hello,JPush!";
        badge = 1;
        sound = "sound.caf";
    };
    "my_key" = "a value";
    "news_id" = 134;
}
```



### hmos

Notification on HarmonyOS platform. JPush SDK displays it according to a certain notification bar style.

Supported fields are:

<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr  bgcolor="#D3D3D3" >
            <th > Keyword </th>
            <th > Type </th>
            <th > Option </th>
            <th > Meaning </th>
            <th style="width:300px"> Description </th>
        </tr>
        <tr >
            <td>alert</td>
            <td>string</td>
            <td> Required </td>
            <td> Notification content </td>
            <td> <li>Specifying this will override the alert information specified at the upper level.</li><li>Content cannot be an empty string, otherwise the push vendor will return failure.</li></td>
        </tr>     
        <tr >
            <td>title</td>
            <td>string</td>
            <td> Optional </td>
            <td> Notification title </td>
            <td> <li>If specified, the place where the App name was originally displayed in the notification will display the title. Otherwise, use the default title configured in WebPortal.</li></td>
        </tr>
        <tr >
            <td>category</td>
            <td>string</td>
            <td> Required </td>
            <td> Notification bar message classification item </td>
            <td> <li>Since this field is required by the vendor, and the effect is completely dependent on the rom manufacturer's processing strategy for category, developers must fill it in. JiGuang does not actually perform required field validation for this field internally. Please treat it as required by developers.</li><li>This field value corresponds to the official "cloud category" value. When developers initiate a push through JiGuang service and pass this field value, please be sure to pass it according to official requirements. For official category classification value rules, you can also refer to <a href="https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/push-apply-right-V5" target="_blank">HarmonyOS Message Classification Standard</a> </li></td>
        </tr>
        <tr >
            <td>large_icon</td>
            <td>string</td>
            <td> Optional </td>
            <td> Notification bar large icon </td>
            <td> <li>Requires passing a network address using HTTPS protocol. Example value: https://example.com/image.png.</li><li>Icon size not exceeding 30 k, image length*width<12800 pixels.</li></td>
        </tr>
        <tr >
            <td>intent</td>
            <td>JSON Object</td>
            <td> Required </td>
            <td> Specify jump page </td>
            <td> Supports three types: jump to app homepage, deeplink address, and Action jump:<br/>1. Jump to app homepage: fixed action.system.home <br/>2. Jump to deeplink address: scheme://test?key1=val1&key2=val2 <br/>3. Jump to action address: com.test.action<br/>Note: Since this field is required by the vendor, developers must fill it in. JiGuang does not actually perform required field validation for this field internally. Please treat it as required by developers.</td>
        </tr>
        <tr >
            <td>badge_add_num</td>
            <td>int</td>
            <td> Optional </td>
            <td> Set badge number accumulation value </td>
            <td> <li> If this field is not filled, it means the badge number is not changed </li><li> The value range is: 1-99. If a number within the value range is set, the badge_add_num data configured in the next notification bar message will be added to the original badge number. It is recommended to set the value to 1.<br/> Example: badge_add_num value is 1, original badge number is 2. After sending this badge message, the application badge number displays as 3.</li></td>
        </tr>
        <tr >
            <td>badge_set_num</td>
            <td>int</td>
            <td> Optional </td>
            <td> Set badge number to fixed value </td>
            <td> <li> If this field is not filled, it means the badge number is not changed </li><li> The value range is: 0-99. If a number within the value range is set, the badge_set_num number configured in the corresponding next notification bar message is the badge value. Example: badge_set_num value is 1. No matter what the application's previous badge number was, after sending this badge message, the application badge number will display as 1.</li></td>
        </tr>
        <tr >
            <td>test_message</td>
            <td>boolean</td>
            <td> Optional </td>
            <td> Test message identifier </td>
            <td> Test message identifier: <li> false: Normal message (default value)</li> <li> true: Test message</li> </td>
        </tr>
        <tr >
            <td>receipt_id</td>
            <td>string</td>
            <td> Optional </td>
            <td> Huawei receipt ID </td>
            <td> Enter a unique receipt ID to specify the receipt address and configuration for this downlink message. This receipt ID can be viewed in <a href="https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_3rd_param#鸿蒙通道回执配置指南" target="_blank">HarmonyOS Receipt Parameter Configuration</a>. </td>
        </tr>
        <tr>
            <td>extras</td>
            <td>JSON Object</td>
            <td> Optional </td>
            <td> Extended field </td>
            <td> <li>Customize Key / Value information in JSON format here for business use.</li></td>
        </tr>
        <tr>
            <td>style</td>
            <td>int</td>
            <td> Optional </td>
            <td> Notification bar style type </td>
            <td> <li>Default is 0, 0: normal style 2: multiline text style.</li></td>
        </tr>
        <tr>
            <td>inbox</td>
            <td>JSON Object</td>
            <td> Optional </td>
            <td> Multiline text style </td>
            <td> <li>Corresponds to style value type 2.</li></td>
        </tr>
        <tr>
            <td>push_type</td>
            <td>int</td>
            <td> Optional </td>
            <td> Push type </td>
            <td> <li>Default value 0, currently only supports: 0-notification message, 1-card refresh, 2-notification extension message, 7-live window message, 10-VoIP call message, other values will report error.</li><li>For detailed value description, refer to the official <a href="https://developer.huawei.com/consumer/cn/doc/harmonyos-references/push-scenariozed-api-intro">Scene Message Introduction</a></li><li>Additional note: Official push-type=6 background message corresponds to <a href="https://docs.jiguang.cn/jpush/server/push/rest_api_v3_push#message%EF%BC%9A%E8%87%AA%E5%AE%9A%E4%B9%89%E6%B6%88%E6%81%AF" target="_blank">JiGuang custom message</a>, which does not belong to the notification message category, so there are restrictions on the value passed here and 6 is not supported.</li></td>
        </tr>
        <tr>
            <td>extra_data</td>
            <td>string</td>
            <td> Optional </td>
            <td> Push type </td>
            <td> <li>Corresponds to Huawei extraData field. Takes effect when push_type=2 or push_type=10. In this case, it is required. When push_type=0, this field is ignored.</li></td>
        </tr>
        <tr >
            <td>display_foreground</td>
            <td>string</td>
            <td> Optional </td>
            <td>Whether notification is displayed when APP is in foreground </td>
            <td> <li>When the value is "1", APP will pop up/display notification bar message in foreground.</li><li>When the value is "0", APP will not pop up/display notification bar message in foreground.</li></td>
        </tr>
        <tr >
            <td>sound</td>
            <td>string</td>
            <td> Optional </td>
            <td>Custom notification ringtone </td>
            <td> <li>This field takes effect for both JiGuang channel push (JPush HarmonyOS SDK ≥ v1.3.0) and HarmonyOS vendor channel notifications</li><li>The ringtone file set here must be placed in the application's /resources/rawfile path. For details, see the official <a href="https://developer.huawei.com/consumer/cn/doc/harmonyos-references/push-scenariozed-api-request-param#section17371529101117">sound field description</a>.</li><li>Involves developers needing to <a href="https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/push-apply-right#section623416398277" target="_blank">apply for custom ringtone rights from HarmonyOS official</a></li></td>
        </tr>
        <tr >
            <td>sound_duration</td>
            <td>int</td>
            <td> Optional </td>
            <td>Custom notification ringtone duration, needs to be used with sound field </td>
            <td> <li>This field only takes effect for push delivered through HarmonyOS vendor channel</li><li>Only when the request carries the sound field at the same time, the soundDuration field will take effect. Only supports numbers, unit is seconds, value range [1, 60]. For details, see the official <a href="https://developer.huawei.com/consumer/cn/doc/harmonyos-references/push-scenariozed-api-request-param#section17371529101117" target="_blank">soundDuration field description</a></li><li>Involves developers needing to <a href="https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/push-apply-right#section623416398277">apply for custom ringtone rights from HarmonyOS official</a></li></td>
        </tr>
        <tr >
            <td>hm_payload</td>
            <td>JSON Object</td>
            <td> Optional </td>
            <td>HarmonyOS card refresh message, live window message content body </td>
            <td> <li>Only takes effect for push_type=1 (card refresh), push_type=7 (live window message). When push_type=1 or push_type=7, this field is required, and other required fields mentioned above can be ignored.</li><li>The JiGuang hm_payload field value will be directly passed through to the HarmonyOS payload field. JiGuang does not verify the completeness and correctness of the message body. Please refer to the official documentation for parameter passing. For details, see: <a href="https://developer.huawei.com/consumer/cn/doc/harmonyos-references/push-scenariozed-api-request-example" target="_blank">HarmonyOS Scene Message Request Example</a></li><li>When you push card refresh or live window messages, pushes only support delivery through HarmonyOS channel. Push delivery strategy only supports ospush (default value of delivery strategy is ospush, if you customize other delivery strategies, the request will report an error)</li></td>
        </tr>
    </table>
</div>

<br>


```
// Specify HarmonyOS platform push:
{
    "platform" : ["hmos"] 
}

// Notification parameters
{
    "notification" : {
        "hmos" : {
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

// Card refresh message example
{
    "notification" : {
        "hmos" : {
            "push_type":1,
            "hm_payload": {
                "formData": { 
                    "123": 96, 
                    "class": "123" 
                }, 
                "version": 922337203, 
                "images": [ 
                { 
                    "keyName": "hello", 
                    "url": "https://xxx.png", 
                    "require": 1 
                } 
                ], 
                "formId": 0, 
                "moduleName": "testName", 
                "formName": "testFormName", 
                "abilityName": "testAbilityName"      
            }
        }
    }
}

// Live window message example (flight scene, event is FLIGHT)
{
    "notification" : {
        "hmos" : {
            "push_type":7,
            "hm_payload": {
                "activityId": 1,
                "operation": 0,
                "event": "FLIGHT",
                "status": "DEPART", // Planned departure
                "activityData": {
                    "notificationData": {
                        "keywords": {
                            "flightNo": "MU1471"
                        },
                        "type": 5,
                        "contentTitle": "Flight {{status}}", // Flight planned departure
                        "contentText": [
                        {
                            "text": "Flight number: "
                        },
                        {
                            "text": "{{flightNo}}", // MU1471
                            "foregroundColor": "#FF317AF7"
                        }
                        ],
                        "clickAction": {
                            "actionType": 0
                        },
                        "firstTextBlock": {
                            "firstLine": "12:00",
                            "secondLine": "Shanghai Hongqiao"
                        },
                        "lastTextBlock": {
                            "firstLine": "14:20",
                            "secondLine": "Chengdu Tianfu"
                        },
                        "displayHorizontalLine": true,
                        "spaceIcon": "space.png", // Value is the file name under "/resources/rawfile" path
                        "extend": {
                            "type": 3,
                            "pic": "flight.png", // Value is the file name under "/resources/rawfile" path
                            "clickAction": {
                                "actionType": 1,
                                "action": "xxxxxxx"
                            }
                        }
                    },
                    "capsuleData": {
                        "type": 1,
                        "status": 1,
                        "icon": "icon.svg", // Value is the file name under "/resources/rawfile" path
                        "bgColor": "#FF317AF7",
                        "remind": "EXPAND",
                        "title": "Departing soon",
                        "content": "Please go to the airport as soon as possible"
                    }
                } 
            }
        }
    }
}
```




### quickapp

Notification structure on QuickApp platform.
This notification content complies with QuickApp platform specifications. Supported fields are as follows:

```
Starting from 2025.10.30, this feature is upgraded to a VIP user feature.
```

<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr  bgcolor="#D3D3D3" >
            <th > Keyword </th>
            <th > Type </th>
            <th width="6%"> Option </th>
            <th width="18%"> Meaning </th>
            <th > Description </th>
        </tr>
        <tr >
            <td>title</td>
            <td>string</td>
            <td> Required </td>
            <td width="18%"> Notification title </td>
            <td> <li>Required field, the title of QuickApp push notification.</li></td>
        </tr>
        <tr >
            <td>alert</td>
            <td>string</td>
            <td> Required </td>
            <td width="18%"> Notification content </td>
            <td> <li>If specified here, it will override the alert information specified at the upper level.</li></td>
        </tr>
        <tr >
            <td>page</td>
            <td>string</td>
            <td> Required </td>
            <td width="18%"> Jump page </td>
            <td> QuickApp notification jump address.</a></td>
        </tr>
        <tr >
            <td>extras</td>
            <td>JSON Object</td>
            <td> Optional </td>
            <td width="18%"> Additional field </td>
            <td> Custom Key / value information here for business use.</td>
        </tr>
    </table>
</div>

**Server sends message string**

```
{
    "notification" : {
        "quickapp": {
            "alert": "Hi, JPush!",
            "title": "Send to QuickApp",
            "page": "/page1",
            "extras" : {
                "news_id" : 134,
                "my_key" : "a value"
            }
        }
    }
}
```

### voip

iOS VOIP feature.  
This type of push supports coexistence with iOS Notification. Request parameter structure reference:

```
    {
        "notification": {
            "ios" : {
                "alert" : "hello, JPush!",
                "sound" : "sound.caf"
            },
            "voip": {
                "key": "value" // Any custom key/value pair, will be transparently passed to APP
            }
        }
    }
```

## message: Custom Message

Custom message, also known as: in-app message, transparent message.  
- This part of the content will not be displayed in the notification bar. After JPush SDK receives the message content, it transparently passes it to the App, which needs to handle it itself.  
- iOS obtains this part of the content through the in-app message channel (non-APNS) push, which requires the App to be in the foreground.
- HarmonyOS platform starting from 2024.08.13 supports custom messages (corresponding to HarmonyOS official push-type=6 "background message"), requiring integration of JiGuang SDK version ≥ JPush HarmonyOS SDK v1.1.0.

Message contains the following fields:

<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr  bgcolor="#D3D3D3" >
            <th width="10%"> Keyword </th>
            <th width="8%"> Type </th>
            <th width="6%"> Option </th>
            <th> Meaning </th>
        </tr>
        <tr >
            <td>msg_content</td>
            <td>string</td>
            <td> Required </td>
            <td> <li>Message content itself.</li></td>
        </tr>
        <tr >
            <td>title</td>
            <td>string</td>
            <td> Optional </td>
            <td> <li>Message title.  </li></td>
        </tr>
        <tr >
            <td>content_type</td>
            <td>string</td>
            <td> Optional </td>
            <td> Message content type. Developers can define specific types according to their own business needs. </td>
        </tr>
        <tr >
            <td>extras</td>
            <td>JSON Object</td>
            <td> Optional </td>
            <td>Optional parameters in JSON format </td>
        </tr>
    </table>
</div>

<br>

```
Android 1.6.2 and below versions receiving notification and message coexistence (i.e., this API call pushes both notification and message at the same time) offline push can only receive the notification part, the message part is not transparently passed to the App.

Android 1.6.3 and above SDK versions have made corresponding adjustments and can normally receive offline records of pushing notifications and messages at the same time.

iOS 1.7.3 and above versions can correctly parse v3 messages, but cannot parse in-app messages delivered simultaneously with v2 push notifications.
```

## inapp_message: In-app Enhanced Reminder

inapp_message feature takes effect requires Android push SDK≥V3.9.0, iOS push SDK≥V3.4.0. If lower than this version, execute according to the original process.

inapp_message is for notification bar message type, needs to be used together with notification parameter. For users with notification permission turned off, this feature can be enabled. After this feature is enabled, when users run the APP in the foreground, notification bar message content will be displayed through in-app messages.

```
Starting from 2025.10.30, this feature is upgraded to a VIP user feature.
```

- inapp_message: For notification bar messages, Boolean type;
  - Value true means enable in-app enhanced reminder function;
  - Value false means disable in-app enhanced reminder function.

Example as follows:

```
{
    "cid": "8103a4c628a0b98974ec1949-711261d4-5f17-4d2f-a855-5e5a8909335e",
    "platform": "all",
    "audience": {
        "tag": [
            "Shenzhen",
            "Beijing"
        ]
    },
    "notification": {
        "android": {
            "alert": "Hi, JPush!",
            "title": "Send to Android"
        },
        "ios": {
            "alert": "Hi, JPush!",
            "sound": "default",
            "badge": "+1",
            "thread-id": "default",
            "extras": {"newsid": 321}
        }
    },
	"inapp_message": {"inapp_message": true}
}
```


## live_activity: Live Activity Message
**Special Note**:
- Live Activity messages require using iOS P8 certificate, corresponding to [JiGuang WebPortal integration settings where iOS authentication method needs to select "Token Authentication Configuration"](https://docs.jiguang.cn/jpush/console/push_setting/integration_set#ios) method.
- Remotely creating Live Activity requires using [iOS Push SDK v5.5.0](https://docs.jiguang.cn/jpush/jpush_changelog/updates_iOS) and above.

Live Activity message content body has the following field information:


<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr  bgcolor="#D3D3D3" >
            <th width="10%"> Keyword </th>
            <th width="8%"> Type </th>
            <th width="6%"> Option </th>
            <th> Description </th>
        </tr>
        <tr >
            <td>ios</td>
            <td>JSON Object</td>
            <td> Required </td>
            <td> For detailed fields, refer to the table below <a href="#iOS_JSON_Object">iOS JSON Object</a> section.</td>
        </tr>
    </table>
</div>


<h3 id="iOS_JSON_Object">iOS JSON Object</h3>

<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr  bgcolor="#D3D3D3" >
            <th width="10%"> Keyword </th>
            <th width="8%"> Type </th>
            <th width="6%"> Option </th>
            <th> Description </th>
        </tr>
        <tr >
            <td>event</td>
            <td>string</td>
            <td> Required </td>
            <td> Start: "start", Update: "update", End: "end".</td>
        </tr>
        <tr >
            <td>content-state</td>
            <td>JSON Object</td>
            <td> Required </td>
            <td> Needs to match the client SDK value (corresponding to Apple's official <a href="https://developer.apple.com/documentation/activitykit/updating-and-ending-your-live-activity-with-activitykit-push-notifications" target="_blank">content-state field</a>).</td>
        </tr>
        <tr >
            <td>attributes-type</td>
            <td>string</td>
            <td> Required </td>
            <td> Required for creating Live Activity event (no need to pass for updating or ending Live Activity). Field rule: composed of numbers, letters, underscores, but cannot start with a number; corresponds to Apple's official <a href="https://developer.apple.com/documentation/activitykit/updating-and-ending-your-live-activity-with-activitykit-push-notifications" target="_blank">attributes-type field</a></td>
        </tr>
        <tr >
            <td>attributes</td>
            <td>JSON Object</td>
            <td> Required </td>
            <td> Required for creating Live Activity event (no need to pass for updating or ending Live Activity); corresponds to Apple's official <a href="https://developer.apple.com/documentation/activitykit/updating-and-ending-your-live-activity-with-activitykit-push-notifications" target="_blank">attributes field</a></td>
        </tr>
        <tr >
            <td>relevance-score</td>
            <td>int</td>
            <td> Optional </td>
            <td> Corresponds to Apple's official <a href="https://developer.apple.com/documentation/activitykit/updating-and-ending-your-live-activity-with-activitykit-push-notifications" target="_blank">relevance-score field</a></td>
        </tr>
        <tr >
            <td>stale-date</td>
            <td>int</td>
            <td> Optional </td>
            <td> Corresponds to Apple's official <a href="https://developer.apple.com/documentation/activitykit/updating-and-ending-your-live-activity-with-activitykit-push-notifications" target="_blank">stale-date field</a></td>
        </tr>
        <tr >
            <td>alert</td>
            <td>JSON Object</td>
            <td> Optional </td>
            <td> <li>Refer to the table below <a href="#iOS_alert_JSON_Object">iOS alert JSON Object</a> description.</li><li>Note: This field is required when creating Live Activity, otherwise it affects Live Activity display effect; can be omitted when updating and ending Live Activity; JiGuang service does not perform required field validation for this field, please handle it according to actual situation.</li></td>
        </tr>

        <tr >
            <td>dismissal-date</td>
            <td>int</td>
            <td> Optional </td>
            <td> Live Activity end display time. Note: Only takes effect for event="end" event. </td>
        </tr>
    </table>
</div>



<h4 id="iOS_alert_JSON_Object">iOS alert JSON Object</h3>

<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr  bgcolor="#D3D3D3" >
            <th width="10%"> Keyword </th>
            <th width="8%"> Type </th>
            <th width="6%"> Option </th>
            <th> Description </th>
        </tr>
        <tr >
            <td>title</td>
            <td>string</td>
            <td> Optional </td>
            <td> Message title displayed on Apple Watch.</td>
        </tr>
        <tr >
            <td>body</td>
            <td>string</td>
            <td> Optional </td>
            <td> Message content displayed on Apple Watch.</td>
        </tr>
        <tr >
            <td>sound</td>
            <td>string</td>
            <td> Optional </td>
            <td> Alert sound. </td>
        </tr>
    </table>
</div>


:::
- iOS Live Activity messages need to be forwarded by JPush to Apple servers. Apple requires that the dynamic update data size for Live Activity message (ActivityKit) remote push should not exceed 4096 bytes.
- Because JPush needs to repackage and consider some security redundancy, the total length of "live_activity" parameter body "iOS":{ } and the content within the braces is required not to exceed: 3584 bytes. JPush uses utf-8 encoding, so a Chinese character occupies 3 bytes.
:::

### Live Activity Push Example

```
// Remotely update Live Activity
{
    "cid": "8103a4c628a0b98974ec1949-711261d4-5f17-4d2f-a855-5e5a8909b26e",
    "platform": ["ios"],
    "audience": {
        "live_activity_id": "abcdef"   // To update or end Live Activity, audience must and can only specify live_activity_id
    },
    "live_activity": {
        "ios": {
            "event": "update",
            "content-state":{
                "key":"value"
            },
            "alert":{
                "title":"David is on an adventure!",
                "body":"David found a sword!",
                "sound":"chime.aiff"
            },
            "dismissal-date": 1168364460
        }  
    },
    "options": {
        "apns_production": false
    }
}

// Remotely create Live Activity
{
    "cid": "7094b4c628a0b98974ec1949-711261d4-5f17-2f6d-a855-9b26e5e5a890",
    "platform": ["ios"],
    "audience": {
        "tag": [ "Shenzhen", "Guangzhou"]       // Create Live Activity, audience supports: broadcast, tag, alias, registration_id
    },
    "live_activity": {
        "ios": {
            "event": "start",
            "content-state":{
                "currentHealthLevel": 100,
                "eventDescription": "Adventure has begun!"
            },
            "attributes-type": "AdventureAttributes",
            "attributes":{
                "currentHealthLevel": 100,
                "eventDescription": "Adventure has begun!"
            },
            "alert":{
                "title":"David is on an adventure!",
                "body":"David found a sword!",
                "sound":"chime.aiff"
            }
        }  
    },
    "options": {
        "apns_production": false
    }
}
```


## sms_message: SMS
<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px;">
<p> Friendly reminder:</p>
<p>1. Using SMS service will incur additional carrier fees. For details, please consult sales at: 400-888-2376</p>
<p>2. SMS consists of signature and body content. According to carrier regulations, signature and body content need to be reviewed. Reference <a href="https://docs.jiguang.cn/jsms/guideline/jsms_terminology/"> Terminology </a>.</p>
<p>3. For signature settings, reference <a href="https://docs.jiguang.cn/jsms/guideline/JSMS_consoleguide/#_9">Console Operation Guide - Signature Settings </a> and <a href="https://docs.jiguang.cn/jsms/server/rest_api_jsms_sign/"> SMS Signature API</a>.</p>
<p>4. Starting from March 2018, developers using SMS supplement must submit body content templates, which can be used after review approval. Therefore, when pushing, you need to fill in temp_id (if the template has parameters, you need to fill in temp_para). Reference <a href="https://docs.jiguang.cn/jsms/guideline/JSMS_consoleguide/#_12">Console Operation Guide - Template Settings </a> and <a href="https://docs.jiguang.cn/jsms/server/rest_api_jsms_templates/"> SMS Template API</a>.</p>
</div>
<br>

Developers need to first match the user's mobile phone number with the device's registrationID. Binding methods: <a href="/jpush/server/push/rest_api_v3_device#设置设备的别名与标签"> Server-Device-Update Device </a>, <a href="/jpush/client/Android/android_api#设置手机号码-api">Android API-Set Mobile Number </a>, <a href="/jpush/client/iOS/ios_api#设置手机号码">iOS API-Set Mobile Number </a>, <a href="/jpush/client/HarmonyOS/hmos_api#设置手机号（setmobilenumber）">HarmonyOS API-Set Mobile Number </a>.

### SMS Supplement
Within the time specified by the developer, determine if the push is successful. If it does not meet the success criteria, send an SMS supplement.
- JiGuang channel uses actual delivery as push success.
- JiGuang backend can set the standard for vendor channel success judgment, supporting selection of api call success, all supplement, no supplement, delivery receipt. You can [contact sales](https://www.jiguang.cn/accounts/business_contact?fromPage=push) to change conditions. If not selected, defaults to successful submission to vendor server.
  - api call success: Based on JiGuang calling vendor push api success. If call succeeds, no supplement is sent.
  - all supplement: All vendor channel devices receive SMS supplement.
  - no supplement: No SMS supplement for vendor channel devices at all.
  - delivery receipt: Based on vendor delivery receipt (if the channel has delivery receipt), if there is delivery receipt, no supplement is sent.
- Set delay_time to a non-zero value. For details, see [SMS Parameter Description](#SMS-Parameter-Description).

### SMS Concurrent
JiGuang Push supports simultaneous delivery of push and SMS. When pushing via API, set delay_time to 0. For details, see [SMS Parameter Description](#SMS-Parameter-Description).

### SMS Parameter Description
Use sms_message to set SMS push content and SMS sending delay time. Matching the original JSON business protocol, messages have the following field information:

<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr  bgcolor="#D3D3D3" >
            <th width="10%"> Keyword </th>
            <th width="8%"> Type </th>
            <th width="6%"> Option </th>
            <th> Description </th>
        </tr>
        <tr >
            <td>delay_time</td>
            <td>int</td>
            <td> Required </td>
            <td> SMS sending delay time. If push is not successful within the set time, SMS will be sent.<li>Set to 0 means send SMS immediately, i.e., notification and SMS concurrent.</li><li>Set to non-0 means if push is not successful within the set time, SMS supplement will be sent.</li><li>Unit is seconds, cannot exceed 24 hours.</li><li>This parameter is only valid for android, iOS and HarmonyOS platforms.</li></td>
        </tr>
        <tr >
            <td>signid</td>
            <td>int</td>
            <td> Optional </td>
            <td> Signature ID. If this field is empty, the application default signature is used.</td>
        </tr>
        <tr >
            <td>temp_id</td>
            <td>long</td>
            <td> Required </td>
            <td> SMS supplement content template ID. Not filling in this field means not using SMS supplement function.</td>
        </tr>
       <tr >
            <td>temp_para</td>
            <td>JSON</td>
            <td> Optional </td>
            <td> Parameters in SMS template. </td>
        </tr>
        <tr >
            <td>active_filter</td>
            <td>boolean</td>
            <td> Optional </td>
            <td>active_filter field is used to control whether to perform active filtering on users receiving supplementary SMS.<li>Default is true, doing active filtering.</li><li>If false, no active filtering is done. </li></td>
        </tr>
    </table>
</div>


## options: Optional Parameters

Push options.

Currently includes the following options:

<div class="table-d" align="center" >
    <table border="1" width = "100%" style="table-layout: fixed;">
        <tr  bgcolor="#D3D3D3" >
            <th width="20%"> Keyword </th>
            <th > Type </th>
            <th width="6%"> Option </th>
            <th > Meaning </th>
            <th width="45%"> Description </th>
        </tr>
        <tr >
            <td>sendno</td>
            <td>int</td>
            <td> Optional </td>
            <td> Push sequence number </td>
            <td> <li>Purely used as API call identifier, returned as-is when API returns, to facilitate API caller matching requests with returns.</li><li>Value 0 means this messageid has no sendno, so field value range is non-0 int.</li></td>
        </tr>
        <tr >
            <td>time_to_live</td>
            <td>int</td>
            <td> Optional </td>
            <td> Offline message retention duration (seconds)</td>
            <td> <li>When pushing to a user who is currently offline, how long to retain offline messages for them to push again when they come online.</li><li>Default 86400 (1 day), regular users maximum 3 days, VIP users maximum 10 days. Setting to 0 means no offline message retention, only users currently online can receive.</li><li>This field will automatically adapt according to system push capability support for iOS, HarmonyOS, Android vendor channels.</li></td>
        </tr>
        <tr >
            <td>override_msg_id</td>
            <td>long</td>
            <td> Optional </td>
            <td> Message ID to override</td>
            <td> If the current push needs to override a previous push, fill in the msg_id of the previous push here to produce an override effect, i.e.:<li>The message received offline for this msg_id is the overridden content. Even if the Android user has received the msg_id, if the notification bar has not been cleared, the new message content will override the previous notification.</li><li>The time limit for the override function to work is: 1 day. If the msg_id does not exist within the specified time limit for override, error 1003 will be returned, indicating this is not a valid message override operation, and the current message will not be pushed.</li><li>This field is valid for Android, only supports JiGuang channel, Xiaomi channel, OPPO channel, vivo channel, FCM channel, Honor channel, Huawei channel (EMUI10 and above devices) and HarmonyOS channel.</li></td>
        </tr>
        <tr >
            <td>apns_production</td>
            <td>boolean</td>
            <td> Optional </td>
            <td>Whether APNs is production environment </td>
            <td>This field is only valid for iOS Notification. If not specified, defaults to pushing to production environment. Note: JPush server SDK defaults to pushing to "development environment".<li>true: Indicates push to production environment.<li>false: Indicates push to development environment.</td>
        </tr>
        <tr >
            <td>apns_collapse_id</td>
            <td>string</td>
            <td> Optional </td>
            <td> Identifier for updating iOS notifications </td>
            <td> <li>If a new APNs notification matches a notification in the current notification center with the same apns-collapse-id field, it will update it with the new notification content and place it at the top of the notification center.</li><li>collapse id length cannot exceed 64 bytes.</li></td>
        </tr>
        <tr >
            <td>big_push_duration</td>
            <td>int</td>
            <td> Optional </td>
            <td> Fixed-rate push duration (minutes)</td>
            <td> <li>Also known as slow push, reduces the originally fastest possible push speed, uniformly pushing to target users of this push over the given n minutes; maximum value is 1400.</li><li>Maximum 20 fixed-rate pushes can exist simultaneously.</li><li>If not set, it is not a fixed-rate push.</li></td>
        </tr>
        <tr >
            <td>third_party_channel</td>
            <td>JSON Object</td>
            <td> Optional </td>
            <td> Push request delivery channel </td>
            <td> Only valid for users with vendor configuration. For details, refer to <a href="#third_party_channel-说明"> third_party_channel Description </a>. </td>
        </tr>
            <tr >
            <td>classification</td>
            <td>int</td>
            <td> Optional </td>
            <td> Message type classification </td>
            <td> JiGuang does not judge or calibrate the specified message type and will adapt Android vendor channels with the message type specified by developers themselves. Default is 0 if not filled.<li>0: Represents operational message.</li><li>1: Represents system message.</li><li>This field has highest priority and will override the value set by options.third_party_channel.vivo.classification, will override the value set by options.third_party_channel.honor.importance, etc.</li></td>
        </tr>
            <tr >
            <td>target_event</td>
            <td>JSON Array</td>
            <td> Optional </td>
            <td> Target conversion event </td>
            <td> Target conversion event supports passing "custom events" and "JiGuang preset events". Currently supports Android and iOS platforms (requires JPush SDK ≥ 5.0.0 and JCore ≥ 4.2.0), supports both notification messages and in-app messages.<li>Custom events: Requires integration of JiGuang Analytics SDK. Business events created by developers themselves in JiGuang Analytics product (such as: add to cart, browse products, etc.). For details, refer to <a href="https://docs.jiguang.cn/public_service/dataCenter/metadata/metaEvent" target="_blank"> How to Create Custom Events </a> and <a href="https://docs.jiguang.cn/public_service/client/Android/sdk_api#%E4%B8%8A%E6%8A%A5%E8%87%AA%E5%AE%9A%E4%B9%89%E4%BA%8B%E4%BB%B6" target="_blank"> How SDK Reports Custom Events </a> <li>JiGuang preset events: JPush SDK supports by default, no need for developers to create, no need to integrate JiGuang Analytics SDK, system preset; supported preset events are 2: jg_app_show (app switches to foreground), jg_app_hide (app switches to background).</li><li>Code example: {"options": {"target_event": ["jg_app_show"]}} </li></li>Starting from 2025.10.30, this feature is upgraded to a VIP user feature.</li>
            </td>
        </tr>
        <tr >
            <td>test_message</td>
            <td>boolean</td>
            <td> Optional </td>
            <td> Whether test message identifier </td>
            <td> Priority is higher than the test_message field in hmos notification body (also adapts to HarmonyOS custom messages, if pushing HarmonyOS custom messages, please pass this field)<li>Please note the distinction from test_model function field. test_message is only used to adapt to vendor test message function, not to indicate pushing in test mode.</li> </td>
        </tr>
        <tr >
            <td>receipt_id</td>
            <td>string</td>
            <td> Optional </td>
            <td> Receipt ID </td>
            <td> Priority is higher than the receipt_id field in hmos notification body (also adapts to HarmonyOS custom messages, if pushing HarmonyOS custom messages, please pass this field) </td>
        </tr>
        <tr >
            <td>active_push</td>
            <td>boolean</td>
            <td> Optional </td>
            <td> Whether to use screen-on push </td>
            <td> true-use screen-on push, false-do not use screen-on push, default value false.<li>Suitable for marketing messages with low real-time requirements. Not recommended for messages with high real-time requirements.</li><li>This feature is a value-added paid service and requires additional permission application.</li><li>When using screen-on push, it is recommended to also set need_backup=true.</li><li>This feature only supports pure notification messages, does not support custom messages or notification+custom message push, otherwise request will return code 1035.</li><li>This feature does not support fixed-rate push, otherwise request will return code 1035.</li><li>Screen-on push supports time range of 7:00 - 22:00 daily</li><li>Screen-on push delivery strategy for Android vendor users is fixed as online via JiGuang, offline via vendor.</li>
        </tr>
        <tr >
            <td>need_backup</td>
            <td>boolean</td>
            <td> Optional </td>
            <td> Use screen-on push backup strategy </td>
            <td> true-use screen-on backup strategy, false-do not use screen-on backup strategy, default value false.<br/><li>If this field is specified as true, active_push field value must be true.</li><li>Whether to use backup strategy mainly determines the processing logic after offline messages expire.</li><li>When using backup strategy for delivery: If it is a vendor user (offline messages are delivered through vendor channel within 0-5 minutes after expiry), if it is a non-vendor user (after offline messages expire, if user is online, deliver directly; if user is offline, discard).<br/>For example, push this message at 8 AM, set offline time to 2 hours. During 8:00 - 10:00, if device screen turns on, message delivery will be triggered. For remaining users who have not been sent, after reaching 10:00, remaining messages will be delivered through vendor channel within 0-5 minutes.</li> <li>When not using backup strategy for delivery: Offline messages that have not been delivered after expiry are directly discarded, regardless of whether they are vendor users.</li></td>
        </tr>
        <tr >
            <td>business_operation_code</td>
            <td>string</td>
            <td> Optional </td>
            <td> Push plan identifier </td>
            <td> Need to create plan identifier value first. For creation steps, refer to <a href="https://docs.jiguang.cn/jpush/console/config_manage/push_plan" target="_blank">Push Plan Documentation</a>. </td>
        </tr>
        <tr >
            <td>test_model</td>
            <td>boolean</td>
            <td> Optional </td>
            <td> Whether test mode push </td>
            <td> <li>false: Production mode push message (default value), true: Test mode push message</li><li>Test mode push message only pushes to test devices;</li><li>Function logic can refer to documentation <a href="https://docs.jiguang.cn/jpush/console/push_manage/testmode" target="_blank">Test Mode</a>. </li></td>
        </tr>
        <tr >
            <td>notification_3rd_ver</td>
            <td>string</td>
            <td> Optional </td>
            <td> Custom message to vendor notification function version </td>
            <td> <li>Values: "v1", "v2"</li><li>v1: Only supports Android platform; v2: Supports Android, iOS, HarmonyOS three platforms, recommend using v2 version</li><li>Function fields and usage logic can refer to documentation <a href="https://docs.jiguang.cn/jpush/server/push/rest_api_v3_push#notification_3rd%EF%BC%9A%E8%87%AA%E5%AE%9A%E4%B9%89%E6%B6%88%E6%81%AF%E8%BD%AC%E5%8E%82%E5%95%86%E9%80%9A%E7%9F%A5" target="_blank">notification_3rd: Custom Message to Vendor Notification</a>. </li></td>
        </tr>
        <tr >
            <td>auto_truncation</td>
            <td>bool</td>
            <td> Optional </td>
            <td> Whether to automatically truncate vendor channel messages that exceed length </td>
            <td> 
                <li>Default is true. If message body content passed is found to exceed length when sent to vendor channel, it will be automatically truncated; if truncation is not desired, can pass false to disable.</li>
                <li>If *pns_content_forshort field is passed under notification message body, it will be used first as message body content, and auto_truncation can also take effect.</li>
            </td>
        </tr>
    </table>
</div>

### classification Description
- options.classification: Message type classification, 0-represents operational message, 1-represents system message, default value 0.
> 1. JiGuang platform defaults to judging message type based on this field value and performs vendor quota deduction processing and vendor message classification adaptation logic.
> 2. This field has highest priority. JiGuang does not judge or calibrate the specified message type and will adapt Android vendor channel message classification function with the value of this field specified by developers themselves. Please ensure options.classification value is accurate. For example: will override the value set by options.third_party_channel.vivo.classification, will override the value set by options.third_party_channel.honor.importance, etc.
> 3. Vendor adaptation usage can refer to: [Vendor Message Classification Usage Guide Reference](https://docs.jiguang.cn/jpush/client/Android/android_channel_id#%E8%8D%A3%E8%80%80%E6%B6%88%E6%81%AF%E5%88%86%E7%B1%BB%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97)

### Screen-on Push Description
- options.active_push: Whether to use screen-on push, true-use screen-on push, false-do not use screen-on push, default value false.
> 1. Suitable for marketing messages with low real-time requirements. Not recommended for messages with high real-time requirements.
> 2. When using screen-on push, it is recommended to also set need_backup=true.
> 3. This feature only supports pure notification messages, does not support custom messages or notification+custom message push, otherwise request will return code 1035.
> 4. This feature does not support fixed-rate push, otherwise request will return code 1035.
> 5. Screen-on push supports time range of 7:00 - 22:00 daily
> 6. Screen-on push delivery strategy for Android vendor users is fixed as online via JiGuang, offline via vendor.
> 7. This feature is a value-added paid service and requires additional permission application. Can [contact sales for consultation](https://www.jiguang.cn/accounts/business_contact?fromPage=push).

- options.need_backup: Whether to use screen-on push backup strategy, true-use screen-on backup strategy, false-do not use screen-on backup strategy, default value false.
> 1. If this field is specified as true, active_push field value must be true.
> 2. Whether to use backup strategy mainly determines the processing logic after offline messages expire.
> 3. When using backup strategy for delivery: If it is a vendor user (offline messages are delivered through vendor channel within 0-5 minutes after expiry), if it is a non-vendor user (after offline messages expire, if user is online, deliver directly; if user is offline, discard).<br/>For example, push this message at 8 AM, set offline time to 2 hours. During 8:00 - 10:00, if device screen turns on, message delivery will be triggered. For remaining users who have not been sent, after reaching 10:00, remaining messages will be delivered through vendor channel within 0-5 minutes.
> 4. When not using backup strategy for delivery: Offline messages that have not been delivered after expiry are directly discarded, regardless of whether they are vendor users.

### Test Mode Description
- options.test_model: Whether test mode push, false: Production mode push message (default value), true: Test mode push message
> 1. Test mode push message only pushes to test devices; Function logic can refer to documentation: [Test Mode](https://docs.jiguang.cn/jpush/console/push_manage/testmode).
> 2. Please note the distinction from options.test_message field:
    > options.test_message is only used to adapt to vendor test message function, not to indicate pushing in test mode;
    > options.test_model indicates that when delivering messages on JiGuang platform, it is already controlled whether messages are only delivered to test devices.
> 3. This feature is a value-added paid service and requires additional permission application. Can [contact sales for consultation](https://www.jiguang.cn/accounts/business_contact?fromPage=push).

### third_party_channel Description

- options.third_party_channel: key only supports xiaomi, huawei, honor, meizu, oppo, vivo, fcm, nio, asus, hmos type users. key can be one or multiple of the above 10 types existing simultaneously. For keys not passed, the corresponding vendor delivery follows default delivery logic.
> Special note: If hmos type key is specified, the only strategy field allowed to be passed is distribution. The "distribution" field value range is as described below; and the distribution field takes effect for both HarmonyOS platform notification messages (notification) and custom messages (message); when message delivery strategy is not specified, the default strategy is first_ospush.

- Default delivery logic
  - Free users: distribution default value is secondary_push, distribution_fcm default value is secondary_fcm_push.
  - VIP users: distribution default value is first_ospush, distribution_fcm default value is fcm.

- The 3 strategy parameters corresponding to vendor type KEY are as follows:

<div class="table-d" align="center" >
    <table border="1" width = "100%" style="table-layout: fixed;">
        <tr  bgcolor="#D3D3D3" >
            <th width="23%"> Keyword </th>
            <th > Type </th>
            <th width="6%"> Option </th>
            <th > Meaning </th>
            <th width="45%"> Description </th>
        </tr>
        <tr >
            <td>distribution</td>
            <td>string</td>
            <td> Optional </td>
            <td> Notification bar message delivery logic </td>
            <td> Value cannot be empty string. <br/>
	<li>first_ospush (VIP): Devices successfully registered with vendor channel go through vendor channel, devices only registered with JiGuang channel go through JiGuang channel.</li>
    <li>ospush (VIP): Indicates push is forced to be delivered through vendor channel.
    Special attention is needed: as long as the specified vendor's corresponding quota is insufficient, the push request will fail and return error code 1012.</br> Example: Assuming a push to a specific Xiaomi user's RegistrationID, and "ospush" is specified for Xiaomi, OPPO and other vendor channels in the request, and OPPO vendor channel quota has been used up, the push will still return error 1012, indicating insufficient vendor quota.</li>
    <li>jpush: Indicates push is forced to be delivered through JiGuang channel.</li>
   <li>secondary_push: Indicates push prioritizes JiGuang, if JiGuang is not online then goes to vendor, vendor as auxiliary (this method is recommended).</li><li>Special attention: This field takes effect for both HarmonyOS platform notification messages (notification) and custom messages (message); when message delivery strategy is not specified, the default strategy is first_ospush.</li></td>
        </tr>
        <tr >
            <td>distribution_fcm</td>
            <td>string</td>
            <td> Optional </td>
            <td> Notification bar message fcm+ domestic vendor combination type delivery logic </td>
            <td> Value cannot be empty string. <br/>
    <li>jpush: Indicates push is forced to be delivered through JiGuang channel.</li>
    <li>fcm (VIP): Indicates push is forced to be delivered through fcm channel.</li>
    <li>pns (VIP): Indicates push is forced to be delivered through Xiaomi / Huawei / Honor / Meizu /oppo/vivo channels.</li>
    <li>secondary_fcm_push: Indicates for fcm+ domestic vendor combination type users, push prioritizes JiGuang, if JiGuang is not online then goes to fcm channel, fcm as auxiliary.</li>
     <li>secondary_pns_push: Indicates for fcm+ domestic vendor combination type users, push prioritizes JiGuang, if JiGuang is not online then goes to vendor channel, vendor as auxiliary.</li></td>
        </tr>
        <tr >
            <td>distribution_customize</td>
            <td>string</td>
            <td> Optional </td>
            <td> Custom message domestic Android vendor type delivery logic </td>
            <td> Defines delivery logic for custom messages to domestic Android vendor type users. This feature only supports huawei, honor channels, requires Android push SDK≥V3.9.0.<br/>⚠️Note: Xiaomi Push stopped providing transparent message delivery service starting from 0:00 on September 12, 2022. You will not be able to send transparent messages through Xiaomi channel. Please adjust delivery strategy. See <a href="https://dev.mi.com/console/doc/detail?pId=2766"> Xiaomi Official Announcement </a>.<br/> 
     <li>jpush: Indicates push is forced to be delivered through JiGuang channel.</li>
    <li>first_ospush (VIP): Devices successfully registered with vendor channel go through vendor channel, devices only registered with JiGuang channel go through JiGuang channel.</li>
     <li>secondary_push: Indicates push prioritizes JiGuang, if JiGuang is not online then goes to vendor, vendor as auxiliary.</li></td>
        </tr>
    </table>

</div>

Different vendor type KEYs can have the following attribute parameters:

<div class="table-d" align="center" >
    <table border="1" width = "100%" style="table-layout: fixed;">
        <tr  bgcolor="#D3D3D3" >
            <th width="20%"> Keyword </th>
            <th > Type </th>
            <th width="6%"> Option </th>
            <th > Meaning </th>
            <th width="45%"> Description </th>
        </tr>
        <tr >
            <td>channel_id</td>
            <td>string</td>
            <td> Optional </td>
            <td> Notification bar message classification </td>
            <td> <li>To adapt to Xiaomi, Huawei, oppo, NIO mobile phone vendor notification bar message classification, applied by developers to mobile phone vendors themselves. For specific application rules, refer to: <a href="/jpush/client/Android/android_channel_id" target="_blank"> Vendor Message Classification Usage Guide </a>  .</li><li>Note that Huawei applications with data processing location in China do not support this field. For details, see <a href="https://developer.huawei.com/consumer/cn/doc/development/HMSCore-Guides/android-custom-chan-0000001050040122" target="_blank"> Huawei Custom Notification Channel </a>. </li><li>There is also a channel_id field under android. If this field is filled, it takes priority; if not filled, the definition of <a href="#android"> android.channel_id </a> shall prevail.</li><li>Special attention: Due to OPPO vendor implementing <a href="https://open.oppomobile.com/new/developmentDoc/info?id=13189" target="_blank">OPPO Message Classification New Rules</a> on 2024.11.20, it is recommended that you fill in this field and the category and notify_level fields below at the same time.</li></td>
        </tr>
        <tr >
            <td>skip_quota</td>
            <td>boolean</td>
            <td> Optional </td>
            <td> Quota judgment and deduction </td>
            <td> Whether to skip quota judgment and deduction. Currently only valid for Xiaomi and oppo, default is false.<li>true: Indicates skip judgment and skip deduction of JiGuang side quota.</li><li>false: Indicates do not skip judgment and skip deduction of JiGuang side quota.</li> </td>
        </tr>
        <tr >
            <td>classification</td>
            <td>int</td>
            <td> Optional </td>
            <td> Notification bar message classification </td>
            <td> vivo mobile phone vendor notification bar message classification, default is 0 if not filled.<li>This field has lower priority and will be overridden by the value set by options.classification. Please be sure to set the options.classification value.</li><li>0: Represents operational message.</li><li>1: Represents system message.<br/>Currently vivo is strict about system message classification. For specific rules, refer to: <a href="https://dev.vivo.com.cn/documentCenter/doc/359" target="_blank">vivo</a>.<br/><br/>About classification and skip_quota field description:</li><li>Not passing classification field, but passing skip_quota, whether application deducts quota is based on skip_quota passed by customer, developers need to manage quota themselves.</li><li> Passing classification, skip_quota value will be ignored. JiGuang will automatically judge whether to deduct quota based on <a href="https://docs.jiguang.cn/jpush/client/Android/android_channel_id" target="_blank"> vendor "System Message", "Operational Message" classification</a> rules, helping developers manage quota.</li><li> NIO vendor determines the category field sent to vendor based on this field. Filling 0 indicates mobile_marketing (operational message), filling 1 indicates mobile_service (system message).</li> </td>
        </tr>
        <tr >
            <td>push_mode</td>
            <td>int</td>
            <td> Optional </td>
            <td> Notification bar message type </td>
            <td> Corresponds to vivo's pushMode field, default is 0 if not filled. For details, refer to: <a href="https://dev.vivo.com.cn/documentCenter/doc/362#w2-98542835" target="_blank">vivo pushMode</a>.<li>0: Indicates production push.</li><li>1: Indicates test push.</li></td>
        </tr>
        <tr >
            <td>importance</td>
            <td>string</td>
            <td> Optional </td>
            <td> Huawei, Honor notification bar message intelligent classification </td>
            <td> To adapt to Huawei, Honor mobile phone vendor notification bar message intelligent classification. Corresponds to Huawei/Honor "cloud notification" importance field. If not filled, it will not be delivered. Reference: <a href="https://developer.huawei.com/consumer/cn/doc/development/HMSCore-Guides/message-classification-0000001149358835" target="_blank"> Huawei Notification Message Intelligent Classification</a>, <a href="https://developer.hihonor.com/cn/kitdoc?category=%E5%9F%BA%E7%A1%80%E6%9C%8D%E5%8A%A1&kitId=11002&navigation=guides&docId=notification-class.md&token=" target="_blank"> Honor Notification Message Classification Standard</a>.<li>LOW: General message.</li><li>NORMAL: Important message.</li><li>HIGH: Very important message (only Huawei supports).</li><li>Note 1: Starting from 2023.09.15, Huawei controls both cloud notifications and local notifications based on "Huawei Message Classification Standard". When developers initiate push through JiGuang service, please note that this field value must comply with Huawei official "cloud notification importance" value requirements and correspond to <a href="https://developer.huawei.com/consumer/cn/doc/development/HMSCore-Guides/message-classification-0000001149358835#section153801515616" target="_blank">"Huawei cloud notification category" value</a> requirements.</li></td>
        </tr>
		   <tr >
            <td>category</td>
            <td>string</td>
            <td> Optional </td>
            <td> Huawei, vivo, OPPO vendor message scene identifier </td>
            <td> To adapt to Huawei, vivo, OPPO mobile phone vendor messages. Used to identify "cloud notification" message type, determine message alert method, accelerate sending of specific types of messages.<li>For corresponding values and descriptions, refer to: <a href="https://developer.huawei.com/consumer/cn/doc/development/HMSCore-References/https-send-api-0000001050986197#ZH-CN_TOPIC_0000001134031085__p5203378238" target="_blank">Huawei category value description </a>, <a href="https://dev.vivo.com.cn/documentCenter/doc/359#w2-67805227" target="_blank">vivo Classification Standard</a>.</li><li><a href="https://open.oppomobile.com/new/developmentDoc/info?id=13189" target="_blank">oppo category value description</a></li><li>Note 1: Huawei needs to complete <a href="/jpush/client/Android/android_channel_id#华为消息分类使用指南" target="_blank">self-classification rights application </a>.</li><li>Note 2: Starting from 2023.09.15, Huawei controls both cloud notifications and local notifications based on "Huawei Message Classification Standard". When developers initiate push through JiGuang service, please note that this field value must comply with Huawei official <a href="https://developer.huawei.com/consumer/cn/doc/development/HMSCore-Guides/message-classification-0000001149358835#section153801515616" target="_blank">"Huawei cloud notification category" value</a> requirements.</li> <li>Note 3: vivo specific rules refer to <a href="https://dev.vivo.com.cn/documentCenter/doc/359#w1-36109489" target="_blank">vivo official description</a>.</li><li>Note 4: OPPO implemented message classification new rules on 2024.11.20. For specific rules, refer to <a href="https://open.oppomobile.com/new/developmentDoc/info?id=13189" target="_blank">OPPO official description</a>.</li></td>
        </tr>
        <tr>
            <td>notify_level</td>
            <td>int</td>
            <td> Optional </td>
            <td> OPPO notification bar message alert level </td>
            <td> <li>Note 1: Official value definition: 1-notification bar, 2-notification bar+lock screen, 16-notification bar+lock screen+banner+vibration+ringtone; Please pass according to official website definition, JiGuang only does transparent transmission processing.</li><li>Note 2: According to official description, notify_level field only takes effect for "Service & Communication" messages</li><li>Note 3: When using notify_level parameter, category parameter must be passed</li></td>
        </tr>
        <tr >
            <td>sound</td>
            <td>string</td>
            <td> Optional </td>
            <td> Huawei custom ringtone </td>
            <td> <li>Ringtone file must be placed in the application's /res/raw path. For example, "/res/raw/shake.mp3", corresponding sound value parameter is "/raw/shake", no suffix needed. Supported formats include MP3, WAV, MPEG, etc.</li><li>Only valid when first pushing <a href="https://developer.huawei.com/consumer/cn/doc/HMSCore-Guides/message-classification-0000001149358835#section5101818813" target="_blank"> Service & Communication message </a> to the application. Needs to be used together with default_sound. For details, refer to <a href="/jpush/practice/custom_ringtone#华为通道通知实现" target="_blank"> How to Implement Custom Ringtone </a>.</li></td>
        </tr>
        <tr >
            <td>default_sound</td>
            <td>boolean</td>
            <td> Optional </td>
            <td> Huawei default ringtone control switch </td>
            <td> According to Huawei official description, when first pushing <a href="https://developer.huawei.com/consumer/cn/doc/HMSCore-Guides/message-classification-0000001149358835#section5101818813" target="_blank"> Service & Communication message </a> to the application, carry sound field and set default_sound value to false. Note: Since ringtone is a property of notification channel, ringtone is only valid when first creating channel (setting sound), cannot be modified afterwards.<li>true: Use system default ringtone.</li><li>false: Use sound custom ringtone.</li></td>
        </tr>
        <tr >
            <td>urgency</td>
            <td>string</td>
            <td> Optional </td>
            <td> Huawei vendor custom message priority </td>
            <td> To adapt to Huawei mobile phone vendor custom message priority.<li>HIGH: Very important message. HIGH level messages can forcibly pull up application process when reaching user's phone.</li><li>NORMAL: Important message.<br/>Setting "HIGH" requires applying for special permission from Huawei. Reference: <a href="https://developer.huawei.com/consumer/cn/doc/development/HMSCore-Guides/faq-0000001050042183#section037425218509" target="_blank"> How to Apply for Special Permission </a>.</li></td>
        </tr>
        <tr >
            <td>receipt_id</td>
            <td>string</td>
            <td> Optional </td>
            <td> Huawei receipt ID </td>
            <td> <li>Only valid for Huawei channel.</li><li>Enter a unique receipt ID to specify the receipt address and configuration for this downlink message. This receipt ID can be viewed in <a href="https://developer.huawei.com/consumer/cn/doc/development/HMSCore-Guides/msg-receipt-guide-0000001050040176#ZH-CN_TOPIC_0000001087208860__li15263162510251" target="_blank">Huawei Receipt Parameter Configuration </a>.</li></td>
        </tr>
        <tr >
            <td>callback_id</td>
            <td>string</td>
            <td> Optional </td>
            <td> vivo receipt ID </td>
            <td> <li>Only valid for vivo channel.</li><li>Enter a unique receipt ID to specify the receipt address and configuration for this downlink message. This receipt ID can be viewed in <a href="https://dev.vivo.com.cn/documentCenter/doc/681#w2-33657032" target="_blank">vivo Receipt Parameter Configuration </a>.</li></td>
        </tr>
        <tr >
            <td>target_user_type</td>
            <td>int</td>
            <td> Optional </td>
            <td> Huawei message type </td>
            <td> Only valid for Huawei channel.<li>0: Normal message (default value)</li><li>1: Test message. Each application can send 500 test messages per day and is not subject to <a href="https://developer.huawei.com/consumer/cn/doc/development/HMSCore-Guides/message-restriction-description-0000001361648361#section104849311415" target="_blank">daily single device push quantity upper limit requirement </a>.</li></td>
        </tr>
		   <tr >
            <td>large_icon</td>
            <td>string</td>
            <td> Optional </td>
            <td> Vendor message large icon style </td>
            <td>  <li>Supports Huawei / Honor / oppo vendors. For usage details, see <a href="/jpush/practice/set_icon#android。" target="_blank">Set Icon Documentation </a>.</li><li>Vendor field is used first. If vendor field is not filled, uses large_icon field defined in android <a href="/jpush/server/push/rest_api_v3_push#android" target="_blank"> large_icon in android</a>.<li>Xiaomi stopped supporting dynamic setting of small icon, right icon, large image function during push starting from August 2023.</li><li>Huawei, Honor support JiGuang media_id and network https path.</li><li>oppo supports JiGuang media_id and oppo vendor large icon id.</li><li>JPush Android SDK v3.9.0 and above supports this field.</li></td>
        </tr>
		   <tr >
            <td>small_icon_uri</td>
            <td>string</td>
            <td> Optional </td>
            <td> Vendor message small icon style </td>
            <td> <li>Currently supports Huawei / Honor vendors. For usage details, see <a href="/jpush/practice/set_icon#android。" target="_blank">Set Icon Documentation </a>.<li>Vendor field is used first. If vendor field is not filled, uses <a href="/jpush/server/push/rest_api_v3_push#android" target="_blank">small_icon_uri in android </a> field.</li><li>Huawei, Honor support JiGuang media_id and vendor local path. (Xiaomi stopped supporting dynamic setting of small icon, right icon, large image function during push starting from August 2023, developers are advised not to continue using Xiaomi related features).</li><li>Please note: If pushing operational message (marketing message), Honor channel does not support carrying icon, otherwise push will directly return failure.</li></td>
        </tr>
		   <tr >
            <td>small_icon_color</td>
            <td>string</td>
            <td> Optional </td>
            <td> Xiaomi vendor small icon style color </td>
            <td> <li>To adapt to Xiaomi vendor message small icon style color. Default is gray if not filled (Xiaomi official will no longer support custom small icon in the future, developers are advised not to continue using Xiaomi small icon related features).</li><li>JPush Android SDK v3.9.0 and above supports this field.<br/>Xiaomi stopped supporting dynamic setting of small icon, right icon, large image function during push starting from August 2023. Developers can no longer set this field value.</li></td>
        </tr>
		   <tr >
            <td>style</td>
            <td>int</td>
            <td> Optional </td>
            <td> Vendor message big text /inbox/ big picture style </td>
            <td> Used to specify vendor notification bar style type. JPush Android SDK v3.9.0 and above supports this field, default is 0.<li>1: bigText</li><li>2: Inbox</li><li>3: bigPicture </li></td>
        </tr>
		   <tr >
            <td>big_text</td>
            <td>string</td>
            <td> Optional </td>
            <td> Vendor message big text style </td>
            <td> <li>To adapt to vendor message big text style. Currently supports Xiaomi / Huawei / Honor / oppo vendors.</li><li>Vendor field is used first. If vendor field is not filled, uses big_text field defined in android <a href="/jpush/server/push/rest_api_v3_push#android" target="_blank"> big_text in android</a>.</li><li>Xiaomi supports maximum 128 characters (one English or one Chinese counts as one character), used with Xiaomi style. oppo also supports maximum 128 characters, used with style.</li><li>JPush Android SDK v3.9.0 and above supports this field.</li> </td>
        </tr>
		   <tr >
            <td>inbox</td>
            <td>JSONObject</td>
            <td> Optional </td>
            <td> Vendor message inbox style </td>
            <td> <li>To adapt to vendor message inbox style. Currently supports Huawei vendor.</li><li>Vendor field is used first. If vendor field is not filled, uses inbox field defined in android <a href="/jpush/server/push/rest_api_v3_push#android" target="_blank">inbox in android </a>, used with Huawei style.</li><li>JPush Android SDK v3.9.0 and above supports this field.</li> </td>
        </tr>
		   <tr >
            <td>big_pic_path</td>
            <td>string</td>
            <td> Optional </td>
            <td> Vendor big_pic_path</td>
            <td> <li>To adapt to vendor message big picture style. Currently supports oppo vendor. For usage details, see <a href="/jpush/practice/set_icon#android。" target="_blank">Set Big Picture Documentation </a>.</li><li>Vendor field is used first. If vendor field is not filled, uses big_pic_path field defined in android <a href="/jpush/server/push/rest_api_v3_push#android" target="_blank">big_pic_path in android</a>, used with each vendor's style.</li><li>JPush Android SDK v3.9.0 and above supports this field.</li> </td>
        </tr>
		   <tr >
            <td>only_use_vendor_style</td>
            <td>boolean</td>
            <td> Optional </td>
            <td> Whether to use own channel setting style </td>
            <td>Whether to only use own channel setting style, not using style set in android. Default is false. JPush Android SDK v3.9.0 and above supports this field.<li>true: Only use own channel setting style.</li><li>false: Can use style set in android.</li> </td>
        </tr>
		   <tr >
            <td>auditResponse</td>
            <td>JSONObject</td>
            <td> Optional </td>
            <td> Based on third-party audit results </td>
            <td>Currently supports Huawei / OPPO / vivo vendors.<li>Here, directly fill in the original return value data from third-party audit results. Developers do not need to care about each vendor's original protocol. Corresponds to Tuibian'an "Text Audit api" response content. For details, see <a href="https://tuibian.mobileservice.cn/static_dl/%E6%8E%A8%E5%BF%85%E5%AE%89%E5%86%85%E5%AE%B9%E5%AE%A1%E6%A0%B8%E7%B3%BB%E7%BB%9F%E6%8E%A5%E5%8F%A3%E6%96%87%E6%A1%A3.pdf" target="_blank">Tuibian'an Official Documentation</a></li><li> For Huawei official description, refer to <a href="https://developer.huawei.com/consumer/cn/doc/development/HMSCore-Guides/android-3rd-party-review-0000001050166008" target="_blank">Message Push Based on Third-Party Audit Results</a> </li><li> For OPPO official description, refer to <a href="https://open.oppomobile.com/new/developmentDoc/info?id=11344" target="_blank">Message Push Based on Third-Party Audit Results</a>  </li><li> For vivo official description, refer to <a href="https://dev.vivo.com.cn/documentCenter/doc/585" target="_blank">Message Push Based on Third-Party Audit Results</a> </li></td>
        </tr>
		<tr>
            <td>private_msg_template_id</td>
            <td>string</td>
            <td> Optional </td>
            <td> Private message template id </td>
            <td>Currently only supports OPPO vendor.<br/>Must carry when delivering corresponding private message template. Self-drafting not supported.<br/>For details: <a href="https://open.oppomobile.com/documentation/page/info?id=12391" target="_blank">OPUSH Private Message Template Verification Capability Access Instructions</a></td>
        </tr>
		<tr>
            <td>private_title_parameters</td>
            <td>JSONObject</td>
            <td> Optional </td>
            <td> Title template fill parameters </td>
            <td>Currently supports OPPO vendor.<br/>Example: Private message template id title template is: Welcome to $ {city} $ , $ {city} $ welcomes you.<br/>This parameter content is: {"city":"Beijing"}.<br/>For details: <a href="https://open.oppomobile.com/documentation/page/info?id=12391" target="_blank">OPUSH Private Message Template Verification Capability Access Instructions</a></td>
        </tr>
		<tr>
            <td>private_content_parameters</td>
            <td>JSONObject</td>
            <td> Optional </td>
            <td> Content template fill parameters </td>
            <td>Currently supports OPPO vendor.<br/>Example: Content template corresponding to private message template id is: Welcome $ {userName} $ to $ {city} $.<br/>This parameter content is: {"userName":"Tom", "city":"Shenzhen"}.<br/>For details: <a href="https://open.oppomobile.com/documentation/page/info?id=12391" target="_blank">OPUSH Private Message Template Verification Capability Access Instructions</a></td>
        </tr>
        <tr>
            <td>badge_operation_type</td>
            <td>int</td>
            <td> Optional </td>
            <td> Digital badge operation type </td>
            <td> 
                <li>Currently supports OPPO vendor. Value description:<br/>0: Override<br/>1: Add</li>
                <li>System requirements: ColorOS3.1 and above supports "override"; Android 11 and above supports badge "add"</li>
            </td>
        </tr>
        <tr>
            <td>badge_message_count</td>
            <td>int</td>
            <td> Optional </td>
            <td> Set digital badge quantity </td>
            <td>Currently supports OPPO vendor.<br/>
                0 : Clear digital badge (need to set badge_operation_type=0 (override) operation type)<br>
                1-99 : Display corresponding digital badge<br/>
                Greater than 99: Display 99+<br/>
                When badge_operation_type is set to 1, no need to pass this field, defaults to +1<br/>
            </td>
        </tr>
        <tr>
            <td>add_badge</td>
            <td>bool</td>
            <td> Optional </td>
            <td> Whether to display badge </td>
            <td> 
                <li>Currently supports VIVO vendor.<br/>
                This field is transparently transmitted to vivo vendor channel. Needs to apply for permission from vendor. After setting, badge automatically adds 1<br>
                For details: <a href="https://dev.vivo.com.cn/documentCenter/doc/788" target="_blank">Desktop Badge Setting Method - Vpush Access Method</a></li>
                <li>Note: This feature is supported starting from JPush Android SDK v5.9.0.</li>
            </td>
        </tr>
    </table>
</div>


Example:

```
"third_party_channel":{
    "xiaomi":{
              "distribution":"jpush", 
              "channel_id":"*******", 
              "big_text":"testbigtext", // Optional, supports maximum 128 characters, used with Xiaomi style
              "style":1, 
              "distribution_fcm":"fcm",
              "skip_quota": true 
    },
    "huawei":{
              "distribution":"secondary_push", 
              "distribution_fcm":"jpush", 
              "distribution_customize":"first_ospush", 
              "sound":"/raw/shake",
              "default_sound":false,
              "importance":"NORMAL",
              "receipt_id":"111111", 
              "target_user_type":1,
              "large_icon":"jgmedia-2-14b23451-0001-41ce-89d9-987b465122da",
              "small_icon_uri":"jgmedia-3-14b23451-0001-41ce-89d9-987b465122da",
              "inbox": {}, //Optional, used with Huawei style
              "style":2, 
              "only_use_vendor_style":true,
              "auditResponse":{

                    "code": 200,
                    "msg": "ok",
                    "data": {
                        "auditId": "44e3d69684a348c99cbc68xxxxx",
                        "auditEngine": "zx",
                        "labels": [{
                            "level": 1,
                            "reason": "VULGAR",
                            "words": "***prohibited content***"
                        }],
                        "remark": ""
                    },
                    "sign": "MEUCIQC40lsywwqGK/DIl9y6XM9KcoMWVoToJblMZzj1fbjEdQIg********"
              } 
    },
    "honor":{
              "distribution":"secondary_push", 
              "distribution_fcm":"jpush", 
              "distribution_customize":"first_ospush", 
              "large_icon":"jgmedia-2-14b23451-0001-41ce-89d9-987b465122da",
              "small_icon_uri":"jgmedia-3-14b23451-0001-41ce-89d9-987b465122da",
              "style":1
    },
    "meizu":{
              "distribution":"jpush",
              "distribution_fcm":"pns" 
    },
    "fcm":{   // This parameter does not support the distribution_fcm field
              "distribution":"jpush"  
    },
    "oppo":{
              "distribution":"ospush", 
              "channel_id":"*******",
              "distribution_fcm":"secondary_fcm_push", 
              "large_icon":"jgmedia-2-14b23451-0001-41ce-89d9-987b465122da", 
              "big_pic_path":"jgmedia-1-14b23451-0001-41ce-89d9-987b465122da", 
              "style":1, 
              "skip_quota": true,
              "auditResponse":{
                    "code": 200,
                    "msg": "ok",
                    "data": {
                        "auditId": "44e3d69684a348c99cbc68xxxxx",
                        "auditEngine": "zx",
                        "labels": [{
                            "level": 1,
                            "reason": "VULGAR",
                            "words": "***prohibited content***"
                        }],
                        "remark": ""
                    },
                    "sign": "MEUCIQC40lsywwqGK/DIl9y6XM9KcoMWVoToJblMZzj1fbjEdQIg********"
               },
               "private_msg_template_id":"dfudyer0088",   //Added on 2025.07.14
               "private_title_parameters":{        //Added on 2025.07.14
                        "level": "normal",
                        "name": "LGAR"
               },
               "private_content_parameters":{        //Added on 2025.07.14
                        "key01": "value01",
                        "key02": "value02"
               }
    },
    "vivo":{
            "distribution":"jpush",
            "classification": 0,
            "distribution_fcm":"secondary_pns_push", 
            "push_mode":0,
            "auditResponse":{
                "code": 200,
                "msg": "ok",
                "data": {
                    "auditId": "44e3d69684a348c99cbc68xxxxx",
                    "auditEngine": "zx",
                    "labels": [{
                        "level": 1,
                        "reason": "VULGAR",
                        "words": "***prohibited content***"
                    }],
                    "remark": ""
                },
                "sign": "MEUCIQC40lsywwqGK/DIl9y6XM9KcoMWVoToJblMZzj1fbjEdQIg********"
            } 
    },
    "hmos":{   // This parameter only supports the distribution field. The delivery strategy applies to both HarmonyOS platform notifications (notification) and HarmonyOS platform custom messages (message)
          "distribution":"jpush"  
    }
}

```

## callback: Callback Parameters

When initiating a Push API request, you can specify the callback parameter to temporarily change the callback URL or include custom parameters, meeting your daily business needs.

This feature is only available for JPush VIP users, primarily providing message delivery and click receipt data.

If you need to activate this feature, please contact: [Business Service](https://www.jiguang.cn/accounts/business_contact?fromPage=push_doc)

Example:

```
{
    "platform":"all",
    "audience":"all",
    "notification":{
        "alert":"Hi, JPush"
    },
    ....
    "callback": {
        "url":"https://***",  // Optional field;
        "params":{          // Optional
            "name":"joe",
            "age":26
        },
        "type":3   // Optional, 1: Delivery receipt, 2: Click receipt, 3: Delivery and click receipt, 8: Push success receipt, 9: Success and delivery receipt, 10: Success and click receipt, 11: Success, delivery, and click receipt
    }
}
```

The callback contains the following fields:

<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr  bgcolor="#D3D3D3" >
            <th width="10%"> Keyword </th>
            <th width="8%"> Type </th>
            <th width="6%"> Option </th>
            <th> Description </th>
        </tr>
        <tr >
            <td>url</td>
            <td>string</td>
            <td> Optional </td>
            <td> Temporary callback URL for data.<li>If specified, this will be used and will only take effect for this single push request.</li><li>If not specified, the configuration in JPush console will be used. </li></td>
        </tr>
        <tr >
            <td>params</td>
            <td>JSON Object</td>
            <td> Optional </td>
            <td> Custom parameters that need to be called back to the user </td>
        </tr>
        <tr >
            <td>type</td>
            <td>int</td>
            <td> Optional </td>
            <td> Callback data type.<li>1: Delivery receipt</li><li> 2: Click receipt</li><li>3: Delivery and click receipt</li><li> 8: Push success receipt</li><li>9: Success and delivery receipt</li><li>10: Success and click receipt</li><li>11: Success, delivery, and click receipt</li> </td>
        </tr>
    </table>
</div>

## notification_3rd: Converting Custom Messages to Vendor Notifications

When initiating a custom message push request via the Push API, for Android, iOS, and HarmonyOS devices, if the APP's long connection is not online, the message cannot be delivered in time. To address this situation, JPush has launched the "Converting Custom Messages to Vendor Notifications" feature.

This means that for some important custom messages, you can apply to activate the JPush VIP vendor channel feature. Once activated, messages that cannot be delivered in time through the APP's long connection when it is offline can be delivered through vendor channels in the form of vendor notifications to promptly remind users. JPush has internal deduplication handling, so you don't need to worry about duplicate message delivery.

If you need to activate this feature, please contact: [Business Service](https://www.jiguang.cn/accounts/business_contact?fromPage=push_doc)

> **Special Note**: When using the custom message to vendor notification feature, you can directly integrate with the latest v2 version. See code examples for parameter and feature differences between v1 and v2 versions.

- **v2 Version Example (Recommended)**:

    ```
    {
        "platform":"all",
        "audience":"all",
        "message":{
            "msg_content": "Hi,JPush"
        },
        "notification_3rd": {
            // Same parameters as android, ios, hmos under notification
            "android": {
                "alert": "Hi, JPush!",
                "title": "Send to Android",
                "builder_id": 1,
                "large_icon": "http://www.jiguang.cn/largeIcon.jpg",
                "intent": {
                    "url": "intent:#Intent;component=com.jiguang.push/com.example.jpushdemo.SettingActivity;end"
                },
                // ...Other Android notification supported parameters...
                "extras": {
                    "newsid": 321
                }
            },
            "ios": {
                "alert": "Hi, JPush!",
                "sound": "default",
                "badge": "+1",
                "thread-id": "default",
                // ...Other iOS notification supported parameters...
                "extras": {
                    "newsid": 321
                }
            },
            "hmos" : {
                "alert":"hmos alert",
                "title":"hmos titile",
                "intent": {
                    "url":"scheme://test?key1=val1&key2=val2"
                },
                "badge_add_num":1,
                "badge_set_num":1,
                // ...Other hmos notification supported parameters...
                "extras": {
                    "age":18
                },
                "category":"IM",
                "test_message":false,
                "receipt_id":"abc1212",
                "large_icon":"https://www.jiguang.cn/largeIcon.jpg",
                "style":0,
                "push_type": 0
            }
        },
        "options": {
            "notification_3rd_ver": "v2"    // Special attention to this field, custom message to vendor notification feature version, v2 version must specify this field value
        }
    }
    ```

- v1 Version Example (No longer expanding support for new feature fields, only maintaining current state, recommend switching to v2 version):

    ```
    {
        "platform":"all",
        "audience":"all",
        "message":{
            "msg_content": "Hi,JPush"
        },
        "notification_3rd": {
            "content": "Hi,JPush",
            "title": "msg",
            "channel_id": "channel001",
            "uri_activity": "cn.jpush.android.ui.OpenClickActivity",
            "uri_action": "cn.jpush.android.intent.CONNECTION",
            "badge_add_num": 1,
            "badge_set_num": 1,
            "badge_class": "com.test.badge.MainActivity",
            "sound": "sound",
            "extras":{
                "news_id" : 134,
                "my_key" : "a value"
            }
        },
        "options": {
            "notification_3rd_ver": "v1"    // If this field is not set, default value is v1
        }
    }
    ```

- **v2 Version, notification_3rd Supports the Following Fields (Recommended)**:

<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr  bgcolor="#D3D3D3" >
            <th width="10%"> Keyword </th>
            <th width="8%"> Type </th>
            <th width="6%"> Option </th>
            <th> Description </th>
        </tr>
        <tr >
            <td>android</td>
            <td>JSON Object</td>
            <td> Optional </td>
            <td> <li>Android platform, custom message to Android notification content body, detailed fields same as <a href="https://docs.jiguang.cn/jpush/server/push/rest_api_v3_push#android" target="_blank"> notification.android parameter body</a></li> <li>At least one of android, ios, hmos must exist, and all three can coexist, refer to v2 version example code.</li></td>
        </tr>
        <tr >
            <td>ios</td>
            <td>JSON Object</td>
            <td> Optional </td>
            <td> <li>iOS platform, custom message to iOS notification content body, detailed fields same as <a href="https://docs.jiguang.cn/jpush/server/push/rest_api_v3_push#ios" target="_blank"> notification.ios parameter body</a></li> <li>At least one of android, ios, hmos must exist, and all three can coexist, refer to v2 version example code.</li></td>
        </tr>
        <tr >
            <td>hmos</td>
            <td>JSON Object</td>
            <td> Optional </td>
            <td> <li>HarmonyOS platform, custom message to HarmonyOS platform notification content body, detailed fields same as <a href="https://docs.jiguang.cn/jpush/server/push/rest_api_v3_push#hmos" target="_blank"> notification.hmos parameter body</a></li> <li>At least one of android, ios, hmos must exist, and all three can coexist, refer to v2 version example code.</li></td>
        </tr>
    </table>
</div>

- v1 Version, notification_3rd Supports the Following Fields (Not Recommended):

<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr  bgcolor="#D3D3D3" >
            <th width="10%"> Keyword </th>
            <th width="8%"> Type </th>
            <th width="6%"> Option </th>
            <th> Description </th>
        </tr>
        <tr >
            <td>title</td>
            <td>string</td>
            <td> Optional </td>
            <td> <li>Supplementary notification title, defaults to application name if empty.</li> </td>
        </tr>
        <tr >
            <td>content</td>
            <td>string</td>
            <td> Required </td>
            <td> <li>Supplementary notification content. If the notification_3rd key exists, the content field cannot be empty, and the value cannot be an empty string.</li></td>
        </tr>
         <tr >
            <td>intent</td>
            <td>JSON Object</td>
            <td> Optional </td>
            <td> Use the url in intent to specify the target page to jump to after clicking the notification;<li>When using API push, please be sure to fill in the intent field, otherwise clicking the notification may not result in a jump action. This field supports the following three types:<br/>
1. Jump to target page:<br/>intent:#Intent;action=action path;component=package name/Activity full name;end<br/>(OPPO and FCM channels must pass "action path", other vendors must pass "Activity full name", otherwise the corresponding vendor will be unable to jump)<br/>2. Jump to deeplink address:<br/>scheme://test?key1=val1&key2=val2<br/>3. Application home page: intent:#Intent;action=android.intent.action.MAIN;end (fixed to this address)</li></td>
        </tr>
        <tr >
            <td>uri_activity</td>
            <td>string</td>
            <td> Optional </td>
            <td><li>This field is not recommended for subsequent use, please replace it with the above intent field</li></td>
        </tr>
        <tr >
            <td>uri_action</td>
            <td>string</td>
            <td> Optional </td>
            <td><li>This field is not recommended for subsequent use, please replace it with the above intent field</li></td>
        </tr>
        <tr >
            <td>badge_add_num</td>
            <td>int</td>
            <td> Optional </td>
            <td> <li>Set badge number cumulative value, accumulate on the basis of the original badge, value range is: 1-99.</li><li>This property currently only takes effect on Huawei EMUI 8.0 and above, Xiaomi MIUI 6 and above, vivo, and Honor devices when delivered via vendor channels.</li> <li>If this field is not filled in, it means the badge number will not be changed (Xiaomi devices, due to system control, whether pushed via JPush channel or vendor channel, will still default to +1 even if not passed).</li><li>If a number within the value range is set, the badge_add_num data configured in the next notification bar message will be added to the original badge number, it is recommended to set the value to 1.<br/> Example: badge_add_num value is 1, original badge number is 2, after sending this badge message, the application badge number displays as 3.</li><li>For Huawei/Honor channels, if badge_set_num and badge_add_num both exist, badge_set_num takes precedence.</li></td>
        </tr>
        <tr >
            <td>badge_set_num</td>
            <td>int</td>
            <td> Optional </td>
            <td> <li>Set badge number fixed value, value range is: 0-99.</li><li>This property currently only takes effect on Huawei EMUI 8.0 and above, and Honor devices when delivered via vendor channels. If badge_set_num and badge_add_num both exist, badge_set_num takes precedence.</li> <li>Value range is: 0-99. If a number within the value range is set, the badge_set_num number configured in the corresponding next notification bar message will be the badge value. Example: badge_set_num value is 1, regardless of the previous application badge number, after sending this badge message, the application badge number will display as 1.</li></td>
        </tr>
        <tr >
            <td>badge_class</td>
            <td>string</td>
            <td> Optional </td>
            <td>
<li>Desktop icon corresponding to the application entry Activity class, such as "com.test.badge.MainActivity".</li><li>Only takes effect when pushing through Huawei and Honor channels. If this value is filled with a non-main Activity class, it is subject to vendor restriction logic.</li><li>To implement badge cumulative function, it needs to be used with badge_add_num, both must coexist, neither can be missing.</li><li>To implement badge fixed value function, it needs to be used with badge_set_num, both must coexist, neither can be missing.</li></td>
        </tr>
        <tr >
            <td>sound</td>
            <td>string</td>
            <td> Optional </td>
            <td> <li>Fill in the ringtone file name in the /res/raw/ path of the Android project, without file extension.</li><li>Note: For Android 8.0 and above, when channel_id is passed, this property does not take effect.</li></td>
        </tr>
        <tr >
            <td>channel_id</td>
            <td>string</td>
            <td> Optional </td>
            <td> <li>Specify notification bar display effect according to channel ID, not exceeding 1000 bytes.</li><li>Starting from Android 8.0, <a href="/jpush/client/Android/android_api#notificationchannel-配置" target="_blank">NotificationChannel configuration</a> is available.</li> </td>
        </tr>
               <tr >
            <td>extras</td>
            <td>JSON Object</td>
            <td> Optional </td>
            <td> Extended fields; customize Key / Value information in JSON format for business use.</td>
        </tr>
    </table>
</div>

- Usage Instructions
  - notification_3rd only takes effect for users who have activated vendor channels;
  - notification and notification_3rd cannot have content at the same time. If both have content, an error prompt will be returned;
  - If using v1 version, the content of notification_3rd is invalid for iOS and HarmonyOS platforms, only takes effect for Android platform;
  - If using v2 version, the content of notification_3rd can take effect for iOS, HarmonyOS, and Android platforms;
  - notification_3rd is used as supplementary content for vendor notifications. Only when the message part has content is this field allowed to be passed, and only when both are not empty will offline vendor devices be forwarded with vendor channel notifications.


## Call Response
### Response Example

```
< HTTP/1.1 200 OK
< Content-Type: application/json
{
    "sendno": "0",
    "msg_id": "18100287008546343"
}
```

### Error Codes
<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr  bgcolor="#D3D3D3" >
            <th >Code</th>
            <th > Description </th>
            <th > Detailed Explanation </th>
            <th >HTTP Status Code</th>
        </tr>
        <tr >
            <td>1000</td>
            <td> Internal system error </td>
            <td> Server-side internal logic error, please try again later.</td>
            <td>500</td>
        </tr>
        <tr >
            <td>1001</td>
            <td> Only HTTP Post method is supported </td>
            <td> Get method is not supported.</td>
            <td>405</td>
        </tr>
        <tr >
            <td>1002</td>
            <td> Missing required parameters </td>
            <td> Must be corrected, check if required parameters are missing </td>
            <td>400</td>
        </tr>
        <tr >
            <td>1003</td>
            <td> Parameter value is invalid </td>
            <td> Must be corrected, invalid parameter cases include:
                <li>Tag, alias, registration_id in Audience parameter have empty values.</li>
                <li>Specified registration_id for single push is invalid or in wrong format. </li>
                <li>live_activity parameter format error, refer to <a href="/jpush/server/push/rest_api_v3_push#live_activity：实时活动消息" target="_blank">Live Activity Push Example</a>. </li>
                <li>notification_3rd parameter format error, refer to <a href="/jpush/server/push/rest_api_v3_push#notification_3rd：自定义消息转厂商通知" target="_blank">notification_3rd</a>. </li>
            </td>
            <td>400</td>
        </tr>
        <tr >
            <td>1004</td>
            <td> Authentication failed </td>
            <td>Must be corrected. Check Appkey and MasterSecret, for details see: <a href="/jpush/server/push/server_overview#鉴权方式" target="_blank">Authentication</a></td>
            <td>401</td>
        </tr>
        <tr >
            <td>1005</td>
            <td> Message body too large </td>
            <td> Must be corrected.
                <li>Android platform Notification+Message length limit is 4000 bytes.</li>
                <li>In iOS Notification "iOS":{ } and the total length within braces should not exceed: 3584 bytes (including custom parameters and symbols), iOS Message part length should not exceed 4000 bytes.</li> </td>
            <td>400</td>
        </tr>
        <tr >
            <td>1008</td>
            <td>app_key parameter is invalid </td>
            <td> Must be corrected, please carefully check if the Appkey you passed is consistent with the application information, and whether there are extra spaces. </td>
            <td>400</td>
        </tr>
        <tr >
            <td>1009</td>
            <td> Push object contains unsupported keys</td>
            <td> Must be corrected, hint: whether content-available was incorrectly written as content_available, builder_id incorrectly written as build_id; in addition to fields specified in the documentation, if you need to pass custom keys, please add them in extras.</td>
            <td>400</td>
        </tr>
        <tr >
            <td>1011</td>
            <td> No push targets meet the conditions </td>
            <td><li>Please check if there are devices that meet the audience target conditions (whether aliases and tags are set successfully); if the client has not completed SDK integration, server-side testing is needed first, download the demo, install it on a phone, and then push; for the first successful integration, if using broadcast push, please wait 10 minutes.</li><li> Push targets that have been inactive for more than 255 days are excluded from push targets.</li></td>
            <td>400</td>
        </tr>
        <tr >
            <td>1012</td>
            <td> Push meeting current conditions exceeds limits </td>
            <td><li>Throttled push exceeds limits.</li><li> Vendor quota insufficient.</br> Special note: Assuming pushing to a Xiaomi user's RegistrationID, when specifying "ospush" parameters for Xiaomi, OPPO, and other vendor channels in the request, and OPPO vendor channel quota is already exhausted, the push will also return error 1012, indicating insufficient vendor quota.</li> </td>
            <td>400</td>
        </tr>
        <tr >
            <td>1016</td>
            <td> Invalid parameter </td>
            <td><li> Possibly because corresponding vendor system channel permission is not activated, but vendor system characteristic parameters were passed.</li><li>Also possibly because other parameters passed correspond to features whose permissions have not been activated.</li></td>
            <td>400</td>
        </tr>
        <tr >
            <td>1017</td>
            <td> Invalid parameter </td>
            <td> Generally caused by passing mutually exclusive multiple system channel parameter properties. </td>
            <td>400</td>
        </tr>
        <tr >
            <td>1018</td>
            <td> Invalid parameter </td>
            <td> Please check if the URL specified in the callback parameter is configured on the JPush official website. </td>
            <td>400</td>
        </tr>
                <tr >
            <td>1019</td>
            <td> Invalid parameter </td>
            <td> Please check if the strategy fields distribution/distribution_custom/distribution_fcm in options.third_party_channel match the message type (notification / custom). </td>
            <td>400</td>
        </tr>
        <tr >
            <td>1020</td>
            <td> Only HTTPS requests are supported </td>
            <td> Must be corrected </td>
            <td>404</td>
        </tr>
        <tr >
            <td>1030</td>
            <td> Internal service timeout </td>
            <td> Retry later, if multiple retries fail, please contact support@jiguang.cn</td>
            <td>503</td>
        </tr>
        <tr >
            <td>1031</td>
            <td> Invalid parameter </td>
            <td> Live activity messages cannot be pushed simultaneously with notification messages or custom messages</td>
            <td>400</td>
        </tr>
        <tr >
            <td>1033</td>
            <td> Invalid parameter </td>
            <td> Target conversion feature only supports notification messages and in-app messages</td>
            <td>400</td>
        </tr>
        <tr >
            <td>1035</td>
            <td> Invalid parameter </td>
            <td> Screen-on push parameter error, possible reasons:<br> <li>Only supports notification messages, your request contains non-notification message content</li><li>Fallback strategy and screen-on push strategy do not match</li><li>Offline message save time cannot be 0</li><li>Screen-on push does not support use with big_push_duration throttled push</li><li>Screen-on push supported time range is every day 7:00 - 22:00</li></td>
            <td>400</td>
        </tr>
        <tr >
            <td>1036</td>
            <td> Invalid parameter </td>
            <td> HarmonyOS platform not enabled in JPush WebPortal, this error is returned when push only specifies HarmonyOS platform push</td>
            <td>400</td>
        </tr>
        <tr>
            <td>2002</td>
            <td>API call frequency exceeds the application's limit </td>
            <td> Note <a href="/jpush/server/push/server_overview#api-频率控制" target="_blank"> API frequency control </a>, contact JPush business or technical support to activate higher API call frequency. </td>
            <td>429</td>
        </tr>
        <tr>
            <td>2003</td>
            <td> This application appkey has been restricted from calling API</td>
            <td> Contact technical support to find out the reason for the restriction and seek help. </td>
            <td>403</td>
        </tr>
        <tr>
            <td>2004</td>
            <td> No permission to perform current operation </td>
            <td> Must be corrected. The source IP address of the current API call is not in the application's IP whitelist. Please configure the IP whitelist in the application settings on the official website.</td>
            <td>403</td>
        </tr>
        <tr>
            <td>2005</td>
            <td> Message sending volume exceeds reasonable range.</td>
            <td> Detected that cumulative message volume sent to target users is too large, exceeding reasonable usage range. Need to check business logic or contact technical support.</td>
            <td>403</td>
        </tr>
        <tr>
            <td>2006</td>
            <td> Non-VIP user.</td>
            <td> Feature is only available to VIP users.</td>
            <td>403</td>
        </tr>
        <tr>
            <td>2007</td>
            <td> No permission to call this interface/feature.</td>
            <td> Please contact business to separately activate special interface/feature usage permissions.</td>
            <td>403</td>
        </tr>
        <tr>
            <td>2008</td>
            <td> Broadcast push exceeds frequency limit </td>
            <td> JPush limited the frequency of "broadcast push" on 2020/03/10, adjusted to 10 times per day. If you need higher frequency, please contact business.</td>
            <td>400</td>
        </tr>
        <tr>
            <td>2009</td>
            <td> Push request is restricted </td>
            <td> <li>Push method is restricted by the system: Device tags are adjusted to VIP feature, non-VIP cannot use tag feature.</li><li>If it is vendor push, please confirm whether it is within the vendor's allowed push time range.</li><li>For more details, contact technical support to find out the reason for the restriction and seek help.</li></td>
            <td>400</td>
        </tr>
        <tr>
            <td>2010</td>
            <td> Push request is restricted </td>
            <td> Push content contains blacklisted words, or total push volume exceeds limit.</td>
            <td>400</td>
        </tr>
        <tr>
            <td>2011</td>
            <td> Push time window restriction </td>
            <td> Exceeds allowed sending time range. Please check the allowed push time window configured in JPush WebPortal.</td>
            <td>400</td>
        </tr>
    </table>
</div>

## Related References

- HTTP Status Codes: [HTTP-Status-Code](http_status_code/)
- Get Push Delivery API: [Report-API](rest_api_v3_report)
- HTTP Specification Reference: [HTTP Basic Authentication](http://zh.wikipedia.org/zh/HTTP基本认证)
- Apple APNs Specification: [Apple Push Notification Service](https://developer.apple.com/library/archive/documentation/NetworkingInternet/Conceptual/RemoteNotificationsPG/APNSOverview.html#//apple_ref/doc/uid/TP40008194-CH8-SW1)
- Microsoft MPNs Specification: [Push notifications for Windows Phone 8](<https://docs.microsoft.com/en-us/previous-versions/windows/apps/ff402558(v=vs.105)>)
- Push Content Limits for Each Platform and Channel

<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr  bgcolor="#D3D3D3" >
            <th width="10%"> Vendor Channel </th>
            <th width="20%"> Title Length </th>
            <th width="20%"> Content Length </th>
            <th width="20%"> Sensitive Words </th>
            <th> Other Notes </th>
        </tr>
        <tr>
            <td>JPush Channel</td>
            <td>No limit, but limits total message body size</td>
            <td> No limit, but limits total message body size </td>
            <td> Based on blacklisted words configured in security package feature </td>
            <td> Message body size limit refer to <a href="/jpush/faq/prod_faq#消息的长度是否有限制？" target="_blank"> FAQ</a>. </td>
        </tr>
        <tr>
            <td>Huawei Channel</td>
            <td>No limit, but total message body size < 4096 bytes, recommended title < 40 characters</td>
            <td>No limit, but total message body size < 4096 bytes, recommended content < 1024 characters</td>
            <td>Prohibited from carrying government, leader names, Taiwan independence, and other related content</td>
            <td>By default, [Marketing Notification] permission is silent notification, silent push has no sound, vibration, and other prompts.</td>
        </tr>
        <tr>
            <td>Honor Channel</td>
            <td>No limit, but total message body size < 4096 bytes</td>
            <td>No limit, but total message body size < 4096 bytes</td>
            <td>Prohibited from carrying government, leader names, Taiwan independence, and other related content</td>
            <td>English is 1 character, Chinese is 3 characters.</td>
        </tr>
        <tr>
            <td>Meizu Channel</td>
            <td>< 32 characters </td>
            <td>< 100 characters</td>
            <td>Prohibited special characters, such as: #</td>
            <td><li>Both Chinese and English characters count as 1 character.</li><li>Some messages may be stored in Meizu phone's upper right corner [Meizu Message Box].</li></td>
        </tr>
        <tr>
            <td>Xiaomi Channel</td>
            <td>< 50 characters</td>
            <td>< 128 characters</td>
            <td>Prohibited special characters, such as: #, >></td>
            <td><li>Both Chinese and English characters count as 1 character.</li><li>Some messages may exist in notification bar's less important notifications.</li></td>
        </tr>
        <tr>
            <td>OPPO Channel</td>
            <td>< 50 characters</td>
            <td>< 50 characters</td>
            <td>No notes yet</td>
            <td><li>Both Chinese and English characters count as 1 character.</li><li>Notification permission is disabled by default.</li></td>
        </tr>
        <tr>
            <td>vivo Channel</td>
            <td>< 40 characters</td>
            <td>< 100 characters</td>
            <td><li>Prohibited special characters, such as: #, >></li><li>Formal messages prohibited: pure numbers, pure English, pure symbols, symbols plus numbers, test, test, curly braces, square brackets, etc.</li></td>
            <td><li>Both Chinese and English characters count as 1 character.</li><li>Notification permission is disabled by default.</li><li>Number of marketing messages pushed to the same device within 1 day cannot exceed 5.</li><li>Same device cannot repeatedly push marketing messages with the same content within 1 day.</li></td>
        </tr>
        <tr>
            <td>APNS Channel</td>
            <td>< 20 characters (40 English characters), exceeding part will display ellipsis.</td>
            <td><li>Notification center and lock screen status display maximum 110 characters, 55 Chinese characters.</li><li>Top popup displays maximum 62 characters, 31 Chinese characters, exceeding part will display ellipsis.</li></td>
            <td>None</td>
            <td>None</td>
        </tr>
        <tr>
            <td>HarmonyOS Channel</td>
            <td>No limit, but total message body size < 4096 bytes, recommended title < 40 characters</td>
            <td>No limit, but total message body size < 4096 bytes, recommended content < 1024 characters</td>
            <td>Prohibited from carrying government, leader names, Taiwan independence, and other related content</td>
            <td>None</td>
        </tr>
    </table>
</div>





